# Postgres Database Schema

### `users`
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
`id`  | integer | not null, primary key |
`username` | string | unique, indexed |
`first_name` | string |  
`last_name` | string |  
`age` | integer | not null |
`email` | string | not null, unique, indexed |
`password_digest` | string | not null|
`session_token` | string | not null, unique, indexed |
`created_at` | datetime | not null |
`updated_at` | datetime | not null |
* index on username, unique: true, 
* index on email, unique: true, 
* index on session_token, unique: true

### `pins`
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed|
| `board_pins_id` | integer | not null, indexed, foreign key|
| `title` | string | indexed |
| `description` | string |
| `comments` | string |
| `link` | string |
| `image` | | not null |
| `save` | boolean | default to null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on title, 
* index on author_id
* index on board_pins_id

### `boards`
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
`id` | integer | not null, primary key |
`author_id` | integer | not null, indexed, foreign key|
`board_pins_id` | integer | not null, indexed, foreign key|
`title` | string | not null, indexed |
`status` | boolean | default to false |
`date` | datetime` | 
`created_at` | datetime | not null |
`updated_at` | datetime | not null |

* index on title, 
* index on author_id
* index on board_pins_id

### `board_pins`
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
`id` | integer | not null, primary key |
`pin_id` | integer | not null, foreign key |
`board_id` | integer | not null, indexed|

* index on board_id
* index on pin_id

### `follows`
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
`id` | integer | not null, primary key |
`author_id` | integer | not null, indexed|
`follower_id` | integer 
`created_at` | datetime | not null |
`updated_at` | datetime | not null |

* index on author_id
