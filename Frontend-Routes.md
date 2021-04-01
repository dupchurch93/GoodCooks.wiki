## User-facing routes

### `/login`

user Log In Page

### Routes Used

- [`GET /users/login`]
- [`POST/users/login`]

### `/register`

User Registration page

### Routes Used

- [`GET /users/register`]
- [`POST /users/register`]

### `/home`

Splash/landing page for users

- [`GET /`]
  - Displays random recipes as the center piece, links to the users cupboards, a search bar, and more.
  - Navigation bar, list of recipes, list of user cupboards, "save", "cooked", and "favorite" recipe buttons, user can rate the recipe on a 5 star scale

### `/recipes`

All routes pertaining to multiple or specific recipes

### Routes Used

- [`GET /recipes/`]
  - Displays all recipes as recipes cards for the user to browse
- [`GET /recipes/:id`]
  - Displays information about a specific recipe, including reviews, ingredients, and instructions
- [`GET /recipes/:id/review`]
  - Form for the user to rate the recipe. If already rated, displays rating and rating content.
- [`GET /recipes/search`]
  - Displays all recipes with names matching the query the user searched for in the search bar. Same display as the `/` with recipe cards

### `/cupboards`

All routes displays cupboard information which are saved recipes

### Routes Used

- [`GET /cupboards/saved`]
  - Displays all recipes that have been saved (includes cooked/favorited)
- [`GET /cupboards/cooked`]
  - Displays all recipes that have been previously marked as cooked
- [`GET /recipes/uncooked`]
  - Displays all recipes that have been saved, but not marked as cooked
- [`GET /recipes/favorited`]
  - Displays all recipes that have been saved and marked as a favorite

## API Routes Used

### Saving Recipes to a Cupboard
- [`POST /api/recipes/saveRecipe`]
  - Post savings the recipe to the default "saved' cupboard
- [`DELETE /api/recipes/unsaveRecipe`]
  - Delete will remove that recipe, which also uncooked and unfavorites the recipe

- [`PATCH /api/recipes/cookRecipe`]
  - Cookrecipe will mark the recipe as cooked in the saved default recipe cupboard
- [`PATCH /api/recipes/uncookRecipe`]
  - uncook recipe will set the cooked status to false in the recipe cupboard


- [`PATCH /api/recipes/favoriteRecipe`]
  - favoriteRecipe will set the favorite property as true in the default cupboard
- [`PATCH /api/recipes/unfavoriteRecipe`]
  - unfavorite will set the favorite property to false in the default cupboard

### Rating Recipes

- [`POST /api/recipes/rateRecipe`]
  - Posts a star rating for a specific recipe, specifically with null content as a user has to rate a recipe before a review (the content) can be left
- [`PATCH /api/recipes/updateRateRecipe`]
  - Patches the star rating value for a specific recipe
- [`POST /api/recipes/updateRateRecipe`]
  - Adds the content review to the rating recipe. Requires the specified recipe already have been rated by the user
- [`DELETE /api/recipes/deleteRateRecipe`]
  - Deletes the rating by the user for the specific recipe
