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