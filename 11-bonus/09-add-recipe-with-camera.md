# 09 — Add a recipe with a photo

Now the user can create their **own recipes** and store them in the local database. The form includes a photo that can be taken with the camera or chosen from the gallery, reusing what we learned in the [camera tutorial](../10-photo-gallery-camera/04-launchers.md).

## 9.1 Create the photo file helper

The camera app needs a destination URI. We create a temporary file in the app's private storage and expose it through the `FileProvider` registered in step 02.

Create `PhotoFiles.kt` in `util` and use this code:

```kotlin
package com.example.recipebox.util

import android.content.Context
import android.net.Uri
import androidx.core.content.FileProvider
import java.io.File
import java.io.IOException

object PhotoFiles {
    fun createUri(context: Context): Uri {
        val directory = File(context.filesDir, "camera_images")
        if (!directory.exists() && !directory.mkdirs()) {
            throw IOException("Could not create the photo directory.")
        }

        val file = File.createTempFile("recipe_", ".jpg", directory)
        return FileProvider.getUriForFile(
            context,
            "${context.packageName}.fileprovider",
            file
        )
    }
}
```

- `camera_images` must match the `path` in `res/xml/file_paths.xml`.

- `${context.packageName}.fileprovider` must match `android:authorities` in the manifest.

- Each photo gets a unique filename, so a new photo never overwrites an older recipe photo.

## 9.2 Create the form screen

Create `RecipeFormScreen.kt` in `ui/screen`. Use below code:

```kotlin
package com.example.recipebox.ui.screen

import android.content.ActivityNotFoundException
import android.content.Intent
import android.util.Log
import android.widget.Toast
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.PickVisualMediaRequest
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material3.Button
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import coil3.compose.AsyncImage
import com.example.recipebox.R
import com.example.recipebox.data.local.Recipe
import com.example.recipebox.ui.viewmodel.RecipeViewModel
import com.example.recipebox.util.PhotoFiles
import java.io.IOException

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RecipeFormScreen(
    viewModel: RecipeViewModel,
    onBackClick: () -> Unit
) {
    val context = LocalContext.current

    var name by rememberSaveable { mutableStateOf("") }
    var category by rememberSaveable { mutableStateOf("") }
    var area by rememberSaveable { mutableStateOf("") }
    var instructions by rememberSaveable { mutableStateOf("") }
    var imageUri by rememberSaveable { mutableStateOf<String?>(null) }
    var pendingCameraUri by rememberSaveable { mutableStateOf<String?>(null) }
    var nameError by rememberSaveable { mutableStateOf(false) }

    val takePicture = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.TakePicture()
    ) { success ->
        if (success && pendingCameraUri != null) {
            imageUri = pendingCameraUri
        } else {
            Toast.makeText(context, context.getString(R.string.photo_canceled), Toast.LENGTH_SHORT).show()
        }
        pendingCameraUri = null
    }

    val pickImage = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.PickVisualMedia()
    ) { uri ->
        if (uri == null) {
            Toast.makeText(context, context.getString(R.string.photo_canceled), Toast.LENGTH_SHORT).show()
        } else {
            try {
                context.contentResolver.takePersistableUriPermission(
                    uri,
                    Intent.FLAG_GRANT_READ_URI_PERMISSION
                )
            } catch (error: SecurityException) {
                Log.w("RecipeBox", "Could not keep access to the image.", error)
            }
            imageUri = uri.toString()
        }
    }

    fun launchCamera() {
        try {
            val uri = PhotoFiles.createUri(context)
            pendingCameraUri = uri.toString()
            takePicture.launch(uri)
        } catch (error: ActivityNotFoundException) {
            pendingCameraUri = null
            Toast.makeText(context, context.getString(R.string.no_camera_app), Toast.LENGTH_SHORT).show()
        } catch (error: IOException) {
            pendingCameraUri = null
            Toast.makeText(context, context.getString(R.string.photo_error), Toast.LENGTH_SHORT).show()
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(stringResource(R.string.new_recipe_title)) },
                navigationIcon = {
                    IconButton(onClick = onBackClick) {
                        Icon(
                            imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                            contentDescription = stringResource(R.string.back)
                        )
                    }
                }
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .verticalScroll(rememberScrollState())
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            AsyncImage(
                model = imageUri,
                contentDescription = stringResource(R.string.recipe_image),
                error = painterResource(R.drawable.ic_recipe_placeholder),
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(200.dp)
                    .clip(RoundedCornerShape(12.dp))
            )

            if (imageUri == null) {
                Text(
                    text = stringResource(R.string.no_image),
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }

            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedButton(
                    onClick = { launchCamera() },
                    modifier = Modifier.weight(1f)
                ) {
                    Text(stringResource(R.string.take_photo))
                }
                OutlinedButton(
                    onClick = {
                        pickImage.launch(
                            PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)
                        )
                    },
                    modifier = Modifier.weight(1f)
                ) {
                    Text(stringResource(R.string.choose_photo))
                }
            }

            OutlinedTextField(
                value = name,
                onValueChange = {
                    name = it
                    nameError = false
                },
                label = { Text(stringResource(R.string.name_label)) },
                isError = nameError,
                supportingText = {
                    if (nameError) {
                        Text(stringResource(R.string.name_required))
                    }
                },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = category,
                onValueChange = { category = it },
                label = { Text(stringResource(R.string.category_label)) },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = area,
                onValueChange = { area = it },
                label = { Text(stringResource(R.string.area_label)) },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = instructions,
                onValueChange = { instructions = it },
                label = { Text(stringResource(R.string.instructions_label)) },
                minLines = 4,
                modifier = Modifier.fillMaxWidth()
            )

            Button(
                onClick = {
                    if (name.isBlank()) {
                        nameError = true
                    } else {
                        viewModel.addLocalRecipe(
                            Recipe(
                                name = name.trim(),
                                category = category.trim(),
                                area = area.trim(),
                                instructions = instructions.trim(),
                                imageUri = imageUri,
                                isLocal = true
                            )
                        )
                        onBackClick()
                    }
                },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(stringResource(R.string.save_recipe))
            }
        }
    }
}
```

## 9.3 Understand the form screen

### `rememberSaveable` instead of `remember`

In the Room tutorial we used `remember { mutableStateOf("") }` for form fields. If the user rotates the device, `remember` loses its value. `rememberSaveable` stores the value in the saved instance state, so the text survives rotation.

This is especially important for `pendingCameraUri`: the external camera app often forces a configuration change. In the camera tutorial we solved this with `SavedStateHandle` in the ViewModel; here `rememberSaveable` solves it directly in the screen because the form is temporary state that does not need to outlive the screen.

### The two launchers

- `TakePicture` returns only `true`/`false`. That is why we store the destination in `pendingCameraUri` before launching and read it back in the callback.

- `PickVisualMedia` returns the selected URI or `null` when the user cancels. We ask for a persistable permission so the image can still be opened after the app restarts, since we are going to store the URI in the database.

Both launchers are registered unconditionally at the top of the composable and only *launched* inside button callbacks, as explained in the camera tutorial.

### Saving to Room

The Save button validates that the name is not blank (showing an inline error with `isError` and `supportingText`), builds a `Recipe` with `isLocal = true`, and calls `viewModel.addLocalRecipe(...)`. The repository forces `id = 0`, `remoteId = null`, and `isLocal = true` so a local recipe can never be confused with a remote one.

The `imageUri` saved in the database is either a `content://...fileprovider/...` URI (camera) or a `content://media/...` URI (picker). Coil loads both, so the list and the detail screen need no changes.

## 9.4 Connect the route

Open `RecipeApp.kt`, add the import:

```kotlin
import com.example.recipebox.ui.screen.RecipeFormScreen
```

and replace the placeholder in the form route:

```kotlin
        composable(RecipeDestinations.RECIPE_FORM) {
            RecipeFormScreen(
                viewModel = viewModel,
                onBackClick = { navController.popBackStack() }
            )
        }
```

You can now remove the `import androidx.compose.material3.Text` line from `RecipeApp.kt`, since no placeholder uses it anymore.

## 9.5 Run the app

Run the app and check the following:

1. Tap **+**. Tap **Take photo**, take a picture with the (emulated) camera, and confirm. The preview shows the photo.

2. Fill in the name (for example `Grandma's pancakes`), a category, a cuisine, and some instructions. Tap **Save recipe**.

3. The list shows the new recipe at the top with the **My recipe** label and its photo.

4. Open it. The detail screen shows the **Delete** button because `isLocal` is `true`.

5. Tap **Refresh** to synchronize again. The local recipe is still there: synchronization never touches local rows.

6. Try again with **Choose from gallery** instead of the camera.

7. Try saving with an empty name: the field shows the error message.

8. Open the form, type something, rotate the device: the text and the photo are preserved thanks to `rememberSaveable`.

Everything in this step also works in **airplane mode**: creating recipes is a purely local operation.

[Previous: 08 — Recipe detail screen](08-recipe-detail-screen.md) | [Next: 10 — Shake for a random recipe](10-shake-sensor-random-recipe.md)
