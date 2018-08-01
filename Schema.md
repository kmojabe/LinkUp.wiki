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