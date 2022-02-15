![MVP-schema-two-crud](https://user-images.githubusercontent.com/61633951/154145881-c8ed12a1-7334-48a5-8061-113475802358.png)

## Users

| column name     | data type     | details                 |
|-----------------|---------------|-------------------------|
| id              | int           | not null, pk, increment |
| username        | string        | not null                |
| display_name    | string        |                         |
| hashed_password | binary_string | not null                |
| image_url        | string        |                         |
| header_url       | string        |                         |
| bio             | string        |                         |

## Songs

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| user_id     | int       | not null, foreign key   |
| genre_id    | int       | not null, foreign key   |
| url         | int       | not null                |
| title       | string    | not null                |
| artist      | string    | not null                |
| description | string    |                         |
| length      | decimal   |                         |
| public      | boolean   |                         |

## Comments

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| song_id     | int       | not null                |
| user_id     | int       | not null                |
| content     | string    | not_null                |
| time        | decimal   |                         |

## Genres

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| name        | string    | not null                |