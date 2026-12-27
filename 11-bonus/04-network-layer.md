# 04 — Network layer

Now we connect the app to TheMealDB with Retrofit and Kotlinx Serialization, as in the [Internet tutorial](../09-internet/02-models-and-services.md).

There is one new idea in this step: the JSON model (**DTO**) and the Room entity are **different classes**. The DTO mirrors the API; the entity mirrors our table. A small mapper function converts one into the other.

## 4.1 Why two models?

The API uses names like `strMeal` and `strMealThumb` and returns every value as a string. Our database uses clean names (`name`, `imageUri`) and extra columns the API does not know about (`isFavorite`, `isLocal`).

If we used a single class we would have to store API-specific details in the database, and any change in the API would break the database schema. Separating both models keeps each layer independent.

## 4.2 Create the DTOs

Create `MealDto.kt` in `data/remote` and use the following code:

```kotlin
package com.example.recipebox.data.remote

import kotlinx.serialization.Serializable

@Serializable
data class MealDto(
    val idMeal: String,
    val strMeal: String,
    val strCategory: String? = null,
    val strArea: String? = null,
    val strInstructions: String? = null,
    val strMealThumb: String? = null
)

@Serializable
data class MealsResponse(
    val meals: List<MealDto>? = null
)
```

Two details matter here:

- The API wraps the list in an object: `{ "meals": [ ... ] }`. That is why we need `MealsResponse`.
- When a search finds nothing, the API returns `{ "meals": null }`. If `meals` were declared as `List<MealDto>` (not nullable), deserialization would crash. Declaring it as `List<MealDto>?` makes the app safe.
- `strArea` and other fields can also be `null` for some meals, so they are nullable too.

## 4.3 Create the Retrofit service

Create `MealApi.kt` in `data/remote`. Here is the code:

```kotlin
package com.example.recipebox.data.remote

import retrofit2.http.GET
import retrofit2.http.Query

interface MealApi {

    @GET("api/json/v1/1/search.php")
    suspend fun searchMeals(@Query("s") name: String): MealsResponse

    @GET("api/json/v1/1/random.php")
    suspend fun randomMeal(): MealsResponse
}
```

- `@Query("s")` adds `?s=value` to the URL. With an empty string the API returns its default list of 25 meals, which is the list we will cache.
- `randomMeal()` returns one meal inside the same wrapper. We will use it in step 10 for the shake feature.

In the Internet tutorial we used `@Path` to put the id inside the URL. Here the API uses query parameters, so we use `@Query`.

## 4.4 Create the Retrofit instance

Create `RetrofitInstance.kt` in `data/remote` and use below code:

```kotlin
package com.example.recipebox.data.remote

import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit
import retrofit2.converter.kotlinx.serialization.asConverterFactory

object RetrofitInstance {
    private const val BASE_URL = "https://www.themealdb.com/"

    private val json = Json {
        ignoreUnknownKeys = true
        isLenient = true
    }

    val api: MealApi by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create(MealApi::class.java)
    }
}
```

`ignoreUnknownKeys = true` is essential here: every meal from TheMealDB has more than 40 fields (`strIngredient1`, `strMeasure1`, ...). We only declared six of them, and this option tells the parser to skip the rest.

## 4.5 Create the mapper

Create `MealMapper.kt` in `data/remote`. The code goes as follows:

```kotlin
package com.example.recipebox.data.remote

import com.example.recipebox.data.local.Recipe

fun MealDto.toRecipe(existing: Recipe? = null): Recipe {
    return Recipe(
        id = existing?.id ?: 0,
        remoteId = idMeal,
        name = strMeal,
        category = strCategory ?: "",
        area = strArea ?: "",
        instructions = strInstructions ?: "",
        imageUri = strMealThumb,
        isFavorite = existing?.isFavorite ?: false,
        isLocal = false,
        createdAt = existing?.createdAt ?: System.currentTimeMillis()
    )
}
```

This is a Kotlin **extension function**: it adds a `toRecipe()` method to `MealDto` without modifying the class.

The `existing` parameter is the key to a correct synchronization:

- if the recipe is **not** in the database yet, `existing` is `null`, so `id = 0` and Room will insert a new row.
- if the recipe **is** already in the database, we reuse its `id` (so `@Upsert` updates the same row) and its `isFavorite` value (so the user does not lose their favorites).

## 4.6 Build

Build the project. The network layer compiles but is not used yet. In the next step we add the connectivity monitor, and in step 06 the repository will combine Room and Retrofit.

[Previous: 03 — Room data layer](03-room-data-layer.md) | [Next: 05 — Connectivity monitor](05-connectivity-monitor.md)
