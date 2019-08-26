## Frontend Routes
* `/`
* `/login`
* `/register`
* `/user/:userId`
* `/review/:playlistId`
* `/search`

***
## API Endpoints
### `auth`
* `POST /api/auth/login` - logs in user
* `POST /api/auth/register` - registers user
* `POST /api/auth/logout` - logs out user
* `GET /api/auth/user` - retrieves user data (account and token)
### `users`
* `GET /api/users` - returns users information
* `GET /api/user/:userID` - returns specific user info
* `POST /api/users` - sign up
* `PATCH /api/user/:userID` - updates user info
### `reviews`
* `GET /api/reviews/user/:userID` - returns reviews for specific account
* `GET /api/reviews/:reviewID` - returns specific review
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:reviewID` - update a review
* `DELETE /api/reviews/:reviewID` - delete a review
### `comments`
* `GET /api/comments/:commentID` - returns specific comment
* `POST /api/comments` - create a comment
### `search`
* `GET /api/search` - returns search results