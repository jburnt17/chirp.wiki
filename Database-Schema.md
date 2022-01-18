# Users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, foreign key |
| user_name       | varchar   | not null              |
| email           | varchar   | not null, unique      |
| password        | text      | not null              |
| hashed_password | text      | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |