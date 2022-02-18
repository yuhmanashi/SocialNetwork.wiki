## HTML
- `GET /StaticPagesController#root`

## API Endpoints
## `users`
- `GET /api/users` - homepage/index
- `GET /api/users/:id` - user profile page
- `POST /api/users` - signup page
- `PATCH /api/users/:id` - update profile

## `sessions`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

## `friends`
- `GET /api/friends` - see all friends
- `POST /api/friends` - add a friend
- `DELETE /api/friends/:id` - delete a friend

## `posts`
- `GET /api/posts` - all user posts
- `GET /api/posts/:id` - specific post
- `POST /api/posts` - new post
- `PATCH /api/posts/:id` - update a post
- `DELETE /api/posts/:id` - delete a post

## `comments`
- `GET /api/:post_id/comments` - all comments on a post
- `POST /api/:post_id/comments` - add comment to a post
- `PATCH /api/:post_id/comments/:id` - edit a comment
- `DELETE /api/:post_id/comments/:id` - delete a comment
