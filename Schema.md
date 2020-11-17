# Postgres Database Schema

### Users
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
| id | integer | not null, primary key |
| username | string | unique, indexed |
| first_name | string |  
| last_name | string |  
| age| integer | not null |
| email | string | not null, unique, indexed |
| password_digest | string | not null|
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on username, unique: true, 
* index on email, unique: true, 
* index on session_token, unique: true

### Pins
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
| id | integer | not null, primary key |
| link | string | not null|
| author_id | integer | not null, unique, indexed|
| board_id | integer | not null, unique, indexed|
| created_at | datetime | not null |
| updated_at | datetime | not null |

### Boards
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
| id | integer | not null, primary key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### Follows
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
| id | integer | not null, primary key |
| author_id | integer | not null, unique, indexed|
| created_at | datetime | not null |
| updated_at | datetime | not null |

