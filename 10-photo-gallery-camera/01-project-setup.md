# 1 - Project setup

## 1. Create the Android project

In Android Studio:

1. Choose **New Project > Empty Activity**.
2. Set the name to `PhotoChooser`.
3. Set the package name to `com.example.photochooser`.
4. Select **Kotlin**.
5. Set the minimum SDK to **API 29 (Android 10)** (IMPORTANT!)
6. Finish creating the project.

The app uses Jetpack Compose and Material 3.

## 2. Add the dependencies

Open `app/build.gradle.kts` and add:

```kotlin
dependencies {
    // ...

    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.9.4")
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.4")
    implementation("io.coil-kt.coil3:coil-compose:3.3.0")
}
```

Coil will decode and scale the selected image for display. It does not need to load a full-size bitmap into your ViewModel.

Sync the project and build & run the app.

If you encounter an error `org.jetbrains.kotlin.util.FileAnalysisException: While analysing PhotoChooser/app/src/main/java/com/example/photochooser/MainActivity.kt:17:5: java.lang.IllegalArgumentException: source must not be null`, open `libs.versions.toml` and update the Kotlin version: `kotlin = "2.2.0"`

## 3. Plan the files

We will work with/create these Kotlin files:

```text
MainActivity.kt
PhotoChooserViewModel.kt
PhotoFiles.kt
PhotoRoute.kt
PhotoScreen.kt
PhotoFileProvider.kt
MediaStorePhotoRepository.kt
```

We will also add:

- `res/xml/file_paths.xml`;
- a `<provider>` entry in `AndroidManifest.xml`.

We will use the external camera app. It will not add a `CAMERA` permission or use CameraX.

[Overview](README.md) | [Next: Permissions and FileProvider](02-permissions-and-fileprovider.md)
