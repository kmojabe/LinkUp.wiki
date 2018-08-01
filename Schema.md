Users

| Column Name | Data-Type | Details |
| :---         |     :---:      |    :---:                 |
| id           | integer        | not null, primary key    |
| username     | string         | not null, indexed      |
| email        | string         | not null, indexed, unique |