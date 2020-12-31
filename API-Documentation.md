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
| /recipes        | GET   | Show a page of recipes     |
| /recipes    | POST    |Create a new recipe|
| /recipes/5          | GET    | Get the details of a recipe with id of 5 |
| /recipes/5          | PUT/PATCH    | Update a recipe with the id of 5|
| /recipes/5 | DELETE    |Delete a recipe with the id of 5|


API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Recipes](#recipes)
- [Ratings](#ratings)
- [Cupboards](#cupboards)

---
## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /session`
- [Sign Up](#sign-up) - `POST /users`
- [Log Out](#log-out) - `DELETE /session`
- [Retrieve Single User](#retrieve-single-user) - `GET /users/:id`

---
### Log In

Logs in an existing user

#### `POST /session`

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

#### `POST /users`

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

- [Retrieve All Recipes](#retrieve-all-Recipes) - `GET /Recipes`
- [Retrieve a Single Recipe](#retrieve-a-single-Recipe) - `GET /Recipes/:id`

---

### Retrieve All Recipes

Retrieves all the Recipes

#### `GET /Recipes`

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

#### `GET /Recipes/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the Recipe to retrieve | required |

#### Returns

Returns a [Recipe object](#Recipe-object) if successful, and returns an error
otherwise.

## Cupboards

Endpoints for the `Cupboards` resource:

- [Retrieve All Cupboards](#retrieve-all-Cupboards) - `GET /Cupboards`
- [Retrieve a Single Cupboard](#retrieve-a-single-Cupboard) - `GET /Cupboards/:id`

---

### Retrieve All Cupboards

Retrieves all the Cupboards

#### `GET /Cupboards`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Cupboards can be retrieved at one time               | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [Cupboard object](#Cupboard-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Cupboard

Retrieves a single Cupboard with the specified id

#### `GET /Cupboards/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the Cupboard to retrieve | required |

#### Returns

Returns a [Cupboard object](#Cupboard-object) if successful, and returns an error
otherwise.

## Ratings

Endpoints for the `Ratings` resource:

- [Retrieve All Ratings For A Recipe](#retrieve-all-Ratings) - `GET /api/recipes/id/Ratings`
- [Retrieve a Single Rating](#retrieve-a-single-Rating) - `GET //Ratings/:id`

---

### Retrieve All Ratings

Retrieves all the Ratings

#### `GET /Ratings`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Ratings can be retrieved at one time               | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [Rating object](#Rating-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Rating

Retrieves a single Rating with the specified id

#### `GET /Ratings/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the Rating to retrieve | required |

#### Returns

Returns a [Rating object](#Rating-object) if successful, and returns an error
otherwise.
