Users

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| username     | string         | not null, indexed      |
| email        | string         | not null, indexed, unique |
| category_id  | integer        | |
| location     | string         | not null |
| group_id     | integer        | |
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
| group_id     | integer        | |
| updated_at   | timestamp      | not null |
| photo_url    | string         | |
| created_at   | timestamp      | not null |
| category_id  | string         | not null |


Event

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| username     | string         | not null, indexed      |
| location     | string         | not null |
| member_id    | integer        | |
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
| updated_at   | timestamp      | not null |
| created_at   | timestamp      | not null |
