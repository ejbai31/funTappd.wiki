## users

| Column Name     | Datatype | Details               |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary key |
| email           | string   | not null, unique      |
| password_digest | string   | not null              |
| session_token   | string   | not null              |
| img_url         | string   | not null              |
| created_at      | datetime | not null              |
| updated_at      | datetime | not null              |

## beers 

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| type        | string    | not null              |
| abv         | integer   |                       |
| review_id   | integer   | not null, foreign key |
| brewery_id  | integer   | not null, foreign key |
| img_url     | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | notnull               |

## breweries 

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| location    | string    | not null              |
| review_id   | integer   | not null, foreign key |
| img_url     | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## reviews
### beer reviews 

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| beer_id     | integer   | not null, foreign key |
| rating      | integer   | not null              |
| review      | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

### brewery reviews

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| brewery_id  | integer   | not null, foreign key |
| rating      | integer   | not null              |
| review      | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## likes
### beer likes

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, primary key |
| beer_id     | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

### brewery likes

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, primary key |
| brewery_id  | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

