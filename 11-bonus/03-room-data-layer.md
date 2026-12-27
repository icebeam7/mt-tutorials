# 03 — Room data layer

Room is the **source of truth** of RecipeBox. Everything the user sees comes from the local database, whether the data was downloaded from the internet or created by the user.

In this step we create the entity, the DAO, and the database singleton, following the same structure as the [Room tutorial](../08-room/03-entity-dao-database.md).

## 3.1 Design the entity

One table will store both kinds of recipes. To tell them apart we add two columns:

- `remoteId`: the `idMeal` value from the API, or `null` for recipes created by the user
- `isLocal`: `true` for recipes created by the user

When we refresh the data from the internet, we must **update the remote recipes without touching the local ones**, and we must **keep the favorites** the user already marked.

Create `Recipe.kt` in `data/local` and add the following code:

```kotlin
package com.example.recipebox.data.local

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "recipes")
data class Recipe(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val remoteId: String? = null,
    val name: String,
    val category: String = "",
    val area: String = "",
    val instructions: String = "",
    val imageUri: String? = null,
    val isFavorite: Boolean = false,
    val isLocal: Boolean = false,
    val createdAt: Long = System.currentTimeMillis()
)
```

About `imageUri`:

- for remote recipes it stores an `https://...` URL
- for local recipes it stores a `content://...` URI from the camera or the photo picker
- Coil can load both with the same composable, so the UI does not need to know the difference

## 3.2 Create the DAO

Create `RecipeDao.kt` in `data/local`. Here is the code:

```kotlin
package com.example.recipebox.data.local

import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import androidx.room.Upsert
import kotlinx.coroutines.flow.Flow

@Dao
interface RecipeDao {

    @Query("SELECT * FROM recipes ORDER BY isLocal DESC, name ASC")
    fun getAllRecipes(): Flow<List<Recipe>>

    @Query(
        "SELECT * FROM recipes " +
            "WHERE LOWER(name) LIKE '%' || LOWER(:query) || '%' " +
            "ORDER BY isLocal DESC, name ASC"
    )
    fun searchByName(query: String): Flow<List<Recipe>>

    @Query("SELECT * FROM recipes WHERE isFavorite = 1 ORDER BY name ASC")
    fun getFavorites(): Flow<List<Recipe>>

    @Query("SELECT * FROM recipes WHERE id = :recipeId")
    fun getRecipeById(recipeId: Long): Flow<Recipe?>

    @Query("SELECT * FROM recipes WHERE remoteId = :remoteId LIMIT 1")
    suspend fun getByRemoteId(remoteId: String): Recipe?

    @Query("SELECT COUNT(*) FROM recipes")
    suspend fun count(): Int

    @Upsert
    suspend fun upsert(recipe: Recipe): Long

    @Insert
    suspend fun insert(recipe: Recipe): Long

    @Update
    suspend fun update(recipe: Recipe)

    @Delete
    suspend fun delete(recipe: Recipe)
}
```

Notes:

- `ORDER BY isLocal DESC` puts the user's own recipes at the top of the list (`true` is stored as `1`).
- The queries that return `Flow` make the UI update automatically after an insert, update, or delete. We used the same idea in the Room tutorial.
- `getByRemoteId()` is a `suspend` function (not a `Flow`) because the repository needs the value once, during synchronization.
- `count()` tells us whether the database is empty, so we can synchronize automatically the first time the app runs.

### What is `@Upsert`?

`@Upsert` means **update or insert**:

- if the primary key does not exist (`id = 0`), Room inserts a new row
- if the primary key exists, Room updates that row

This is exactly what we need during synchronization: a recipe that was downloaded before should be updated in place (keeping its `id` and its `isFavorite` value), and a new one should be inserted. We will see how to combine it with `getByRemoteId()` in step 06.

## 3.3 Create the database singleton

Create `RecipeDatabase.kt` in `data/local`. Use the following code:

```kotlin
package com.example.recipebox.data.local

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(
    entities = [Recipe::class],
    version = 1,
    exportSchema = false
)
abstract class RecipeDatabase : RoomDatabase() {
    abstract fun recipeDao(): RecipeDao

    companion object {
        @Volatile
        private var INSTANCE: RecipeDatabase? = null

        fun getInstance(context: Context): RecipeDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    RecipeDatabase::class.java,
                    "recipebox_database"
                )
                    .fallbackToDestructiveMigration()
                    .build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

This is the same singleton pattern from the Room tutorial. The database file is named `recipebox_database`; remember this name for the Database Inspector in the last step.

## 3.4 Build

Build the project. KSP will generate the implementation of `RecipeDao` and `RecipeDatabase`. If the build fails, check that:

- the `ksp` plugin is applied in `app/build.gradle.kts`
- `room-compiler` is declared with `ksp(...)`, not `implementation(...)`

[Previous: 02 — Manifest, strings, and resources](02-manifest-strings-and-resources.md) | [Next: 04 — Network layer](04-network-layer.md)
