# Users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_name       | varchar   | not null              |
| email           | varchar   | not null, unique      |
| password        | text      | not null              |
| hashed_password | text      | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

# Posts
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| user_id     | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

# Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| user_id     | integer   | not null, foreign key |
| chirp_id    | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |