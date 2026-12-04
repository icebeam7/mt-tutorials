# Select Gallery Images and Take Photos with Jetpack Compose

Build **PhotoChooser**, an Android app that can:

- select an existing photo from the system gallery or Photo Picker;
- take a new photo with the device camera app;
- keep the selected image in a `ViewModel`;
- preserve the unfinished camera destination across configuration changes;
- explain the Android permission model for gallery and camera access.

The tutorial uses Kotlin, Jetpack Compose, Material 3, AndroidX Activity Result contracts, `FileProvider`, Coil, and `SavedStateHandle`.

Use Android Studio's **Empty Activity** template with a minimum SDK of **API 29 (Android 10)** or newer.

## What you will learn

- use `PickVisualMedia` to request one image;
- use `TakePicture` with a temporary output URI;
- separate Android callbacks from Compose UI;
- keep UI state and pending capture state in a `ViewModel`;
- request runtime camera permission only when your app uses camera hardware directly;
- handle cancellation and unavailable camera or picker apps.
- copy the selected or captured image into the public gallery with `MediaStore`;
- keep publication status in the `ViewModel`;
- separate gallery-writing logic into a repository.

## Permission summary

This tutorial does not use broad photo-library permissions.

| Action | Permission in the app |
|---|---|
| Choose an existing image | None; Photo Picker grants temporary access to one selected URI |
| Take a photo with the external camera app | None; `FileProvider` grants temporary access to one output URI |
| Keep a private photo written by the app | None |
| Read camera hardware directly with CameraX | The `CAMERA` runtime permission |
| Use Android MediaStore to publish a photo | No storage permission on Android 10+ |

Do not add `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `READ_MEDIA_IMAGES`, or `READ_MEDIA_VISUAL_USER_SELECTED` for the basic implementation.

## Tutorial steps

| Step | Topic |
|---|---|
| [1. Project setup](01-project-setup.md) | Create the app and add dependencies |
| [2. Permissions and FileProvider](02-permissions-and-fileprovider.md) | Prepare safe image access and camera output |
| [3. ViewModel state](03-viewmodel-state.md) | Store the selection and pending capture URI |
| [4. Camera and gallery launchers](04-launchers.md) | Connect Compose to Android activity result contracts |
| [5. Compose UI and tests](05-compose-ui-and-testing.md) | Display the image and verify the complete flow |
| [6. Publish to the gallery](06-publish-to-gallery.md) | Copy the current image to `Pictures/PhotoChooser` |

[Start the tutorial](01-project-setup.md)
