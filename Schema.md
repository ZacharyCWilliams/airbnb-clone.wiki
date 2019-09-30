# Database Schema

## `users`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `email` | string | not null |
| `password_digest` | string | not null |
| `session_token` | text | not null | 
| `message_id` | integer | not null |

## `listings`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `address` | string | not null |
| `description` | text | not null | 
| `price` | integer | not null |
| `host_id` | integer | not null |
| `booking_id` | integer | not null | 
| `photo_id` | integer | not null |

## `hosts`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `message_id` | text | optional |
| `reviews ` | integer | not null |
| `listing_id` | integer | not null | 


## `messages`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `host_id` | integer | not null |
| `user_id` | integer | not null |
| `message ` | text | not null |



## `Bookings`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `date_range` | integer | not null |
| `listing_id` | string | not null |

## `Photos`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `url` | string | not null |
| `caption` | string | not null |
| `listing_id` | integer | not null |

