# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/user_id` - user show
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `books`
+ `GET /api/books` - returns relevant books (filtered by `shelf`/`params`)
+ `GET /api/books/:id` - returns book 

### `reviews`
+ `POST /api/books/:id/review` - review a book / add it to a shelf
+ `PATCH /api/books/:id/review` - update review / read status
+ `DELETE /api/books/:id/review` - remove a book from all shelves


---

## Frontend Routes
+ `/` - login
+ `/` - signup
+ `/` - homepage, currently reading shelf
+ `/users/:user_id` - user profile
+ `/books/:id` - book show
+ `/books/:id/review` - book review / read status
+ `/books/:id/review/edit` - book review / read status
