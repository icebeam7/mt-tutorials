# 11 — Testing and recap

RecipeBox is complete. In this final step we verify the whole app with a test plan, inspect the database, and review everything you built.

## 11.1 Final test plan

Run each scenario and check the expected result.

### A. First launch (online)

| Action | Expected result |
|---|---|
| Uninstall the app and run it again with internet | The list is empty for a moment, then 25 recipes with images appear |
| Open **App Inspection → Database Inspector** → `recipebox_database` → `recipes` | 25 rows. `remoteId` is filled, `isLocal` is `0`, `imageUri` contains `https://...` |
| Open Logcat, filter `RecipeBoxLifecycle` | `onCreate`, `onStart`, `onResume` appear in order |

### B. Local data

| Action | Expected result |
|---|---|
| Add a recipe with a camera photo | It appears at the top of the list with the **My recipe** label |
| Refresh the Database Inspector | A new row with `remoteId = null`, `isLocal = 1`, and `imageUri` starting with `content://` |
| Mark two remote recipes as favorites, then tap **Refresh** | Both remain favorites after the sync (`isFavorite = 1` in the inspector) |
| Open the local recipe and delete it | It disappears from the list and from the table |

### C. Offline mode

| Action | Expected result |
|---|---|
| Enable airplane mode | The red offline banner appears; the list still shows every recipe with images already cached by Coil |
| Tap **Refresh** | Toast: *You are offline. Connect to the internet and try again.* |
| Search by name | Works (Room query, no network) |
| Add a local recipe | Works (local insert) |
| Tap **Surprise me** | Disabled. Shake the phone instead: the offline toast appears |
| Disable airplane mode | The banner disappears without restarting the app (`callbackFlow` emitted `true`) |

### D. Random recipe and sensor

| Action | Expected result |
|---|---|
| Shake the phone (or tap **Surprise me**) | A random recipe opens in the detail screen and is saved in Room |
| Press Home, shake, come back | Nothing happened while paused; shaking works again after `onResume` |

### E. Rotation and language

| Action | Expected result |
|---|---|
| Rotate the device on the list screen | Search text, favorites filter, and list are preserved (ViewModel) |
| Rotate while filling the form | All fields and the photo preview are preserved (`rememberSaveable`) |
| Change the device language to Spanish | Every text, including toasts, appears in Spanish |

## 11.2 Debugging checklist

If something does not work, these are the most common causes:

| Symptom | Check |
|---|---|
| Build error mentioning Room or KSP | KSP plugin applied in both Gradle files; `room-compiler` declared with `ksp(...)` |
| `SecurityException` about network state | `ACCESS_NETWORK_STATE` is declared in the manifest |
| `SecurityException: Permission Denial` from the camera | `android:authorities` in the manifest matches `"${context.packageName}.fileprovider"` in `PhotoFiles` |
| Images do not load but the list does | `coil-network-okhttp` dependency is missing |
| Crash when the search returns nothing | `MealsResponse.meals` must be nullable |
| Sync "works" but favorites are lost | `toRecipe(existing)` must reuse `existing.id` and `existing.isFavorite` |
| Shake triggers several times | Increase `SHAKE_COOLDOWN_MS` |

The rule that makes it all work: **the UI never reads from the network**. It observes Room, and Room is refreshed from the network only when it makes sense.

[Previous: 10 — Shake for a random recipe](10-shake-sensor-random-recipe.md) | [Back to overview](README.md)
