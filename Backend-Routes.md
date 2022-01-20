# HTML
* `GET /` - `StaticPagesController#root`

# API Endpoints

## users
* `POST /api/users` - sign up
* `GET /api/user/:user_id` - view user's profile 
* `PATCH /api/user/:user_id`- edit profile information


## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## beer 
* `GET /api/beer/:beer_id` - returns beer's profile
* `POST api/beer` - creates a new beer

## breweries
* `GET /api/brewery/:brewery_id` - returns breweries profile page
* `POST api/brewery` - creates a new brewery

## reviews

* `GET /api/reviews` - returns relevant reviews (filtered by params)
* `GET /api/review/:review_id` - returns review
* `POST /api/review` - creates a review
* `PATCH /api/review/:review_id` - edit a review
* `DELETE /api/review/:review_id` - delete a review

