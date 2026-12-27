# 10 — Shake for a random recipe (new hardware: accelerometer)

In this step we use a **hardware sensor** for the first time. When the user shakes the phone, the app downloads a random recipe from the API, stores it in Room, and opens its detail screen. A **Surprise me** button does the same thing for devices (or emulators) where shaking is not practical.

## 10.1 How Android sensors work

Android exposes sensors through the `SensorManager` system service (the same `getSystemService` mechanism we used for `ConnectivityManager`):

1. Get the `SensorManager`.

2. Ask for a sensor with `getDefaultSensor(Sensor.TYPE_ACCELEROMETER)`. It can be `null` if the device does not have one; remember we declared the accelerometer as `required="false"` in the manifest.

3. Register a `SensorEventListener`. Android calls `onSensorChanged(event)` many times per second with the current values.

4. **Unregister** the listener when the screen is not visible. Sensors consume battery, and a listener that is never unregistered is a memory leak.

The accelerometer reports acceleration in m/s² on three axes: `values[0]` (x), `values[1]` (y), `values[2]` (z). A phone resting on a table reports about 9.8 m/s² (Earth's gravity) in total. A shake produces a much larger value for a short time.

We detect a shake with this formula:

```text
gForce = sqrt(x² + y² + z²) / 9.8
```

If `gForce` is greater than a threshold (for example `2.5`), the device was shaken. A short **cooldown** prevents one shake from triggering several events.

## 10.2 Add the random recipe to the repository

Open `RecipeRepository.kt` and add this function after `syncFromNetwork()`:

```kotlin
    suspend fun fetchRandomRecipe(): Result<Long> {
        if (!networkMonitor.isOnline()) {
            return Result.failure(OfflineException())
        }

        return try {
            val dto = api.randomMeal().meals?.firstOrNull()
                ?: return Result.failure(IOException("The server returned no recipe."))
            Result.success(saveRemoteMeal(dto))
        } catch (e: HttpException) {
            Result.failure(e)
        } catch (e: IOException) {
            Result.failure(e)
        }
    }
```

It reuses `saveRemoteMeal()`, which returns the **local** `id` of the row (existing or newly inserted). That id is what the navigation needs to open the detail screen. If the random recipe was already cached, the function simply refreshes it and returns its existing id.

## 10.3 Add the random recipe to the ViewModel

Open `RecipeViewModel.kt`.

Add a new state next to the other `MutableStateFlow` declarations:

```kotlin
    private val _randomRecipeId = MutableStateFlow<Long?>(null)
    val randomRecipeId: StateFlow<Long?> = _randomRecipeId.asStateFlow()

    private var isLoadingRandom = false
```

Then add these functions after `syncFromNetwork()`:

```kotlin
    fun loadRandomRecipe() {
        if (isLoadingRandom) return

        viewModelScope.launch {
            isLoadingRandom = true
            repository.fetchRandomRecipe()
                .onSuccess { recipeId ->
                    _randomRecipeId.value = recipeId
                }
                .onFailure { error ->
                    _message.value = errorMessage(error)
                }
            isLoadingRandom = false
        }
    }

    fun onRandomRecipeOpened() {
        _randomRecipeId.value = null
    }
```

`randomRecipeId` is a one-time **navigation event**, implemented like `message`: the UI reads the id, navigates, and calls `onRandomRecipeOpened()` to clear it. Without the clear step, the app would navigate again after every rotation.

## 10.4 Create the `ShakeDetector` composable

Create `ShakeDetector.kt` in `ui/components`. The code goes as follows:

```kotlin
package com.example.recipebox.ui.components

import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.rememberUpdatedState
import androidx.compose.ui.platform.LocalContext
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleEventObserver
import androidx.lifecycle.compose.LocalLifecycleOwner
import kotlin.math.sqrt

private const val SHAKE_THRESHOLD_G = 2.5f
private const val SHAKE_COOLDOWN_MS = 1500L

@Composable
fun ShakeDetector(onShake: () -> Unit) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    val currentOnShake by rememberUpdatedState(onShake)

    DisposableEffect(lifecycleOwner) {
        val sensorManager = context.getSystemService(Context.SENSOR_SERVICE) as SensorManager
        val accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
        var lastShakeTime = 0L

        val listener = object : SensorEventListener {
            override fun onSensorChanged(event: SensorEvent) {
                val x = event.values[0]
                val y = event.values[1]
                val z = event.values[2]
                val gForce = sqrt(x * x + y * y + z * z) / SensorManager.GRAVITY_EARTH

                val now = System.currentTimeMillis()
                if (gForce > SHAKE_THRESHOLD_G && now - lastShakeTime > SHAKE_COOLDOWN_MS) {
                    lastShakeTime = now
                    currentOnShake()
                }
            }

            override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {
                // Not needed for shake detection.
            }
        }

        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_RESUME -> {
                    if (accelerometer != null) {
                        sensorManager.registerListener(
                            listener,
                            accelerometer,
                            SensorManager.SENSOR_DELAY_UI
                        )
                    }
                }
                Lifecycle.Event.ON_PAUSE -> {
                    sensorManager.unregisterListener(listener)
                }
                else -> {
                    // Other lifecycle events are ignored.
                }
            }
        }

        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
            sensorManager.unregisterListener(listener)
        }
    }
}
```

## 10.5 Understand the `ShakeDetector`

This composable draws nothing. Its only job is to run a **side effect**: listening to the sensor while the screen is visible.

- **`DisposableEffect`** is the Compose tool for effects that need cleanup. The block runs when the composable enters the composition; `onDispose { ... }` runs when it leaves. This is where we remove the observer and unregister the listener.

- **`LifecycleEventObserver`** connects the sensor to the Activity lifecycle you studied in the [lifecycle tutorial](../03-activity-lifecycle/02-lifecycle-events.md): register on `ON_RESUME`, unregister on `ON_PAUSE`. If the user receives a call or switches apps, the sensor stops. When they come back, it starts again. You can confirm it in Logcat: the `onPause`/`onResume` logs from `MainActivity` mark exactly when the sensor turns off and on.

- **`rememberUpdatedState(onShake)`** makes sure the listener always calls the **latest** `onShake` lambda, even though the listener object was created once. Without it, the listener could keep a stale reference.

- **`SENSOR_DELAY_UI`** is a sampling rate suitable for UI interactions. Faster rates (`SENSOR_DELAY_GAME`, `SENSOR_DELAY_FASTEST`) use more battery.

- If `accelerometer` is `null`, nothing is registered and the app still works thanks to the **Surprise me** button.

## 10.6 Use it in the list screen

Open `RecipeListScreen.kt`.

Add these imports:

```kotlin
import androidx.compose.material3.OutlinedButton
import com.example.recipebox.ui.components.ShakeDetector
```

Collect the new state next to the other `collectAsStateWithLifecycle()` calls:

```kotlin
    val randomRecipeId by viewModel.randomRecipeId.collectAsStateWithLifecycle()
```

Add the navigation event and the detector right after the `LaunchedEffect(message) { ... }` block:

```kotlin
    LaunchedEffect(randomRecipeId) {
        val id = randomRecipeId ?: return@LaunchedEffect
        viewModel.onRandomRecipeOpened()
        onRecipeClick(id)
    }

    ShakeDetector(onShake = { viewModel.loadRandomRecipe() })
```

Finally, add the **Surprise me** button inside the `Row` that contains the `FilterChip`, and a hint text below the row:

```kotlin
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 8.dp),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                FilterChip(
                    selected = favoritesOnly,
                    onClick = { viewModel.onFavoritesOnlyChanged(!favoritesOnly) },
                    label = { Text(stringResource(R.string.favorites_filter)) }
                )

                OutlinedButton(
                    onClick = { viewModel.loadRandomRecipe() },
                    enabled = isOnline
                ) {
                    Text(stringResource(R.string.surprise_me))
                }
            }

            Text(
                text = stringResource(R.string.shake_hint),
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant,
                modifier = Modifier.padding(bottom = 8.dp)
            )
```

The button is disabled while offline because the random recipe always comes from the server. The shake still works offline, but it shows the offline message instead of navigating.

## 10.7 Run and test the sensor

### On a physical device

Run the app and shake the phone firmly. After a moment the detail screen of a random recipe opens. Go back: the recipe is now in the list (it was saved in Room). Shake again for another one.

### On the emulator

The emulator has virtual sensors:

1. Click the **⋯ (More)** button in the emulator toolbar to open **Extended controls**.

2. Choose **Virtual sensors** → **Device Pose** → **Move** tab.

3. Drag the device quickly left and right several times. The accelerometer values shown on the panel change while you move it.

If the emulator does not reach the threshold, temporarily lower `SHAKE_THRESHOLD_G` to `1.5f`, or simply use the **Surprise me** button, which calls the same ViewModel function.

### Verify the lifecycle behavior

1. Open Logcat and filter by `RecipeBoxLifecycle`.

2. Press the Home button: `onPause` appears. Shake the phone: nothing happens, because the listener was unregistered.

3. Return to the app: `onResume` appears. Shake again: a random recipe opens.

This confirms the sensor is only active while the screen is visible.

[Previous: 09 — Add a recipe with a photo](09-add-recipe-with-camera.md) | [Next: 11 — Testing and recap](11-testing-and-recap.md)
