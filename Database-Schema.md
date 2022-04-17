![Tism Schema](https://user-images.githubusercontent.com/92398763/163736195-88d340b0-7648-44c2-b50b-d4173d095914.png)


## Users

| Column Name     | Data Type | Details                          |
| --------------- | --------- | -------------------------------- |        
| id              | integer   | primary key, not null            |
| name            | string    | maxLength: 40, not null          |
| email           | string    | maxLength: 255, not null, unique |
| hashed_password | string    | maxLength: 255, not null         |
| profile_image   | text      |                                  |
| about           | text      |                                  |
| created_at      | timestamp | not null                         |


## Posts

| Column Name     | Data Type | Details                          |
| --------------- | --------- | -------------------------------- |
| id              | integer   | primary key, not null            |
| user_id         | integer   | foreign key, not null            |
| title           | string    | maxLength: 80, not null          |
| body            | text      | not null                         |
| created_at      | timestamp | not null                         |
| updated_at      | timestamp | not null                         |

* `user_id` references `users` table


## Comments

| Column Name     | Data Type | Details                          |
| --------------- | --------- | -------------------------------- |
| id              | integer   | primary key, not null            |
| user_id         | integer   | foreign key, not null            |
| post_id         | integer   | foreign key, not null            |
| body            | text      | not null                         |
| created_at      | timestamp | not null                         |
| updated_at      | timestamp | not null                         |

* `user_id` references `users` table
* `post_id` references `posts` table


## Special Interests

| Column Name     | Data Type | Details                          |
| --------------- | --------- | -------------------------------- |
| id              | integer   | primary key, not null            |
| user_id         | integer   | foreign key, not null            |
| name            | string    | maxLength: 50, not null          |

* `user_id` references `users` table


## Stim Aids

| Column Name         | Data Type | Details                          |
| ------------------- | --------- | -------------------------------- |
| id                  | integer   | primary key, not null            |
| owner_id            | integer   | foreign key, not null            |
| image_url           | text      | not null                         |
| name                | string    | maxLength: 50, not null          |
| description         | text      | not null                         |
| noise_rating        | integer   |                                  |
| chew_rating         | integer   |                                  |
| texture_rating      | integer   |                                  |
| consistency_rating  | integer   |                                  |

* `owner_id` references `users` table


### Favorite Stim Aids

| Column Name         | Data Type | Details                            |
| ------------------- | --------- | ---------------------------------- |
| user_id             | integer   | primary key, foreign key, not null |
| stim_aid_id         | integer   | primary key, foreign key, not null |

* Joins `users` table with `stim_aids` table