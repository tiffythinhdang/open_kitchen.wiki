## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `PATCH /api/users/:user_id` - update user's preferences on culinary experiences

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `reservations`
* `GET /api/search` - returns all available experiences filtered by params
* `GET /api/reservations` - returns all reservations that belongs to the current user
* `GET /api/reservations/:reservation_id` - returns an upcoming reservation
* `POST /api/reservations` - creates a reservation
* `PATCH /api/reservations/:reservation_id` - edits a reservation

### `comments`
* `POST /api/comments/` - posts a comment
* `PATCH /api/comments/:comment_id` - updates a comment
* `DELETE /api/comments/:comment_id`  - deletes a comment

### `favorites`
* `POST /api/favorites/` - favorites an experience
* `DELETE /api/favorites/:favorite_id` - unfavorites an experience

***

**_Note_:** 
* _There is no DELETE action for reservations. Users can still have references to their cancelled and past reservations._
* _Search is not nested under reservations as it will allow for easier maintenance and future expansion._