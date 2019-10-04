## HTML

* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/show/:id` - returns a users profile
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listings`

* `GET /api/homes` - returns featured listings
* `GET /api/location/homes` - returns listings filtered by location 
* `GET /api/rooms/:id` - returns listing profile

### `saved_listings`

* `POST /api/homes/:listing_id/wishlist` - save a listing
* `GET /api/homes/wishlist` - returns saved listings
* `DELETE /api/homes/:listing_id/wishlist` - remove a saved listing

Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See Sample State.