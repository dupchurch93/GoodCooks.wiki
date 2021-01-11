User-facing routes

## `/login`

Log In Page

### Routes Used

- [`GET /users/login`]
- [`POST/users/login`]

## `/register`

Registration page

### Routes Used

- [`GET /users/register`]
- [`POST /users/register`]

## `/home`

Authentication required to access

Navigation bar, list of recipes, list of user cupboards, "save", "cooked", and "favorite" recipe
buttons, user can rate the recipe on a 5 star scale

### API Routes Used

- [`GET /api/chirps`](./API-Documentation#retrieve-all-chirps)
- [`POST /api/recipes/saveRecipe`]
- [`POST /api/recipes/rateRecipe`]
- [`DELETE /api/recipes/unsaveRecipe`]
- [`DELETE /api/chirps/:id/likes`]
- [`PATCH /api/recipes/cookRecipe`]
- [`PATCH /api/recipes/uncookRecipe`]
- [`PATCH /api/recipes/favoriteRecipe`]
- [`PATCH /api/recipes/unfavoriteRecipe`]
- [`PATCH /api/recipes/updateRateRecipe`]
- [`DELETE /api/recipes/deleteRateRecipe`]
