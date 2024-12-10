# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string    | not null,                 |
| lastName    | string    | not null,                 |
| email       | string    | not null, unique          |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `chores`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ownerId     | integer   | not null, foreign key |
| name        | string    | not null              |
| assignedTo  | integer   | not null, foreign key |
| dueDate     | date      |                       |
| isCompleted | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `ownerId` references `users` table
* `assignedTo` references `users` table

## `expenses`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| ownerId       | integer   | not null, foreign key |
| name          | string    | not null              |
| category      | integer   | not null, foreign key |
| assignedTo    | integer   | not null, foreign key |
| billTotal     | float     | not null              |
| amountDue     | float     | not null              |
| isPaid        | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `ownerId` references `users` table
* `category` references `expenseCategories` table
* `assignedTo` references `users` table


## `expenseCategories`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated-at    | datetime  | not null                       |

