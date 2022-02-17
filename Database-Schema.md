# `Users`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `first_name` | string | not null, indexed |
| `last_name` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `biography` | string | |
| `birthday` | date | |
| `location` | string | |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datatime | not null |
| `update_date` | datatime | not null |

- `user` `has_many` `friends`

-------------------------------------------------------------------------------------

# `Friends`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key |
| `friend_id` | string | not null, indexed, foreign key |
| `created_at` | datatime | not null |
| `update_date` | datatime | not null |

- `user` referenced by `user_id`
- friend `user` referenced `friend_id`

-------------------------------------------------------------------------------------

# `Friends`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key |
| `friend_id` | string | not null, indexed, foreign key |
| `created_at` | datatime | not null |
| `update_date` | datatime | not null |