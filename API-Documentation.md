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