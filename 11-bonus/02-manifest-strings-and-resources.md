# 02 — Manifest, strings, and resources

In this step we prepare: 

- Permissions and features in the manifest
- The `FileProvider` for camera photos
- String resources in English and Spanish
- A placeholder drawable.

## 2.1 Permissions and features in the manifest

Open `AndroidManifest.xml` and add the following lines **before** the `<application>` element:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <uses-feature
        android:name="android.hardware.camera.any"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.sensor.accelerometer"
        android:required="false" />

    <application ...>
```

### `INTERNET`

Required to call the API, as in the [Internet tutorial](../09-internet/01-project-setup.md).

### `ACCESS_NETWORK_STATE` (new permission)

This permission allows the app to ask Android *"is there a network connection right now?"* and to receive notifications when the connection changes. We will use it in step 05 to show an offline banner and to avoid calling the server when there is no connection.

This is a good moment to remember an important classification:

| Type | Examples | Runtime dialog? |
|---|---|---|
| **Normal** permissions | `INTERNET`, `ACCESS_NETWORK_STATE`, `VIBRATE` | No. Declaring them in the manifest is enough. Android grants them at install time |
| **Dangerous** permissions | `SEND_SMS`, `CALL_PHONE`, `ACCESS_FINE_LOCATION`, `CAMERA` | Yes. The app must request them with `ActivityResultContracts.RequestPermission()` and the user can deny them |

In the [permissions tutorial](../05-manifest-permissions/03-permissions.md) and the [location tutorial](../06-image-location-map/03-location-permissions.md) we requested dangerous permissions at runtime. `ACCESS_NETWORK_STATE` is a **normal** permission, so there is no dialog and no `isGranted` check: it simply works once it is declared.

### `uses-feature`

- `android.hardware.camera.any` with `required="false"` means the app works even on a device without a camera.
- `android.hardware.sensor.accelerometer` with `required="false"` tells Google Play that the app uses the accelerometer but can run without it. We will check at runtime whether the sensor exists.

## 2.2 Register the `FileProvider`

The camera app needs a safe `content://` URI to write the photo. 

Create `RecipeFileProvider.kt` in the `util` package. Here is the code:

```kotlin
package com.example.recipebox.util

import androidx.core.content.FileProvider

class RecipeFileProvider : FileProvider()
```

Create the resource file `res/xml/file_paths.xml` (right-click `res` → New → Android Resource File → Resource type: XML, root element `paths`) with the following code:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <files-path
        name="camera_images"
        path="camera_images/" />
</paths>
```

Then add the provider **inside** `<application>` in the manifest, next to the generated `<activity>`:

```xml
<application ...>

    <provider
        android:name=".util.RecipeFileProvider"
        android:authorities="${applicationId}.fileprovider"
        android:exported="false"
        android:grantUriPermissions="true">
        <meta-data
            android:name="android.support.FILE_PROVIDER_PATHS"
            android:resource="@xml/file_paths" />
    </provider>

    <!-- keep the generated <activity> here -->

</application>
```

## 2.3 String resources (English)

As in the [strings tutorial](../05-manifest-permissions/02-strings.md), all the text of the app lives in resources so the UI can be translated.

Replace the content of `res/values/strings.xml` with:

```xml
<resources>
    <string name="app_name">RecipeBox</string>

    <!-- List screen -->
    <string name="recipes_title">Recipes</string>
    <string name="search_hint">Search by name</string>
    <string name="favorites_filter">Favorites</string>
    <string name="sync_button">Sync</string>
    <string name="add_recipe">Add recipe</string>
    <string name="empty_list">No recipes yet. Connect to the internet and tap Sync.</string>
    <string name="offline_banner">You are offline. Showing saved recipes.</string>
    <string name="local_badge">My recipe</string>
    <string name="surprise_me">Surprise me</string>
    <string name="shake_hint">Shake the phone to discover a random recipe</string>

    <!-- Messages -->
    <string name="sync_success">Synced %1$d recipes from the internet</string>
    <string name="sync_failed">Could not reach the server. Showing saved recipes.</string>
    <string name="offline_message">You are offline. Connect to the internet and try again.</string>

    <!-- Detail screen -->
    <string name="back">Back</string>
    <string name="favorite">Favorite</string>
    <string name="recipe_image">Recipe image</string>
    <string name="no_image">No photo yet</string>
    <string name="instructions_label">Instructions</string>
    <string name="loading">Loading...</string>
    <string name="delete">Delete</string>
    <string name="delete_title">Delete recipe?</string>
    <string name="delete_text">This action cannot be undone.</string>
    <string name="cancel">Cancel</string>

    <!-- Form screen -->
    <string name="new_recipe_title">New recipe</string>
    <string name="name_label">Name</string>
    <string name="category_label">Category</string>
    <string name="area_label">Cuisine</string>
    <string name="name_required">The name is required.</string>
    <string name="take_photo">Take photo</string>
    <string name="choose_photo">Choose from gallery</string>
    <string name="save_recipe">Save recipe</string>
    <string name="photo_canceled">Photo canceled.</string>
    <string name="no_camera_app">No camera app is available.</string>
    <string name="photo_error">Could not prepare the photo file.</string>
</resources>
```

`%1$d` in `sync_success` is a placeholder for a number. In Kotlin we will call `getString(R.string.sync_success, 25)` and Android will produce `Synced 25 recipes from the internet`.

## 2.4 String resources (Spanish)

Create the resource directory `res/values-es` and inside it a `strings.xml` file:

```xml
<resources>
    <string name="app_name">RecipeBox</string>

    <!-- List screen -->
    <string name="recipes_title">Recetas</string>
    <string name="search_hint">Buscar por nombre</string>
    <string name="favorites_filter">Favoritos</string>
    <string name="sync_button">Sincronizar</string>
    <string name="add_recipe">Agregar receta</string>
    <string name="empty_list">Aún no hay recetas. Conéctate a internet y toca Sincronizar.</string>
    <string name="offline_banner">Sin conexión. Mostrando las recetas guardadas.</string>
    <string name="local_badge">Mi receta</string>
    <string name="surprise_me">Sorpréndeme</string>
    <string name="shake_hint">Agita el teléfono para descubrir una receta al azar</string>

    <!-- Messages -->
    <string name="sync_success">Se sincronizaron %1$d recetas desde internet</string>
    <string name="sync_failed">No se pudo contactar al servidor. Mostrando las recetas guardadas.</string>
    <string name="offline_message">Sin conexión. Conéctate a internet e inténtalo de nuevo.</string>

    <!-- Detail screen -->
    <string name="back">Atrás</string>
    <string name="favorite">Favorito</string>
    <string name="recipe_image">Imagen de la receta</string>
    <string name="no_image">Aún sin foto</string>
    <string name="instructions_label">Instrucciones</string>
    <string name="loading">Cargando...</string>
    <string name="delete">Eliminar</string>
    <string name="delete_title">¿Eliminar receta?</string>
    <string name="delete_text">Esta acción no se puede deshacer.</string>
    <string name="cancel">Cancelar</string>

    <!-- Form screen -->
    <string name="new_recipe_title">Nueva receta</string>
    <string name="name_label">Nombre</string>
    <string name="category_label">Categoría</string>
    <string name="area_label">Cocina</string>
    <string name="name_required">El nombre es obligatorio.</string>
    <string name="take_photo">Tomar foto</string>
    <string name="choose_photo">Elegir de la galería</string>
    <string name="save_recipe">Guardar receta</string>
    <string name="photo_canceled">Foto cancelada.</string>
    <string name="no_camera_app">No hay una app de cámara disponible.</string>
    <string name="photo_error">No se pudo preparar el archivo de la foto.</string>
</resources>
```

Android picks the file automatically based on the device language. Remember: every `name` must exist in **both** files.

## 2.5 Placeholder drawable

Some recipes created by the user will not have a photo, and remote images can fail to download. We will show a vector drawable in those cases, as we did with drawable resources in the [images tutorial](../06-image-location-map/01-images-and-resources.md).

Create `res/drawable/ic_recipe_placeholder.xml` (right-click `drawable` → New → Drawable Resource File, root element `vector`) and replace its content with:

```xml
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="96dp"
    android:height="96dp"
    android:viewportWidth="24"
    android:viewportHeight="24">
    <!-- outer plate -->
    <path
        android:fillColor="#9E9E9E"
        android:pathData="M12,2C6.48,2 2,6.48 2,12s4.48,10 10,10 10,-4.48 10,-10S17.52,2 12,2zM12,20c-4.41,0 -8,-3.59 -8,-8s3.59,-8 8,-8 8,3.59 8,8 -3.59,8 -8,8z" />
    <!-- inner plate -->
    <path
        android:fillColor="#BDBDBD"
        android:pathData="M12,7c-2.76,0 -5,2.24 -5,5s2.24,5 5,5 5,-2.24 5,-5 -2.24,-5 -5,-5z" />
</vector>
```

Here is how it looks like:

![alt text](vector-drawable.png)

Vector drawables scale to any size without losing quality, which makes them ideal for placeholders and icons.

## 2.6 Build

Build the project. There is no visible change yet, but the manifest, provider, strings, and drawable must compile without errors before we write the data layer.

[Previous: 01 — Project setup](01-project-setup.md) | [Next: 03 — Room data layer](03-room-data-layer.md)
