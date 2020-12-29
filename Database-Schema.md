Schema for PostgresQL using Sequelize ORM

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
- Sequelize `belongsToMany` `Recipes` through `Ratings` as `ReviewedRecipes` association
  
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



## `Likes`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `chirpId`         | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `chirpId` references `Chirps` table
- unique index on `[chirpId, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Chirps` association

> unique index on `[chirpId, userId]` will only not allow a chirp to be liked by
the same user more than once.

> We don't need a separate index for `chirpId` or `userId` because the index
on `[chirpId, userId]` adds it for us.
