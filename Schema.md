# users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null.                 |
| last_name       | string    | not null.                 |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

# videos
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | string    |                                |
| uploader_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on `uploader_id`
* index on `likes_id`
* `uploader_id` references  `users`
* `likes_id` references  `likes`

# comments
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| content      | string    | not null                       |
| commenter_id | integer   | not null, indexed, foreign key |
| video_id     | integer   | not null, indexed, foreign key |
| parent_id    | integer   | indexed                        |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* index on `commenter_id`
* index on `video_id`
* index on `likes_id`
* index on `parent_id`
* index on `video_id`
* `commenter_id` references  `users`
* `likes_id` references  `likes`
* `parent_id` references  `comments`

# likes
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| liker_id     | integer   | not null, indexed, foreign key |
| liked_value  | integer   | not null (-1 for dislike, 1 for dislike)|
| likes_obj_id | integer   | not null, indexed, foreign key |
| liked_type   | string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* index on `liker_id`
* index on `likes_obj_id`
* `likes_obj_id , liked_type` references  `comments` or `videos`
* `liker_id` references `users`

# views
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| video_id     | integer   | not null, indexed, foreign key |
| is_clicked?  | boolean   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `video_id` references `videos`
* index on `video_id`
* The view will only be counted after 5 seconds on the clicked video. 