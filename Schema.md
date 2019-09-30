# Database Schema

## `users`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique | 
| `message_id` | integer | not null, foreign key |
| `wallet` | integer | not null |

## `listings`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `address` | string | not null |
| `description` | text | not null | 
| `price` | integer | not null |
| `host_id` | integer | not null, foreign key |
| `booking_id` | integer | not null, foreign key | 
| `photo_id` | integer | not null, foreign key |

## `hosts`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `message_id` | text | optional, foreign key |
| `listing_id` | integer | not null, foreign key | 


## `messages`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `host_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `message ` | text | not null |

## `Bookings`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `date_range` | integer | not null |
| `listing_id` | string | not null, foreign key |  

## `Photos`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `url` | string | not null |
| `caption` | string | not null |
| `listing_id` | integer | not null, foreign key |
