# Database Schema
## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Project
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |

## Tool Bar
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |

## Todo Lists
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| project_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| author_id   | integer   | not null, foreign key |

## Project Home View
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| project_id  | integer   | not null, foreign key |

## Message Board
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| project_id  | integer   | not null, foreign key |

## Announcement
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| message_board_id  | integer   | not null, foreign key |
| user_id           | integer   | not null, foreign key |

## Schedule
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| project_id    | integer   | not null, foreign key |
| subcriber_id  | integer   | not null, foreign key |

## Deadline
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| author_id   | integer   | not null, foreign key |
| time        | datetime  | not null              |
| schedule_id | integer   | not null, foreign key |

## Upload Documents and Files
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| author_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |


## Message
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| body         | string    | not null              |
| author_id    | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| receiveer_id | integer   | not null, foreign key |



