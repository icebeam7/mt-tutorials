# 3 - Keep image state in a ViewModel

Create `PhotoChooserViewModel.kt`:

```kotlin
package com.example.photochooser

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel

data class PhotoChooserUiState(
    val imageUri: String? = null,
    val pendingCameraUri: String? = null,
    val message: String? = null
)

class PhotoChooserViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {
    var uiState by mutableStateOf(
        PhotoChooserUiState(
            imageUri = savedStateHandle[IMAGE_URI],
            pendingCameraUri = savedStateHandle[PENDING_CAMERA_URI]
        )
    )
        private set

    fun beginCapture(uri: String) {
        savedStateHandle[PENDING_CAMERA_URI] = uri
        uiState = uiState.copy(
            pendingCameraUri = uri,
            message = null
        )
    }

    fun finishCapture(success: Boolean) {
        val pendingUri = uiState.pendingCameraUri
        savedStateHandle.set<String?>(PENDING_CAMERA_URI, null)
        uiState = uiState.copy(pendingCameraUri = null)

        if (!success) {
            showMessage("Photo capture was canceled or not completed.")
        } else if (pendingUri == null) {
            showMessage("The photo destination was lost. Try again.")
        } else {
            selectImage(pendingUri)
        }
    }

    fun selectImage(uri: String) {
        savedStateHandle[IMAGE_URI] = uri
        uiState = uiState.copy(
            imageUri = uri,
            message = null
        )
    }

    fun captureFailed(message: String) {
        savedStateHandle.set<String?>(PENDING_CAMERA_URI, null)
        uiState = uiState.copy(
            pendingCameraUri = null,
            message = message
        )
    }

    fun showMessage(message: String) {
        uiState = uiState.copy(message = message)
    }

    companion object {
        private const val IMAGE_URI = "image_uri"
        private const val PENDING_CAMERA_URI = "pending_camera_uri"
    }
}
```

## Why save two URI values?

- `imageUri` is the image currently displayed.
- `pendingCameraUri` remembers the file prepared before the external camera app opens.

`TakePicture` returns a Boolean, not the URI. During configuration changes or process recreation, the result callback needs the destination saved earlier.

Starting a camera request does not replace the displayed image. A cancellation or launch failure keeps the previous selection.

## ViewModel and SavedStateHandle

Use both in the same small state model:

- `ViewModel` keeps state across activity recreation caused by configuration changes.
- `SavedStateHandle` restores small URI strings after supported process recreation.
- Neither is permanent storage.

Store URI strings in state. Do not store a full-size bitmap or image byte array in a `ViewModel` or `SavedStateHandle`.

The standard Compose `viewModel()` factory supports this constructor when `SavedStateHandle` is the only constructor dependency. No custom ViewModel factory is required.

[Previous: Permissions and FileProvider](02-permissions-and-fileprovider.md) | [Next: Camera and gallery launchers](04-launchers.md)
