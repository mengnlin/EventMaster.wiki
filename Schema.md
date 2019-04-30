# EventMaster wiki

## users 

| Column Name     | Data Type | Details                  |
|-----------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key    |
| `username`      | string    | not null, indexed,unique |
| `email`         | string    | not null, indexed,unique |
| `password_digest` | string    | not null                 |
| `session_token`   | string    | not null,indexed, unique |
|`profile_photo`    |string     |                          |
| `created_at`      | datetime  | not null                 |
| `updated_at`      | datetime  | not null             
    
* index on username, unique: true
* index on session_token, unique: true

## events 

| column name   | date type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `type`        |string     |not null                        |
| `description` | text      | not null                       |
|`location`     |string     | not null                       |
|`date_and_time` |date       |not null                        |
| `tag`         |string     |                                |
|`follower_id`  |integer    | foreign key                    |
| `image url`   | string    | not null                       |
| `author_id`   | integer   | nut null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       

* `author_id` references `users`
* `follower_id` references `users`
* index on `author_id`

## collections

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
|`collection_name`|string   | not null
| `user_id`     | integer   | not null, indexed, foreign key |
| `event_id`    | integer   | not null, indexed, foreign key |
| `create_at`   | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `event_id` references `events`
* index on [:event_id, :user_id], unique: true
* index on :user_id, unique: true

## Tickets
| Column name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `type`        | string    | not null                     |
| `price`      | integer   | not null                     |
| `quantity`    | integer   | not null                     |
| `event_id`    | integer   | not null,foreign key         |
| `user_id`     | integer   |foreign key                   |
| `create_at` | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

* `user_id` references `users`
* `event_id` references `events`
* index on [:event_id]