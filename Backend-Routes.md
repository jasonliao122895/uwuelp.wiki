# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `businesses`
* `GET /api/businesses` - returns relevant businesses (filtered by data/params)
* `GET /api/businesses/:id` - returns business
* `POST /api/businesses` - creates a business

### `reviews`
* `GET` /api/businesses/:business_id/reviews - returns all the reviews for a business
* `POST` /api/businesses/:business_id/reviews - creates a review
* `PATCH` /api/businesses/:business_id/reviews/:review_id - updates a review
* `DELETE` /api/businesses/:business_id/reviews/:review_id - deletes a review

