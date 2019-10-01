# Backend Routes

***

# HTML

* `GET / StaticPagesController#root`

***

# API Endpoints

## `users`

* `GET /api/users/:id` - returns user information
* `POST /api/users` - sign up

## `sessions`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `homes`

* `GET /api/homes` - shows relevant homes
* `GET /api/homes/:id` - returns a home listing
* `POST /api/homes` - creates a new home listing
* `PATCH /api/homes/:id` - edits a home listing
* `DELETE /api/homes/:id` - deletes a home listing

## `bookings`

* `POST /api/homes/:home_id/bookings` - creates a new booking
* `PATCH /api/homes/:home_id/bookings/:id` - edits an existing booking
* `DELETE /api/homes/:home_id/bookings/:id` - deletes a booking

## `reviews`

* `POST /api/homes/:home_id/reviews` - creates a new review
* `PATCH /api/homes/:home_id/reviews` - edits an existing review
* `DELETE /api/homes/:home_id/reviews` - deletes a review
