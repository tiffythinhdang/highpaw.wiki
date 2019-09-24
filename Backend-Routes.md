# Backend Routes

## API Endpoints
### `users`
* `POST /api/users/signup` - sign up
* `POST /api/users/login` - log in
* `PATCH /api/users/:id`- update profile / location
* `GET /api/users/:id` - gets a specific user's info

### `dogs`
* `POST /api/dogs/` - adds a dog
* `GET /api/dogs/:id` - shows a specific dog
* `GET /api/dogs/walk/:walkId` - shows all dogs in one walk
* `GET /api/dogs//user/:user_id` - shows all dogs that belongs to a user
* `DELETE /api/dogs/:id` - deletes a dog

### `requests`
* `POST /api/requests/walk/:walkId` - let current user make a pet request
* `GET /api/requests/walk/:walkId` - gets all requests associated with a walk
* `PATCH /api/requests/:id` - modifies a status of a request

### `walks`
* `GET /api/walks/` - gets all the walks near bounds
* `POST /api/walks/` - creates a walk
* `DELETE /api/walks/:id` - deletes a walk
* `GET /api/walks/:id` - shows one walks's info
