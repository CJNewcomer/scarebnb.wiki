## `USERS`

| column name       |  data type  |  details                           |
|:------------------|:-----------:|:-----------------------------------|
| `id`              |  integer    | not null, primary key, foreign key |
| `userName`        |  string     | not null, unique                   |
| `firstName`       |  string     | not null                           |
| `lastName`        |  string     | not null                           |
| `email`           |  string     | not null, unique                   |
| `hashedPassword`  |  string     | not null                           |
| `createdAt`       |  timestamp  | not null                           |
| `updatedAt`       |  timestamp  | not null                           |


## `HAUNTINGS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `locationName`    |  string      | not null, unique                   |
| `address`         |  string      | not null                           |
| `city`            |  string      | not null                           |
| `state`           |  string      | not null                           |
| `country`         |  string      | not null                           |
| `description`     |  text(750)   | not null                           |
| `imgPath`         |  string      | not null                           |


## `USERHAUNTINGS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `userId`          |  integer     | not null, unique, foreign key      |
| `hauntingId`      |  integer     | not null, foreign key              |
| `bookingStatus`   |  string      | not null                           |
| `bookingStartDate`|  date        | not null                           |
| `bookingEndDate`  |  date        | not null                           |
| `rating`          |  string      | not null                           |
| `comment`         |  text(500)   | allow null                         |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |


## `FOLLOWS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `userId`          |  integer     | not null, unique, foreign key      |
| `followId`        |  integer     | not null, foreign key              |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |