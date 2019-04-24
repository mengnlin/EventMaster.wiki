#EventMaster wiki

## users 

| Column Name     | Data Type | Details                  |
|-----------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key    |
| `username`      | string    | not null, indexed,unique |
| `email`         | string    | not null, indexed,unique |
| `password_digest` | string    | not null                 |
| `session_token`   | string    | not null,indexed, unique |
| `created_at`      | datetime  | not null                 |
| `updated_at`      | datetime  | not null                 
* index on username, unique: true
* index on session_token, unique: true

## events 

| column name   | date type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `image url`   | string    | not null                       |
| `author_id`   | integer   | nut null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
