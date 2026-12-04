# 6 - Publish the current image to the gallery

Publishing a copy differs from selecting or displaying an image:

- selecting an image reads a `content://` URI;
- publishing copies the source bytes into a new public `MediaStore` entry.

This step works on Android 10 and newer, which is the minimum SDK of this tutorial. The app does not need `READ_MEDIA_IMAGES`, `WRITE_EXTERNAL_STORAGE`, or `READ_EXTERNAL_STORAGE`.

Do not add an external-storage permission for this implementation. `MediaStore` also does not permit the app to publish a second app's private image by guessing its path. The copy operation must use the URI selected or granted by Android.

## 1. Create the repository

Create `MediaStorePhotoRepository.kt`:

```kotlin
package com.example.photochooser

import android.content.ContentUris
import android.content.ContentValues
import android.content.Context
import android.net.Uri
import android.os.Environment
import android.provider.MediaStore
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.IOException

class MediaStorePhotoRepository(
    private val context: Context
) {
    suspend fun publish(sourceUri: Uri): Uri = withContext(Dispatchers.IO) {
        val resolver = context.contentResolver
        val mimeType = resolver.getType(sourceUri) ?: "image/jpeg"
        val displayName = "photochooser_${System.currentTimeMillis()}.${
            extensionFor(mimeType)
        }"

        val values = ContentValues().apply {
            put(MediaStore.Images.Media.DISPLAY_NAME, displayName)
            put(MediaStore.Images.Media.MIME_TYPE, mimeType)
            put(
                MediaStore.Images.Media.RELATIVE_PATH,
                "${Environment.DIRECTORY_PICTURES}/PhotoChooser"
            )
            put(MediaStore.Images.Media.IS_PENDING, 1)
        }

        val publishedUri = resolver.insert(
            MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
            values
        ) ?: throw IOException("Could not create a MediaStore image entry.")

        try {
            val input = resolver.openInputStream(sourceUri)
                ?: throw IOException("Could not open the source image.")

            val output = resolver.openOutputStream(publishedUri)
                ?: throw IOException("Could not open the destination image.")

            input.use { source ->
                output.use { destination ->
                    source.copyTo(destination)
                }
            }

            resolver.update(
                publishedUri,
                ContentValues().apply {
                    put(MediaStore.Images.Media.IS_PENDING, 0)
                },
                null,
                null
            )

            publishedUri
        } catch (error: Exception) {
            resolver.delete(publishedUri, null, null)
            throw error
        }
    }

    private fun extensionFor(mimeType: String): String =
        when (mimeType.lowercase()) {
            "image/png" -> "png"
            "image/webp" -> "webp"
            "image/heic", "image/heif" -> "heic"
            "image/gif" -> "gif"
            else -> "jpg"
        }
}
```

The repository:

1. reads the source through the URI granted to the app;
2. creates a pending `MediaStore` row;
3. copies the bytes without loading the full image into memory;
4. marks `IS_PENDING` as complete;
5. deletes the unfinished row if copying fails.

`Pictures/PhotoChooser` is a relative path that does not expose an absolute external-storage path. The app owns the inserted row, so Android does not require broad storage permissions.

## 2. Add coroutine support

In `app/build.gradle.kts`, add:

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.9.4")
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.4")
    implementation("io.coil-kt.coil3:coil-compose:3.3.0")
}
```

Sync the project after changing the dependencies.

## 3. Extend the UI state and ViewModel

Update `PhotoChooserViewModel.kt` to keep publication status. The repository is an implementation detail: UI code continues to call a state-changing event instead of `MediaStore` APIs.

Replace or extend `PhotoChooserUiState`:

```kotlin
data class PhotoChooserUiState(
    val imageUri: String? = null,
    val pendingCameraUri: String? = null,
    val isPublishing: Boolean = false,
    val publishedUri: String? = null,
    val message: String? = null
)
```

Change the ViewModel to `AndroidViewModel` and add the repository:

```kotlin
// Add these new imports
import android.app.Application
import android.net.Uri
import android.util.Log
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.launch
import java.io.IOException

class PhotoChooserViewModel(
    application: Application,
    private val savedStateHandle: SavedStateHandle
) : AndroidViewModel(application) {
    private val repository = MediaStorePhotoRepository(application.applicationContext)

    // Keep the existing uiState initialization and methods from step 3.

    fun publishCurrentImage() {
        val source = uiState.imageUri ?: run {
            showMessage("Select or capture an image before publishing.")
            return
        }

        uiState = uiState.copy(
            isPublishing = true,
            publishedUri = null,
            message = null
        )

        viewModelScope.launch {
            try {
                val publishedUri = repository.publish(Uri.parse(source))
                uiState = uiState.copy(
                    isPublishing = false,
                    publishedUri = publishedUri.toString(),
                    message = "Image published to Pictures/PhotoChooser."
                )
            } catch (error: SecurityException) {
                Log.e("PhotoChooser", "Media access was revoked.", error)
                uiState = uiState.copy(
                    isPublishing = false,
                    message = "The source image is no longer accessible."
                )
            } catch (error: IOException) {
                Log.e("PhotoChooser", "Could not publish image.", error)
                uiState = uiState.copy(
                    isPublishing = false,
                    message = "The image could not be published."
                )
            }
        }
    } // end of function publishCurrentImage

    // ...
}
```

Keep the existing `beginCapture`, `finishCapture`, `selectImage`, `captureFailed`, and `showMessage` methods in this class. Do not store the published public URI in `SavedStateHandle` unless the app has a persistence requirement. The source URI remains saved under the existing keys.

The ViewModel does not open files or call `MediaStore`. It calls the repository and updates screen state.

## 4. Add the publish button

Extend `PhotoScreen` parameters:

```kotlin
@Composable
fun PhotoScreen(
    state: PhotoChooserUiState,
    onTakePhoto: () -> Unit,
    onChooseImage: () -> Unit,
    onPublishImage: () -> Unit,
    onImageLoadError: () -> Unit
) {
    // Existing scaffold and controls...
}
```

Place the button after the image selection controls and disable it while publication is running or no source image exists:

```kotlin
OutlinedButton(
    onClick = onPublishImage,
    enabled = state.imageUri != null && !state.isPublishing,
    modifier = Modifier.fillMaxWidth()
) {
    Text(
        if (state.isPublishing) {
            "Publishing..."
        } else {
            "Publish to gallery"
        }
    )
}
```

Pass the event from `PhotoRoute`:

```kotlin
PhotoScreen(
    state = // existing code,
    onTakePhoto = { 
        // existing code 
    },
    onChooseImage = {
        // Existing picker code.
    },
    onPublishImage = viewModel::publishCurrentImage,
    onImageLoadError = {
        // Existing code
    }
)
```

Do not call the publication function directly during composition or recomposition.

## 5. Update the manifest

No manifest changes are required for Android 10+ publishing.

Do not add:

```xml
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

Keep the existing optional camera feature declaration. The external camera flow still does not require `<uses-permission android:name="android.permission.CAMERA" />`.

## 6. Test publication

1. Run the app on Android 10 or newer.
2. Select an existing image, then tap **Publish to gallery**.
3. Confirm that a copy appears in **Pictures/PhotoChooser**.
4. Capture a photo, then publish it and confirm another copy.
5. Deny or revoke source access and verify that the app shows an error.
6. Rotate the device while publishing and confirm that the button remains disabled when appropriate.

The app may need to refresh the gallery view. Android's `MediaStore` entry should appear in Google Photos or the system gallery once the row is finalized.

## Behavior to remember

- This creates a copy. Deleting or changing the source does not remove the published copy.
- Uninstalling the app does not remove public images already created by it.
- Clearing app data does not remove the public copy.
- The public copy may be shared and modified by the user or other apps.
- Production apps should validate oversized images, storage failures, duplicate names, and the user's deletion policy.

[Previous: Compose UI and testing](05-compose-ui-and-testing.md) | [Back to overview](README.md)
