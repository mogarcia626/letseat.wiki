## HTML
- `GET /StaticPagesController#root`
## API Endpoints
### `users`
- `POST /api/users` - Sign Up User
- `GET /api/users/:id` - User show page
- `PATCH /api/users/:id` - Update User
- `DELETE /api/users/:id` - Delete User

### `session`
- `POST   /api/session` - Sign In
- `DELETE /api/session` - Sign Out

### `restaurants`
- `GET    /api/restaurants` - restaurants search results
- `GET    /api/restaurant/:id` - restaurant details
- `POST   /api/user/:id/restaurant` - User can add his restaurant to the website
- `PATCH  /api/user/:id/restaurant/:id` - User can edit details about his restaurant
- `DELETE /api/user/:id/restaurant/:id` User can remove his restaurant from the website

### `reservations`
- `GET    /api/reservations` - See all reservations
- `GET    /api/reservation/:id` - See existing reservation
- `POST   /api/reservation` - create a new reservation
- `PATCH  /api/reservation/:id` - update existing reservation
- `DELETE /api/reservation/:id` - cancel reservation

### `reviews`
- `GET    /api/restaurant/:id/reviews/` - See all reviews
- `GET    /api/restaurant/:id/review/:id` - See individual review
- `POST   /api/review` - create a new review
- `PATCH  /api/review/:id` - edit an existing review
- `DELETE /api/review/:id` - delete an existing review


