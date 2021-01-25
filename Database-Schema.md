## `USERS`

| column name       |  data type  |  details                           |
|:------------------|:-----------:|:-----------------------------------|
| `id`              |  integer    | not null, primary key |
| `userName`        |  string     | not null, unique                   |
| `firstName`       |  string     | not null                           |
| `lastName`        |  string     | not null                           |
| `email`           |  string     | not null, unique                   |
| `hashedPassword`  |  string     | not null                           |
| `createdAt`       |  timestamp  | not null                           |
| `updatedAt`       |  timestamp  | not null                           |

* Unique index on userName
* Unique index on email
* Sequelize belongsToMany UserHauntings through UserHauntings association
* Sequelize hasMany UserHauntings association (bookings, ratings, comments)



## `HAUNTINGS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `statusId`        |  integer     | not null, foreign key              |
| `locationName`    |  string      | not null, unique                   |
| `address`         |  string      | not null                           |
| `city`            |  string      | not null                           |
| `state`           |  string      | not null                           |
| `country`         |  string      | not null                           |
| `description`     |  text(750)   | not null                           |
| `imgPath`         |  string      | not null                           |

* Unique index on locationName
* Sequelize belongsToMany UserHauntings through UserHauntings association
* Sequelize hasMany UserHauntings association (bookings, ratings, comments)



## `USERHAUNTINGS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `userId`          |  integer     | not null, unique, foreign key      |
| `hauntingId`      |  integer     | not null, foreign key              |
| `statusId`        |  integer     | not null, foreign key              |
| `bookingStartDate`|  date        | not null                           |
| `bookingEndDate`  |  date        | not null                           |
| `rating`          |  string      | not null                           |
| `comment`         |  text(500)   | allow null                         |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |

* userId references Users table
* hauntingId references Hauntings table
* Sequelize belongsTo Users association
* Sequelize belongsTo UserHauntings 



## `FOLLOWS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `userId`          |  integer     | not null, unique, foreign key      |
| `followId`        |  integer     | not null, foreign key              |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |