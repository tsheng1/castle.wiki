# Backend Routes

***

# HTML

* `GET / StaticPagesController#root`

***

# API Endpoints

## `users`

* `GET /api/users` - returns user information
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

## `reviews`

* `POST /api/homes/:home_id/reviews` - creates a new review
* `DELETE /api/homes/:home_id/reviews` - deletes a review
