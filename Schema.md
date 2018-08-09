Users

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| username     | string         | not null, indexed      |
| email        | string         | not null, indexed, unique |
| location     | string         | not null |
| updated_at   | timestamp      | not null |
| created_at   | timestamp      | not null |
| session_token| string         | not null |

Group

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| group_name   | string         | not null, indexed      |
| email        | string         | not null, indexed, unique |
| location     | string         | not null |
| moderator_id | integer        | not null|
| updated_at   | timestamp      | not null |
| created_at   | timestamp      | not null |
| category_id  | string         | not null |

JoinUserGroup

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| user_id      | group_id       | |

JoinUserCategory

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| user_id      | category_id       | |


Event

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| name         | string         | not null, indexed      |
| group_id     | integer         | not null |
| moderator_id | integer         | not null |
| location     | string         | not null |
| creator_id   | integer        | |
| updated_at   | timestamp      | not null |
| created_at   | timestamp      | not null |
 
Discussion

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| author_id    | integer        | not null |
| group_id     | integer        | |
| updated_at   | timestamp      | not null |
| created_at   | timestamp      | not null |

Category

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| name         | string         | not null |
| updated_at   | timestamp      | not null |
| created_at   | timestamp      | not null |
