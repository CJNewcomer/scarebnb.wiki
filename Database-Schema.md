## `USERS`

| column name       |  data type  |  details                           |
|:------------------|:-----------:|:-----------------------------------|
| `id`              |  integer    | not null, primary key              |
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
| `address`         |  varchar(255)| not null                           |
| `city`            |  string      | not null                           |
| `state`           |  string      | not null,                          |
| `country`         |  string      | not null                           |
| `description`     |  text(750)   | not null                           |
| `imgPath`         |  string      | not null                           |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |


## `BOOKINGS`