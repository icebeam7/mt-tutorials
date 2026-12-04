# 5 - Build the Compose UI and test the app

## 1. Create the screen

Create `PhotoScreen.kt`:

```kotlin
package com.example.photochooser

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.unit.dp
import coil3.compose.AsyncImage

@Composable
fun PhotoScreen(
    state: PhotoChooserUiState,
    onTakePhoto: () -> Unit,
    onChooseImage: () -> Unit,
    onImageLoadError: () -> Unit
) {
    Scaffold { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .verticalScroll(rememberScrollState())
                .padding(24.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            Text(
                text = "PhotoChooser",
                style = MaterialTheme.typography.headlineMedium
            )

            Text("Choose an existing image or take a new photo.")

            Button(
                onClick = onTakePhoto,
                enabled = state.pendingCameraUri == null,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Take photo")
            }

            OutlinedButton(
                onClick = onChooseImage,
                enabled = state.pendingCameraUri == null,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Choose image")
            }

            state.message?.let { message ->
                Text(
                    text = message,
                    color = MaterialTheme.colorScheme.primary
                )
            }

            val imageUri = state.imageUri
            if (imageUri == null) {
                Text("No image selected.")
                Spacer(modifier = Modifier.height(160.dp))
            } else {
                AsyncImage(
                    model = imageUri,
                    contentDescription = "Selected photo",
                    contentScale = ContentScale.Fit,
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(320.dp),
                    onError = { onImageLoadError() }
                )
            }
        }
    }
}
```

## 2. Connect MainActivity

Replace the template's `MainActivity.kt`:

```kotlin
package com.example.photochooser

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            PhotoChooserTheme {
                PhotoRoute()
            }
        }
    }
}
```

Sync and run the app on a physical device or emulator with API 29 or newer.

## 3. Test camera capture

1. Tap **Take photo**.
2. Capture an image in the external camera app.
3. Confirm that the captured image replaces the selected image.
4. Return to the app and rotate the device.

No `CAMERA` prompt should appear in the basic implementation because the app delegates hardware access to the external camera app.

## 4. Test successful selection

1. Tap **Choose image**.
2. Select one image.
3. Confirm that it appears inside the image area.
4. Rotate the device.
5. Confirm that the URI remains selected after recreation.

No storage or media permission prompt should appear for a normal Photo Picker selection.

## 5. Test cancellation and recovery

- Cancel the Photo Picker: no image is selected and a normal cancellation message appears.
- Cancel camera capture: the previous image remains visible.
- Start camera capture and return with no result: retrying the photo button creates a new destination.
- Remove or revoke access to an external image: the image load error callback explains the failure.

Check Logcat for `PhotoChooser` logs when troubleshooting provider authorities, unavailable apps, or URI access errors.

## 6. Optional direct-camera permission

Add and request `CAMERA` only if you replace `TakePicture` or Photo Picker delegation with CameraX or another in-app camera implementation.

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

Before opening the camera, check the current state with:

```kotlin
ContextCompat.checkSelfPermission(
    context,
    Manifest.permission.CAMERA
) == PackageManager.PERMISSION_GRANTED
```

Use `ActivityResultContracts.RequestPermission()` for the runtime request and explain the reason for the request. If Settings is required after permanent denial, open the app details page and let the user change Camera access.

Keep the image picker available even if camera permission is denied. Camera and gallery selection are separate paths.

[Previous: Camera and gallery launchers](04-launchers.md) | [Next: Publish to the gallery](06-publish-to-gallery.md)
