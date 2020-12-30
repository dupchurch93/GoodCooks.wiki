Schema for PostgresQL using Sequelize ORM
![Database Schema Image](https://dbdiagram.io/embed/5febc6549a6c525a03bca5b9)
[[images/goodCooksSchema2.png]]

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Recipes` association
- Sequelize `hasMany` `Reviews` association
  
## `Recipes`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | text      | not null                       |
| `ingredients`        | text      | not null                       |
| `instructions`       | text      | not null                       |
| `authorId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- index on `authorId`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Ingredients` association
- Sequelize `hasMany` `Ratings` association
- Sequelize `belongsToMany` `Cupboards` through `CupboardRecipes`

## `Cupboard`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `name`            | string    | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table`
- Sequelize `belongsToMany` `Recipes` through `CupboardRecipes` as `savedCupboards` association 


## `Cupboard_Recipes` (Join Table)

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
|`id`               | integer   | not null, primary key          |
|`cupboardId`       | integer   | not null, foreign key          |
|`recipeId`         | integer   | not null, foreign key          |


## `Ratings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
|`id`              | integer    | not null, primary key          |
|`userId`          | integer    | not null, foreign key          |
|`content`         | text       | not null                       |
|`starRating`      | integer    | not null, min 1, max 5         |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `Recipe_Ratings` (Join Table)

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
|`id`               | integer   | not null, primary key          |
|`ratingdId`        | integer   | not null, foreign key          |
|`recipeId`         | integer   | not null, foreign key          |