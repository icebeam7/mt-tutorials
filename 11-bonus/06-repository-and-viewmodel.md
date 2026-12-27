# 06 — Repository and ViewModel

This is the heart of the offline-first pattern. The repository has **two data sources** (Room and Retrofit) and one rule:

> The UI always reads from Room. The network is only used to **refresh** Room.

## 6.1 Create the repository

Create `RecipeRepository.kt` in `data/repository`. The code is:

```kotlin
package com.example.recipebox.data.repository

import com.example.recipebox.data.local.Recipe
import com.example.recipebox.data.local.RecipeDao
import com.example.recipebox.data.network.NetworkMonitor
import com.example.recipebox.data.network.OfflineException
import com.example.recipebox.data.remote.MealApi
import com.example.recipebox.data.remote.MealDto
import com.example.recipebox.data.remote.toRecipe
import kotlinx.coroutines.flow.Flow
import retrofit2.HttpException
import java.io.IOException

class RecipeRepository(
    private val recipeDao: RecipeDao,
    private val api: MealApi,
    private val networkMonitor: NetworkMonitor
) {

    // --- Reading: always from Room ---

    val allRecipes: Flow<List<Recipe>> = recipeDao.getAllRecipes()

    val favoriteRecipes: Flow<List<Recipe>> = recipeDao.getFavorites()

    val isOnline: Flow<Boolean> = networkMonitor.isOnlineFlow

    fun searchRecipes(query: String): Flow<List<Recipe>> = recipeDao.searchByName(query)

    fun getRecipeById(recipeId: Long): Flow<Recipe?> = recipeDao.getRecipeById(recipeId)

    suspend fun hasLocalData(): Boolean = recipeDao.count() > 0

    // --- Refreshing: from the network into Room ---

    suspend fun syncFromNetwork(): Result<Int> {
        if (!networkMonitor.isOnline()) {
            return Result.failure(OfflineException())
        }

        return try {
            val meals = api.searchMeals("").meals.orEmpty()
            meals.forEach { dto -> saveRemoteMeal(dto) }
            Result.success(meals.size)
        } catch (e: HttpException) {
            Result.failure(e)
        } catch (e: IOException) {
            Result.failure(e)
        }
    }

    private suspend fun saveRemoteMeal(dto: MealDto): Long {
        val existing = recipeDao.getByRemoteId(dto.idMeal)
        val recipe = dto.toRecipe(existing)
        val rowId = recipeDao.upsert(recipe)
        return existing?.id ?: rowId
    }

    // --- Local changes made by the user ---

    suspend fun addLocalRecipe(recipe: Recipe): Long {
        return recipeDao.insert(recipe.copy(id = 0, remoteId = null, isLocal = true))
    }

    suspend fun toggleFavorite(recipe: Recipe) {
        recipeDao.update(recipe.copy(isFavorite = !recipe.isFavorite))
    }

    suspend fun deleteRecipe(recipe: Recipe) {
        recipeDao.delete(recipe)
    }
}
```

## 6.2 Understand the synchronization

Follow `syncFromNetwork()` step by step:

1. **Check connectivity first.** If `isOnline()` is `false`, return a failure with `OfflineException` without touching the network. This avoids a slow timeout and lets the UI show a precise message.

2. **Download the list.** `api.searchMeals("")` returns the 25 default meals. `.meals.orEmpty()` converts a `null` list into an empty one.

3. **Merge each meal into Room** with `saveRemoteMeal()`:
   - look for an existing row with the same `remoteId`
   - build the entity with `toRecipe(existing)`, which keeps the `id` and `isFavorite` of the existing row
   - `upsert()` updates the existing row or inserts a new one

4. **Return the number of recipes** so the UI can include it in the message, for example, `Synced 25 recipes from the internet`.

Notice what does **not** happen: local recipes (`isLocal = true`, `remoteId = null`) are never matched by `getByRemoteId()`, so synchronization never modifies or deletes them.

### Kotlin `Result`

`Result<T>` is a standard Kotlin class that holds either a successful value or an exception:

- `Result.success(25)`
- `Result.failure(OfflineException())`

The caller reads it with `onSuccess { value -> ... }` and `onFailure { error -> ... }`. In the Internet tutorial we returned `null` or `false` on errors; `Result` is a cleaner alternative because it also carries *why* the operation failed.

## 6.3 Create the `UiMessage` class

The ViewModel needs to tell the UI *"show this message"*. The message text lives in `strings.xml` (so it is translated), but the ViewModel does not have a `Context`. The solution is to send the **resource id** and let the UI resolve it.

Create `UiMessage.kt` in `ui/viewmodel` with the following helper definition:

```kotlin
package com.example.recipebox.ui.viewmodel

import androidx.annotation.StringRes

data class UiMessage(
    @StringRes val resId: Int,
    val arg: Int? = null
)
```

`arg` is the optional number for strings like `sync_success` (`Synced %1$d recipes`).

## 6.4 Create the ViewModel

Create `RecipeViewModel.kt` in `ui/viewmodel` and declare it as follows:

```kotlin
package com.example.recipebox.ui.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.recipebox.R
import com.example.recipebox.data.local.Recipe
import com.example.recipebox.data.network.OfflineException
import com.example.recipebox.data.repository.RecipeRepository
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.flatMapLatest
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

@OptIn(ExperimentalCoroutinesApi::class)
class RecipeViewModel(
    private val repository: RecipeRepository
) : ViewModel() {

    private val _searchQuery = MutableStateFlow("")
    val searchQuery: StateFlow<String> = _searchQuery.asStateFlow()

    private val _favoritesOnly = MutableStateFlow(false)
    val favoritesOnly: StateFlow<Boolean> = _favoritesOnly.asStateFlow()

    private val _isSyncing = MutableStateFlow(false)
    val isSyncing: StateFlow<Boolean> = _isSyncing.asStateFlow()

    private val _message = MutableStateFlow<UiMessage?>(null)
    val message: StateFlow<UiMessage?> = _message.asStateFlow()

    val isOnline: StateFlow<Boolean> = repository.isOnline
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = true
        )

    val recipes: StateFlow<List<Recipe>> =
        combine(_searchQuery, _favoritesOnly) { query, favoritesOnly ->
            query to favoritesOnly
        }
            .flatMapLatest { (query, favoritesOnly) ->
                when {
                    favoritesOnly -> repository.favoriteRecipes
                    query.isBlank() -> repository.allRecipes
                    else -> repository.searchRecipes(query)
                }
            }
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5000),
                initialValue = emptyList()
            )

    init {
        viewModelScope.launch {
            if (!repository.hasLocalData()) {
                syncFromNetwork()
            }
        }
    }

    fun onSearchChanged(value: String) {
        _searchQuery.value = value
    }

    fun onFavoritesOnlyChanged(value: Boolean) {
        _favoritesOnly.value = value
    }

    fun syncFromNetwork() {
        if (_isSyncing.value) return

        viewModelScope.launch {
            _isSyncing.value = true
            repository.syncFromNetwork()
                .onSuccess { count ->
                    _message.value = UiMessage(R.string.sync_success, count)
                }
                .onFailure { error ->
                    _message.value = errorMessage(error)
                }
            _isSyncing.value = false
        }
    }

    fun getRecipeById(recipeId: Long): Flow<Recipe?> = repository.getRecipeById(recipeId)

    fun addLocalRecipe(recipe: Recipe) {
        viewModelScope.launch {
            repository.addLocalRecipe(recipe)
        }
    }

    fun toggleFavorite(recipe: Recipe) {
        viewModelScope.launch {
            repository.toggleFavorite(recipe)
        }
    }

    fun deleteRecipe(recipe: Recipe) {
        viewModelScope.launch {
            repository.deleteRecipe(recipe)
        }
    }

    fun clearMessage() {
        _message.value = null
    }

    private fun errorMessage(error: Throwable): UiMessage {
        return if (error is OfflineException) {
            UiMessage(R.string.offline_message)
        } else {
            UiMessage(R.string.sync_failed)
        }
    }
}
```

## 6.5 Understand the ViewModel

Most of it should be familiar from the [ViewModel](../07-viewmodel/02-viewmodel-logic.md) and [Room](../08-room/04-repository-and-viewmodel.md) tutorials. The new parts include:

- **`combine(...)`** merges two flows (`_searchQuery` and `_favoritesOnly`) into one pair. Every time either of them changes, `flatMapLatest` picks the right Room query. In the Room tutorial we only had the search query; now we have two filters.

- **`isOnline`** converts the repository `Flow<Boolean>` into a `StateFlow` with `stateIn`, so the UI can collect it like any other state. The initial value is `true` to avoid flashing the offline banner before the first real value arrives.

- **`init { ... }`** runs once when the ViewModel is created. If the database is empty (first launch), it starts a synchronization automatically. On later launches the list appears instantly from Room.

- **`syncFromNetwork()`** ignores the call if a sync is already running, shows a progress state, and converts the `Result` into a `UiMessage`.

- **`_message` + `clearMessage()`** implement a one-time event: the UI shows the message and then clears it, so it does not reappear after rotation.

## 6.6 Create the factory

The ViewModel receives the repository, so we need a factory, exactly as before.

Create `RecipeViewModelFactory.kt` in `ui/viewmodel` and use below code:

```kotlin
package com.example.recipebox.ui.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import com.example.recipebox.data.repository.RecipeRepository

class RecipeViewModelFactory(
    private val repository: RecipeRepository
) : ViewModelProvider.Factory {

    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(RecipeViewModel::class.java)) {
            @Suppress("UNCHECKED_CAST")
            return RecipeViewModel(repository) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}
```

## 6.7 Build

Build the project. Everything below the UI is now complete:

- `RecipeViewModel`
- `RecipeRepository`
- `RecipeDao (Room)`
- `MealApi (Retrofit)`
- `NetworkMonitor (ConnectivityManager)`

The next step connects this logic to the screens.

[Previous: 05 — Connectivity monitor](05-connectivity-monitor.md) | [Next: 07 — Navigation and recipe list](07-navigation-and-recipe-list.md)
