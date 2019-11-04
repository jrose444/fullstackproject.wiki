USER

| Column Name     | Date Type | Details                   |
|-----------------|-----------|---------------------------|
| Id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

POSTS


| column Name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null, indexed, unique |
| author_id   | integer   | not null                  |
| body        | string    | not null                  |

Comments


| column Name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| post_id     | integer   | not null              |
| author_id   | integer   | not null              |
| body        | string    | not null              |
|             |           |                       |

