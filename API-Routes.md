## Auth/Users
Users can signup, log in and log out.
* `POST /api/signup` submit the form to signup
* `GET /api/signup` get an access to signup form.
* `POST /api/login` submit form to log in.
* `GET /api/session` get access to login form.
* `DELETE /api/session` logout from the session.

## Business Listings
* `POST /api/listing` create business listing
* `GET /api/listings` view the business listings on the site.
* `PUT /api/listing/:listingId` update the details of a listing.
* `DELETE /api/listing/:listingId` delete the listing from the site.

## Reviews and Ratings
* `POST /api/listings/:listingId/rating` add the rating to specific listing.
* `GET /api/listings/:listingId/ratings` get average rating of all the ratings given by users.
* `POST /api/listings/:listingId/review` add review on a specific listing.
* `GET /api/listings/:listingId/reviews` get all the reviews for a specific business listing.
* `PUT /api/listings/:listingId/review` update the review given by the logged in user.
* `DELETE /api/listings/:listingId/review` delete the review given by the logged in user.

## Search
* `GET /api/search/%search-input` search for the specific input.