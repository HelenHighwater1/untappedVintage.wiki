# HTML
* `GET /` - `StaticPagesController#root`

# API Endpoints

## users
* `POST /api/users` -> sign up
* `GET /api/user/:id` -> view user's profile 
* `POST /api/user/:id`-> edit profile information


## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## beer 
* `GET /api/beer/:id` - returns beer's profile
* `POST` api/beer` - creates a new beer

## breweries
* `GET /api/brewery/:id` - returns breweries profile page
* `POST` api/brewery` - creates a new brewery

## reviews

* `GET /api/reviews` - returns relevant reviews (filtered by params)
* `GET /api/review/:id` - returns review
* `POST /api/review` - creates a review
* `PATCH /api/review/:id` - edit a review
* `DELETE /api/review/:id` - delete a review

