## Auth/Users
Users can signup, log in and log out.
* `POST /api/signup`
* `GET /api/signup`
* `POST /api/login`
* `GET /api/session`
* `DELETE /api/session`

## Business Listings
* `POST /api/listing`
* `GET /api/listings`
* `PUT /api/listing/:listingId`
* `DELETE /api/listing/:listingId`

## Reviews and Ratings
* `POST /api/listings/:listingId/rating`
* `GET /api/listings/:listingId/ratings`
* `POST /api/listings/:listingId/review`
* `GET /api/listings/:listingId/reviews`
* `PUT /api/listings/:listingId/review`
* `DELETE /api/listings/:listingId/review`

## Search
* `GET /api/search/%search-input`