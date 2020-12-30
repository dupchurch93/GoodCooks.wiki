# GoodCooks Post RESTful HTML Routes

| Path              |HTTP Verb  | Meaning                   |
|:------------------|:---------:|:--------------------------|
| /recipes        | GET   | Show a page of recipes     |
| /recipes/new    | GET    | Show a form to add a new recipe |
| /recipes           | POST    | Create a new recipe |
| /recipes/5           | GET    | Show a form with the id of 5|
| /recipes/5/edit | GET    |Show a form to edit the recipe with the id of 5|
| /recipes/5/     | PUT/PATCH(HTML-POST)  |Update a recipe with the id of 5  |
| /recipes/5/delete      | DELETE(HTML-POST)  | Delete a recipe with the id of 5 |
| /profile      | GET  | Show a page with user's profile info, cupboards, etc. |

# GoodCooks Post RESTful API Routes
| Path              |HTTP Verb  | Meaning                   |
|:------------------|:---------:|:--------------------------|
| /api/recipes        | GET   | Show a page of recipes     |
| /api/recipes    | POST    |Create a new recipe|
| /api/recipes/5          | GET    | Get the details of a recipe with id of 5 |
| /api/recipes/5          | PUT/PATCH    | Update a recipe with the id of 5|
| /api/recipes/5 | DELETE    |Delete a recipe with the id of 5|


API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Recipes](#recipes)
- [Ratings](#ratings)
- [Cupboards](#cupboards)

---
## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/session`
- [Sign Up](#sign-up) - `POST /api/users`
- [Log Out](#log-out) - `DELETE /api/session`
- [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`

---
### Log In

Logs in an existing user

#### `POST /api/session`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `credential` | `string` | `username` or `email` of the user logging in | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Sign Up

Creates a new user

#### `POST /api/users`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string` | Desired `username` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required                     |
| `password`        | `string` | Desired `password` of the new user  | required                     |
| `confirmPassword` | `string` | Repeated `password` of the new user | required, same as `password` |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

## Recipes

Endpoints for the `Recipes` resource:

- [Retrieve All Recipes](#retrieve-all-Recipes) - `GET /api/Recipes`
- [Retrieve a Single Recipe](#retrieve-a-single-Recipe) - `GET /api/Recipes/:id`
- [Create a Recipe](#create-a-Recipe) - `POST /api/Recipes`
- [Edit a Recipe](#edit-a-Recipe) - `PUT /api/Recipes/:id`
- [Delete a Recipe](#delete-a-Recipe) - `DELETE /api/Recipes/:id`

---

### Retrieve All Recipes

Retrieves all the Recipes

#### `GET /api/Recipes`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Recipes can be retrieved at one time               | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [Recipe object](#Recipe-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Recipe

Retrieves a single Recipe with the specified id

#### `GET /api/Recipes/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the Recipe to retrieve | required |

#### Returns

Returns a [Recipe object](#Recipe-object) if successful, and returns an error
otherwise.

---

### Create a Recipe

Creates a new Recipe for the current user, **requires authentication with a
cookie**

#### `POST /api/Recipes`

#### Body Parameters

| Parameter |        Type        | Description                               | Notes    |
| :-------- | :----------------: | :---------------------------------------- | :------- |
| `name`    | non-empty `string` | name of the Recipe being created | required |
| `description`    | non-empty `text` | description of the Recipe being created | required |
| `ingredients`    | non-empty `text` | ingredients of the Recipe being created | required |
| `instructions`    | non-empty `text` | instructions of the Recipe being created | required |

#### Returns

Returns the created [Recipe object](#Recipe-object) if successful, and returns an
error otherwise.

---

### Edit a Recipe

Edits an existing Recipe of the current user, **requires authentication with a
cookie**

#### `PUT /api/Recipes/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the Recipe to edit | required |

#### Body Parameters

| Parameter |        Type        | Description                               | Notes    |
| :-------- | :----------------: | :---------------------------------------- | :------- |
| `name`    | non-empty `string` | name of the Recipe being created | required |
| `description`    | non-empty `text` | description of the Recipe being created | required |
| `ingredients`    | non-empty `text` | ingredients of the Recipe being created | required |
| `instructions`    | non-empty `text` | instructions of the Recipe being created | required |

#### Returns

Returns the edited [Recipe object](#Recipe-object) if successful, and returns an
error otherwise.

---

### Delete a Recipe

Deletes an existing Recipe of the current user, **requires authentication with a
cookie**

#### `DELETE /api/Recipes/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the Recipe to edit | required |

#### Returns

Returns a [success message](#success-message) if successful, and returns an
error otherwise.

---
