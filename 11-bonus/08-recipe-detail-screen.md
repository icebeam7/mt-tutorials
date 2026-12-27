# 08 — Recipe detail screen

The detail screen shows the full recipe: image, category, cuisine, and instructions. It also lets the user:

- mark or unmark the recipe as a **favorite** (any recipe)
- **delete** the recipe (only recipes created by the user)

## 8.1 Why delete only local recipes?

Remote recipes are a **cache**. If the user deleted one, it would reappear on the next synchronization, which is confusing. Local recipes belong to the user, so deleting them makes sense.

This is a good example of conditional UI based on data, like the `isNewProduct` logic in the [Room tutorial](../08-room/06-product-details-navigation.md): the same screen behaves differently depending on `recipe.isLocal`.

## 8.2 Create the detail screen

Create `RecipeDetailScreen.kt` in `ui/screen` and add the following code:

```kotlin
package com.example.recipebox.ui.screen

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Favorite
import androidx.compose.material.icons.filled.FavoriteBorder
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.AssistChip
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import coil3.compose.AsyncImage
import com.example.recipebox.R
import com.example.recipebox.ui.viewmodel.RecipeViewModel

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RecipeDetailScreen(
    recipeId: Long,
    viewModel: RecipeViewModel,
    onBackClick: () -> Unit
) {
    val recipeFlow = remember(recipeId) { viewModel.getRecipeById(recipeId) }
    val recipe by recipeFlow.collectAsStateWithLifecycle(initialValue = null)
    var showDeleteDialog by rememberSaveable { mutableStateOf(false) }

    if (showDeleteDialog) {
        AlertDialog(
            onDismissRequest = { showDeleteDialog = false },
            title = { Text(stringResource(R.string.delete_title)) },
            text = { Text(stringResource(R.string.delete_text)) },
            confirmButton = {
                TextButton(
                    onClick = {
                        recipe?.let { viewModel.deleteRecipe(it) }
                        showDeleteDialog = false
                        onBackClick()
                    }
                ) {
                    Text(stringResource(R.string.delete))
                }
            },
            dismissButton = {
                TextButton(onClick = { showDeleteDialog = false }) {
                    Text(stringResource(R.string.cancel))
                }
            }
        )
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(recipe?.name ?: "") },
                navigationIcon = {
                    IconButton(onClick = onBackClick) {
                        Icon(
                            imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                            contentDescription = stringResource(R.string.back)
                        )
                    }
                },
                actions = {
                    val current = recipe
                    if (current != null) {
                        IconButton(onClick = { viewModel.toggleFavorite(current) }) {
                            Icon(
                                imageVector = if (current.isFavorite) {
                                    Icons.Default.Favorite
                                } else {
                                    Icons.Default.FavoriteBorder
                                },
                                contentDescription = stringResource(R.string.favorite)
                            )
                        }
                    }
                }
            )
        }
    ) { paddingValues ->
        val current = recipe

        if (current == null) {
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center
            ) {
                CircularProgressIndicator()
                Spacer(modifier = Modifier.height(8.dp))
                Text(stringResource(R.string.loading))
            }
            return@Scaffold
        }

        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .verticalScroll(rememberScrollState())
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            AsyncImage(
                model = current.imageUri,
                contentDescription = stringResource(R.string.recipe_image),
                error = painterResource(R.drawable.ic_recipe_placeholder),
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(220.dp)
                    .clip(RoundedCornerShape(12.dp))
            )

            Text(
                text = current.name,
                style = MaterialTheme.typography.headlineSmall
            )

            val subtitle = listOf(current.category, current.area)
                .filter { it.isNotBlank() }
                .joinToString(" • ")
            if (subtitle.isNotBlank()) {
                Text(
                    text = subtitle,
                    style = MaterialTheme.typography.bodyLarge,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }

            if (current.isLocal) {
                AssistChip(
                    onClick = { },
                    label = { Text(stringResource(R.string.local_badge)) }
                )
            }

            Text(
                text = stringResource(R.string.instructions_label),
                style = MaterialTheme.typography.titleMedium
            )
            Text(
                text = current.instructions.ifBlank { "—" },
                style = MaterialTheme.typography.bodyMedium
            )

            if (current.isLocal) {
                Spacer(modifier = Modifier.height(8.dp))
                Button(
                    onClick = { showDeleteDialog = true },
                    modifier = Modifier.fillMaxWidth(),
                    colors = ButtonDefaults.buttonColors(
                        containerColor = MaterialTheme.colorScheme.error
                    )
                ) {
                    Icon(imageVector = Icons.Default.Delete, contentDescription = null)
                    Spacer(modifier = Modifier.width(8.dp))
                    Text(stringResource(R.string.delete))
                }
            }
        }
    }
}
```

## 8.3 Understand the detail screen

- **`remember(recipeId) { viewModel.getRecipeById(recipeId) }`** creates the Room `Flow` once per recipe id. Without `remember`, every recomposition would create a new flow and restart the collection.

- **`collectAsStateWithLifecycle(initialValue = null)`** turns the `Flow<Recipe?>` into Compose state. While Room has not answered yet, `recipe` is `null` and we show a progress indicator.

- Because the data comes from a Room `Flow`, **the screen updates by itself**: when the user taps the heart, the ViewModel updates the row, Room emits the new `Recipe`, and the icon changes. We never update the UI manually.

- **`val current = recipe`** copies the state into a local variable so Kotlin can smart-cast it from `Recipe?` to `Recipe` after the `null` check. Smart casts do not work directly on delegated properties.

- **`verticalScroll(rememberScrollState())`** makes the column scrollable, since instructions are long.

- **`rememberSaveable`** keeps the dialog open if the user rotates the device while the confirmation is visible.

- The delete confirmation uses `AlertDialog`, as in the Internet tutorial. After deleting, we call `onBackClick()` to return to the list, which updates automatically.

## 8.4 Connect the route

Open `RecipeApp.kt`, add the import:

```kotlin
import com.example.recipebox.ui.screen.RecipeDetailScreen
```

and replace the placeholder in the detail route:

```kotlin
        composable(
            route = "${RecipeDestinations.RECIPE_DETAIL}/{${RecipeDestinations.RECIPE_ID_ARG}}",
            arguments = listOf(
                navArgument(RecipeDestinations.RECIPE_ID_ARG) { type = NavType.LongType }
            )
        ) { backStackEntry ->
            val recipeId = backStackEntry.arguments?.getLong(RecipeDestinations.RECIPE_ID_ARG) ?: -1L
            RecipeDetailScreen(
                recipeId = recipeId,
                viewModel = viewModel,
                onBackClick = { navController.popBackStack() }
            )
        }
```

## 8.5 Run the app

Run the app and check the following:

1. Tap a recipe. The detail screen shows its image and instructions.

2. Tap the heart icon. It fills immediately. Go back: the list shows the heart next to that recipe.

3. Select the **Favorites** chip in the list: only favorite recipes appear.

4. Tap **Refresh** to synchronize again, then open the favorite recipe: it is **still a favorite**. This is the `existing?.isFavorite` logic from the mapper working.

5. The Delete button is not visible, because every recipe is remote so far. We will create local recipes in the next step.

[Previous: 07 — Navigation and recipe list](07-navigation-and-recipe-list.md) | [Next: 09 — Add a recipe with a photo](09-add-recipe-with-camera.md)
