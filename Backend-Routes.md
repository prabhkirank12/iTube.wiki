# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `POST /api/users` - Sign Up Page
* `GET /api/users/:id` - Renders the custom homepage for the user

## `session`
* `POST /api/session` - Log in Page
* `DELETE /api/session` - Log in Page

## `videos`
* `GET /api/videos/` - Shows the homepage
* `GET /api/videos/:id` - Returns a video matched by :id 
* `POST /api/videos` - Creates a new video
* `PATCH /api/videos/:id` - Edit/Update a video
* `DELETE /api/videos/:id` - Removes a video

## `comments`
* `GET /api/videos/:video_id/comments` - Returns a comment matched by :video_id 
* `POST /api/videos/:video_id/comments` - Creates a new comment
* `PATCH /api/comments/:id` - Edit/Update a comment
* `DELETE /api/comments/:id` - Removes a comment

## `likes`
* `GET /api/videos/:video_id/like` - Likes a video
* `GET /api/videos/:video_id/dislike` - Dislikes a video
