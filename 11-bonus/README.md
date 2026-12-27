# Bonus Assignment — RecipeBox: an offline-first app that brings everything together

This bonus assignment is a **capstone project**. You will build **RecipeBox**, an app that:

- downloads recipes from a public web service on the internet (TheMealDB)
- stores a **copy of those recipes in a local Room database**, so the app keeps working without internet
- lets the user **add their own recipes** to the local database, including a photo taken with the camera or chosen from the gallery
- marks recipes as favorites, searches them by name, and opens a detail screen
- detects whether the device is **online or offline** and adapts the UI
- lets the user **shake the phone** to discover a random recipe

The pattern you will learn is called **offline-first**: the local database is the single source of truth for the UI, and the network is only used to refresh that database.

## Web service

The app uses the free API from [TheMealDB](https://www.themealdb.com/api.php). No API key is required.

| Endpoint | Purpose |
|---|---|
| `https://www.themealdb.com/api/json/v1/1/search.php?s=` | list of recipes (25 meals) |
| `https://www.themealdb.com/api/json/v1/1/search.php?s=chicken` | search by name |
| `https://www.themealdb.com/api/json/v1/1/random.php` | one random recipe |

A meal looks like this (only the fields we use are shown):

```json
{
  "idMeal": "52772",
  "strMeal": "Teriyaki Chicken Casserole",
  "strCategory": "Chicken",
  "strArea": "Japanese",
  "strInstructions": "Preheat oven to 350° F. ...",
  "strMealThumb": "https://www.themealdb.com/images/media/meals/wvpsxx1468256321.jpg"
}
```

## What you already know (and where it is used here)

| Previous tutorial | Knowledge reused in RecipeBox |
|---|---|
| [01 — First app](../01-firstapp/README.md) | Kotlin data classes, Compose layouts, state, `LazyColumn`, Logcat |
| [03 — Activity lifecycle](../03-activity-lifecycle/README.md) | lifecycle callbacks and logs, lifecycle-aware sensor registration |
| [04 — Navigation](../04-navigation/README.md) | `NavHost`, routes, `navArgument`, `NavType.LongType` |
| [05 — Manifest and permissions](../05-manifest-permissions/README.md) | manifest entries, `uses-feature`, string resources in English and Spanish |
| [06 — Images, location, map](../06-image-location-map/README.md) | drawable resources, `painterResource`, runtime permission flow |
| [07 — ViewModel](../07-viewmodel/README.md) | `ViewModel`, `StateFlow`, state that survives rotation |
| [08 — Room](../08-room/README.md) | `@Entity`, `@Dao`, database singleton, repository, `Flow`, Database Inspector |
| [09 — Internet](../09-internet/README.md) | Retrofit, Kotlinx Serialization, repository with error handling |
| [10 — Photo gallery and camera](../10-photo-gallery-camera/README.md) | `TakePicture`, `PickVisualMedia`, `FileProvider`, Coil |

## What is new in this tutorial

| New topic | Why |
|---|---|
| **`ACCESS_NETWORK_STATE` permission + `ConnectivityManager`** | detect whether the device is online and show an offline banner. You will also learn the difference between *normal* and *dangerous* permissions |
| **Accelerometer sensor (`SensorManager`)** | new hardware: shake the device to load a random recipe |
| Offline-first architecture | Room is the source of truth; the network only refreshes it |
| `@Upsert` in Room | insert or update in one call, used to merge remote data without losing local changes |
| `callbackFlow` | turn an Android callback into a Kotlin `Flow` |
| Kotlin `Result` | return success or failure from the repository without exceptions reaching the UI |
| `rememberSaveable` | keep form fields and the pending camera photo across rotation |
| Coil network loading | show remote images and local photos with the same composable |

## Learning goals

By the end of this tutorial, you will be able to:

- combine Retrofit and Room in an offline-first repository
- keep locally created data when the remote data is refreshed
- detect connectivity changes and react in the UI
- store a photo URI in the database and display it with Coil
- read a hardware sensor in a lifecycle-aware way
- organize a medium-size Compose app in packages (`data`, `ui`, `util`)

## Tutorial structure

| Step | Topic |
|---|---|
| [01 — Project setup](01-project-setup.md) | create the project, add all dependencies, plan the packages |
| [02 — Manifest, strings, and resources](02-manifest-strings-and-resources.md) | permissions, features, `FileProvider`, EN/ES strings, placeholder drawable |
| [03 — Room data layer](03-room-data-layer.md) | `Recipe` entity, DAO with `@Upsert`, database singleton |
| [04 — Network layer](04-network-layer.md) | DTOs, Retrofit service, mapper from JSON to entity |
| [05 — Connectivity monitor](05-connectivity-monitor.md) | **new permission**: `ACCESS_NETWORK_STATE` and `ConnectivityManager` |
| [06 — Repository and ViewModel](06-repository-and-viewmodel.md) | offline-first repository, sync logic, UI state |
| [07 — Navigation and recipe list](07-navigation-and-recipe-list.md) | lifecycle logs, `NavHost`, list with search, favorites filter and offline banner |
| [08 — Recipe detail screen](08-recipe-detail-screen.md) | image, instructions, favorite toggle, delete local recipes |
| [09 — Add a recipe with a photo](09-add-recipe-with-camera.md) | form screen, camera and photo picker, save to Room |
| [10 — Shake for a random recipe](10-shake-sensor-random-recipe.md) | **new hardware**: accelerometer with `SensorManager` |
| [11 — Testing and recap](11-testing-and-recap.md) | offline test plan, Database Inspector, Logcat, challenges |

## Requirements

- Android Studio with an emulator or a physical device (a physical device is best for the shake feature)
- Minimum SDK **API 29 (Android 10)**
- Internet connection for the first synchronization

[Start the tutorial](01-project-setup.md)
