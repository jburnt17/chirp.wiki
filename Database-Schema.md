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

# Games
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| team_one    | integer   | not null              |
| team_two    | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

# Chirps
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| user_id     | integer   | not null, foreign key |
| game_id     | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

# Likes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | varchar   | not null, foreign key |
| chirp_id    | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

# Follows
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | varchar   | not null, foreign key |
| team_id     | integer   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

