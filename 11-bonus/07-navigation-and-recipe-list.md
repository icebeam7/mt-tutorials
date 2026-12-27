# 07 — Navigation and recipe list

In this step the app becomes visible: we add lifecycle logs to `MainActivity`, build the navigation graph, and create the list screen with search, favorites filter, offline banner, and sync button.

## 7.1 Log the lifecycle in `MainActivity`

As in the [lifecycle tutorial](../03-activity-lifecycle/02-lifecycle-events.md), we log the six callbacks. This will help us verify later that the sensor is registered and unregistered at the right moments, and that the ViewModel survives rotation.

Replace `MainActivity.kt` with:

```kotlin
package com.example.recipebox

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import com.example.recipebox.ui.theme.RecipeBoxTheme

class MainActivity : ComponentActivity() {

    private val TAG = "RecipeBoxLifecycle"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d(TAG, "onCreate() called")
        setContent {
            RecipeBoxTheme {
                RecipeApp()
            }
        }
    }

    override fun onStart() {
        super.onStart()
        Log.d(TAG, "onStart() called")
    }

    override fun onResume() {
        super.onResume()
        Log.d(TAG, "onResume() called")
    }

    override fun onPause() {
        super.onPause()
        Log.d(TAG, "onPause() called")
    }

    override fun onStop() {
        super.onStop()
        Log.d(TAG, "onStop() called")
    }

    override fun onDestroy() {
        Log.d(TAG, "onDestroy() called")
        super.onDestroy()
    }
}
```

## 7.2 Create the navigation host

Replace `RecipeApp.kt` with the navigation graph. It follows the same structure as the [navigation tutorial](../04-navigation/04-navigation.md) and the Internet tutorial: route constants, one shared ViewModel, and a `NavHost`.

```kotlin
package com.example.recipebox

import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
import com.example.recipebox.data.local.RecipeDatabase
import com.example.recipebox.data.network.NetworkMonitor
import com.example.recipebox.data.remote.RetrofitInstance
import com.example.recipebox.data.repository.RecipeRepository
import com.example.recipebox.ui.screen.RecipeListScreen
import com.example.recipebox.ui.viewmodel.RecipeViewModel
import com.example.recipebox.ui.viewmodel.RecipeViewModelFactory

object RecipeDestinations {
    const val RECIPE_LIST = "recipe_list"
    const val RECIPE_DETAIL = "recipe_detail"
    const val RECIPE_FORM = "recipe_form"
    const val RECIPE_ID_ARG = "recipeId"
}

@Composable
fun RecipeApp() {
    val navController = rememberNavController()
    val context = LocalContext.current

    val repository = remember {
        val appContext = context.applicationContext
        val database = RecipeDatabase.getInstance(appContext)
        RecipeRepository(
            recipeDao = database.recipeDao(),
            api = RetrofitInstance.api,
            networkMonitor = NetworkMonitor(appContext)
        )
    }

    val viewModel: RecipeViewModel = viewModel(
        factory = RecipeViewModelFactory(repository)
    )

    NavHost(
        navController = navController,
        startDestination = RecipeDestinations.RECIPE_LIST
    ) {
        composable(RecipeDestinations.RECIPE_LIST) {
            RecipeListScreen(
                viewModel = viewModel,
                onRecipeClick = { recipeId ->
                    navController.navigate("${RecipeDestinations.RECIPE_DETAIL}/$recipeId")
                },
                onAddRecipeClick = {
                    navController.navigate(RecipeDestinations.RECIPE_FORM)
                }
            )
        }

        composable(
            route = "${RecipeDestinations.RECIPE_DETAIL}/{${RecipeDestinations.RECIPE_ID_ARG}}",
            arguments = listOf(
                navArgument(RecipeDestinations.RECIPE_ID_ARG) { type = NavType.LongType }
            )
        ) { backStackEntry ->
            val recipeId = backStackEntry.arguments?.getLong(RecipeDestinations.RECIPE_ID_ARG) ?: -1L
            // Temporary placeholder. We replace it in step 08.
            Text("Recipe detail: $recipeId")
        }

        composable(RecipeDestinations.RECIPE_FORM) {
            // Temporary placeholder. We replace it in step 09.
            Text("New recipe form")
        }
    }
}
```

Important details:

- `remember { ... }` creates the repository once per composition, not on every recomposition. The database singleton and the `NetworkMonitor` receive the **application** context so they do not hold a reference to the Activity.

- A **single** `RecipeViewModel` is created here and passed to every screen (as in the Internet tutorial). The list, detail, and form screens share the same state, and the ViewModel survives rotation because it is scoped to the Activity.

- The detail route receives the recipe id as a `Long`, the type of the Room primary key.

## 7.3 Create the list screen

Create `RecipeListScreen.kt` in `ui/screen`. The screen is built from three composables: the screen itself, an `OfflineBanner`, and a `RecipeItem` row.

```kotlin
package com.example.recipebox.ui.screen

import android.widget.Toast
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Favorite
import androidx.compose.material.icons.filled.Refresh
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.FilterChip
import androidx.compose.material3.FloatingActionButton
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import coil3.compose.AsyncImage
import com.example.recipebox.R
import com.example.recipebox.data.local.Recipe
import com.example.recipebox.ui.viewmodel.RecipeViewModel

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RecipeListScreen(
    viewModel: RecipeViewModel,
    onRecipeClick: (Long) -> Unit,
    onAddRecipeClick: () -> Unit
) {
    val context = LocalContext.current

    val recipes by viewModel.recipes.collectAsStateWithLifecycle()
    val searchQuery by viewModel.searchQuery.collectAsStateWithLifecycle()
    val favoritesOnly by viewModel.favoritesOnly.collectAsStateWithLifecycle()
    val isSyncing by viewModel.isSyncing.collectAsStateWithLifecycle()
    val isOnline by viewModel.isOnline.collectAsStateWithLifecycle()
    val message by viewModel.message.collectAsStateWithLifecycle()

    LaunchedEffect(message) {
        val current = message ?: return@LaunchedEffect
        val text = if (current.arg != null) {
            context.getString(current.resId, current.arg)
        } else {
            context.getString(current.resId)
        }
        Toast.makeText(context, text, Toast.LENGTH_SHORT).show()
        viewModel.clearMessage()
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(stringResource(R.string.recipes_title)) },
                actions = {
                    IconButton(
                        onClick = { viewModel.syncFromNetwork() },
                        enabled = !isSyncing
                    ) {
                        Icon(
                            imageVector = Icons.Default.Refresh,
                            contentDescription = stringResource(R.string.sync_button)
                        )
                    }
                }
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = onAddRecipeClick) {
                Icon(
                    imageVector = Icons.Default.Add,
                    contentDescription = stringResource(R.string.add_recipe)
                )
            }
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .padding(horizontal = 16.dp)
        ) {
            if (!isOnline) {
                OfflineBanner()
                Spacer(modifier = Modifier.height(8.dp))
            }

            OutlinedTextField(
                value = searchQuery,
                onValueChange = { viewModel.onSearchChanged(it) },
                modifier = Modifier.fillMaxWidth(),
                label = { Text(stringResource(R.string.search_hint)) },
                singleLine = true
            )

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
            }

            if (isSyncing) {
                LinearProgressIndicator(modifier = Modifier.fillMaxWidth())
                Spacer(modifier = Modifier.height(8.dp))
            }

            if (recipes.isEmpty()) {
                Text(
                    text = stringResource(R.string.empty_list),
                    modifier = Modifier.padding(top = 32.dp)
                )
            } else {
                LazyColumn(
                    verticalArrangement = Arrangement.spacedBy(8.dp),
                    contentPadding = PaddingValues(bottom = 88.dp)
                ) {
                    items(recipes, key = { it.id }) { recipe ->
                        RecipeItem(
                            recipe = recipe,
                            onClick = { onRecipeClick(recipe.id) }
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun OfflineBanner() {
    Surface(
        color = MaterialTheme.colorScheme.errorContainer,
        contentColor = MaterialTheme.colorScheme.onErrorContainer,
        shape = RoundedCornerShape(8.dp),
        modifier = Modifier
            .fillMaxWidth()
            .padding(top = 8.dp)
    ) {
        Text(
            text = stringResource(R.string.offline_banner),
            modifier = Modifier.padding(12.dp),
            style = MaterialTheme.typography.bodyMedium
        )
    }
}

@Composable
fun RecipeItem(
    recipe: Recipe,
    onClick: () -> Unit
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onClick() },
        elevation = CardDefaults.cardElevation(defaultElevation = 2.dp)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            AsyncImage(
                model = recipe.imageUri,
                contentDescription = stringResource(R.string.recipe_image),
                error = painterResource(R.drawable.ic_recipe_placeholder),
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .size(72.dp)
                    .clip(RoundedCornerShape(8.dp))
            )

            Spacer(modifier = Modifier.width(12.dp))

            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = recipe.name,
                    style = MaterialTheme.typography.titleMedium
                )

                val subtitle = listOf(recipe.category, recipe.area)
                    .filter { it.isNotBlank() }
                    .joinToString(" • ")
                if (subtitle.isNotBlank()) {
                    Text(
                        text = subtitle,
                        style = MaterialTheme.typography.bodyMedium
                    )
                }

                if (recipe.isLocal) {
                    Text(
                        text = stringResource(R.string.local_badge),
                        style = MaterialTheme.typography.labelMedium,
                        color = MaterialTheme.colorScheme.primary
                    )
                }
            }

            if (recipe.isFavorite) {
                Icon(
                    imageVector = Icons.Default.Favorite,
                    contentDescription = stringResource(R.string.favorite),
                    tint = MaterialTheme.colorScheme.primary
                )
            }
        }
    }
}
```

## 7.4 Understand the list screen

- **`collectAsStateWithLifecycle()`** (from `lifecycle-runtime-compose`) collects a `StateFlow` only while the screen is at least `STARTED`. It is the recommended replacement for `collectAsState()` because it stops collecting when the app goes to the background.

- **The message `LaunchedEffect`** runs every time `message` changes. It resolves the string resource with `context.getString(...)`, passing the number when `arg` is present, shows a `Toast`, and clears the message so it is shown only once.

- **`OfflineBanner`** appears only when `isOnline` is `false`. The list is still visible below it: that is the point of offline-first.

- **`FilterChip`** is a Material 3 toggle. When selected, the ViewModel switches to the favorites query.

- **`LinearProgressIndicator`** is shown while `isSyncing` is `true`. The Refresh icon is disabled at the same time to avoid double requests.

- **`AsyncImage`** (Coil) receives the `imageUri` string. For remote recipes it downloads the image; later, for local recipes, it will read the `content://` URI. The `error` painter is our vector drawable, and Coil also uses it when the model is `null`.

- **`items(recipes, key = { it.id })`** gives each row a stable key, which helps Compose animate and reuse rows correctly when the list changes.

## 7.5 Run the app

Run the app with internet access. Check the following:

1. The list should be empty for a moment and then show 25 recipes with images. Open **Logcat**, filter by `RecipeBoxLifecycle`, and confirm the `onCreate`, `onStart`, `onResume` sequence.

2. Type `chicken` in the search field: the list filters locally (Room query), without network calls.

3. Tap **Refresh** (top-right icon): a progress bar appears, then a toast says `Synced 25 recipes from the internet`.

4. Rotate the device: the list stays, and Logcat shows `onPause`, `onStop`, `onDestroy`, then `onCreate`, `onStart`, `onResume`. The ViewModel kept the data.

5. Enable **airplane mode** in the emulator (swipe down from the top bar). The offline banner appears while the list remains visible. Tap Refresh: the toast says `You are offline...`. Disable airplane mode: the banner disappears.

6. Tap a recipe: you see the placeholder text `Recipe detail: <id>`. Tap the **+** button: you see `New recipe form`.

Tip: if a device language is Spanish (Settings → System → Languages), every text appears in Spanish, including the toast.

[Previous: 06 — Repository and ViewModel](06-repository-and-viewmodel.md) | [Next: 08 — Recipe detail screen](08-recipe-detail-screen.md)
