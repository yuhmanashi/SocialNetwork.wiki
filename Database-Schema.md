## `users`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `first_name` | string | not null, indexed |
| `last_name` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `username` | string | unique |
| `biography` | string | |
| `birthday` | date | |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `update_date` | datetime | not null |

- `user` `has_many` `friends`
- `user` `has_many` `posts`
- `user` `has_many` `comments`

-------------------------------------------------------------------------------------

## `friends`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `friend_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `update_date` | datetime | not null |

- `user_id` refers to `user`
- `friend_id` refers to `user`

-------------------------------------------------------------------------------------

## `posts`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `update_date` | datetime | not null |

- `author_id` refers to `user`
- `post` `has_many` `comments`

-------------------------------------------------------------------------------------

## `comments`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `post_id` | integer | not null, indexed, foreign key |
| `parent_comment_id` | integer | optional, indexed, foreign key |
| `created_at` | datetime | not null |
| `update_date` | datetime | not null |

- `author_id` refers to `user`
- `post_id` refers to `post`
- `parent_comment_id` refers to a parent `comment` 