#GoodCooks Post RESTful HTML Routes

| Path              |HTTP Verb  | Meaning                   |
|:------------------|:---------:|:--------------------------|
| recipes        | GET   | Show a page of recipes     |
| recipes/new    | GET    | Show a form to add a new recipe |
| recipes           | POST    | Create a new recipe |
| recipes/5           | GET    | Show a form with the id of 5|
| recipes/5/edit | GET    |Show a form to edit the recipe with the id of 5|
| recipes/5/     | PUT/PATCH(HTML-POST)  |Update a recipe with the id of 5  |
| recipes/5/delete      | DELETE(HTML-POST)  | Delete a recipe with the id of 5 |

#GoodCooks Post RESTful API Routes
