- users are hosts (can delete hosts table)
- delete wallet in users table (auto booking)
- status string on bookings (pending, approved, denied)

# Database Schema

## `users`

|column name | data type | details|
| -- | -- | -- |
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
| `description` | text | not null | 
| `price` | integer | not null |
| `host_id` | integer | not null, foreign key |
| `booking_id` | integer | not null, foreign key | 
| `user_id` | integer | optional, foreign key |

* a `listing` belongs_to a `host`
* a `listing` has_many `photos`
* a `listing` has_many `bookings`
- make booking belongs_to user 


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