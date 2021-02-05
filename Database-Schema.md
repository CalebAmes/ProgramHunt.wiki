Schema for PostgresQL using Sequelize ORM

## `Devs (Users)`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |
| `profilePicture`  | string    |                           |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Programs` association
- Sequelize `hasMany` `Likes` association
  
## `Program (Products)`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null  UNIQUE                     |
| `description`        | text      | not null                       |
| `devId`              | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |
| `video`              | string    |                                |
| `image`              | string    |                                |

- `devId` references `Devs` table
- index on `devId`
- Sequelize `belongsTo` `Devs` association
- Sequelize `hasMany` `Likes` association
  
## `Likes`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `devId`           | integer   | not null, indexed, foreign key |
| `programId`       | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `devId`           | integer   | not null, indexed, foreign key |
| `comment`         | string    | not null, under 250 chars      |
| `programId`       | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `devId` references `Devs` table
- `programId` references `Programs` table
- unique index on `[programId, devId]`
- Sequelize `belongsTo` `Devs` association
- Sequelize `belongsTo` `Programs` association

> unique index on `[programId, devId]` will only not allow a chirp to be liked by
the same user more than once.

> We don't need a separate index for `programId` or `devId` because the index
on `[programId, devId]` adds it for us.