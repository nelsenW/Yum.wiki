## API Endpoints

### `users`
* `GET /api/users` - return the user info and/ or cart information 
* `POST /api/users` - sign up users
* `PATCH /api/users/:id` - edit user profile/ location

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - log out

### `Events`
* `GET /api/events` - getting all events by current user location
* `POST /api/events` - current user creating an event
* `DELETE /api/events/:id` - removing the created event
* `PATCH/PUT /api/events/:id` - edit the details of event
 
### `guest-reivews`
* `GET /api/guest-reivews` - getting all reviews of a product
* `POST /api/guest-reivews` - adding a review to a product
* `DELETE /api/guest-reivews/:id` - removing reviews from a product
* `PATCH/PUT /api/guest-reivews/:id` - edit a review if you are the right user 
  
### `host-reivews`
* `GET /api/host-reivews` - getting all reviews of a product
* `POST /api/host-reivews` - adding a review to a product
* `DELETE /api/host-reivews/:id` - removing reviews from a product
* `PATCH/PUT /api/host-reivews/:id` - edit a review if you are the right user 
