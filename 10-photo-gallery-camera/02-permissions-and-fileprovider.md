# 2 - Permissions and FileProvider

## 1. Understand the permission model

The basic app does not need a camera or storage runtime permission.

- **Choose an image:** Android's system Photo Picker grants temporary access to the image URI selected by the user.
- **Take a photo:** the app creates a private file and grants one external camera app temporary access to its URI.
- **Display the image:** Coil reads the URI through the Android content resolver.
- **Store the private original:** the app writes inside `context.filesDir`; storage permission is not required.

Do not declare `CAMERA` or storage permissions unless the app itself opens camera hardware. CameraX, for example, accesses the hardware inside the app and requires `CAMERA`.

The app can still declare that a camera is optional:

```xml
<uses-feature
    android:name="android.hardware.camera.any"
    android:required="false" />
```

This allows the app to run on devices or emulators without a camera.

## 2. Create the FileProvider

When your app launches an external camera intent (`MediaStore.ACTION_IMAGE_CAPTURE`) to save a full-resolution photo or video, modern Android blocks raw `file://` URIs for security.

A `FileProvider` exposes a file from your app's storage as a temporary, permission-controlled `content://` URI so the camera app can write to it without exposing your whole file system.

Create `PhotoFileProvider.kt`:

```kotlin
package com.example.photochooser

import androidx.core.content.FileProvider

class PhotoFileProvider : FileProvider()
```

## 3. Define the shared directory

Select `xml` folder in `app/res/xml`. Right-click on it and add an `XML Resource` file named `file_paths` with Root element `paths`. Here is the content of this file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <files-path
        name="camera_images"
        path="camera_images/" />
</paths>
```

Only `camera_images` inside app-private storage is shared.

## 4. Set provider and directory in the manifest

Add the provider and optional camera feature to `AndroidManifest.xml`. Place the feature and provider inside the manifest and application elements as shown:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-feature
        android:name="android.hardware.camera.any"
        android:required="false" />

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:theme="@style/Theme.PhotoChooser">

        <provider
            android:name=".PhotoFileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>

        <!-- Keep the generated activity entry here. -->

    </application>
</manifest>
```

Do not set `exported="true"` or replace it with a public file URI.

## 5. Create output URIs

Create `PhotoFiles.kt`:

```kotlin
package com.example.photochooser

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

        val file = File.createTempFile("photo_", ".jpg", directory)
        return FileProvider.getUriForFile(
            context,
            "${context.packageName}.fileprovider",
            file
        )
    }
}
```

The URI authority must match the provider authority in the manifest. A new temporary filename prevents a later capture from replacing the currently selected photo.

## 5. Protect persisted gallery access

When the user selects an image, it can be useful to retain read access after the picker closes:

```kotlin
context.contentResolver.takePersistableUriPermission(
    uri,
    Intent.FLAG_GRANT_READ_URI_PERMISSION
)
```

This does not grant access to all images. It requests persistence for only that URI. If the provider denies persistence, report an error and keep the previous selection.

If Android process state or app data is cleared, persisted URI access can still expire. The image provider is allowed to remove or revoke access.

[Previous: Project setup](01-project-setup.md) | [Next: ViewModel state](03-viewmodel-state.md)
