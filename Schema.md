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
| `listing_id`| integer | not null, foreign key | 

* a `user` has_many `messages`
* a `user` has_many `listings` (user can save listings)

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
| `user_id` | integer | optional, foreign key |

* a `listing` belongs_to a `host`
* a `listing` has_many `photos`
* a `listing` has_many `bookings`
* a `listing` belongs_to a `user` (can be saved/booked by a user)

## `hosts`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `message_id` | text | optional, foreign key |
| `listing_id` | integer | not null, foreign key | 

* a `host` has_many `listings`
* a `host` has_many `messages`


## `messages`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `host_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `message ` | text | not null |

* a `message` belongs_to a `host`
* a `message` belongs_to a `user`

## `Bookings`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `date_range` | integer | not null |
| `listing_id` | string | not null, foreign key |  

* a `booking` belongs_to a listing

## `Photos`

|column name | data type | details|
| -- | -- | -- |
| `id` | integer | not null, primary key |
| `url` | string | not null |
| `caption` | string | not null |
| `listing_id` | integer | not null, foreign key |

* a photo belongs_to a `listing`
