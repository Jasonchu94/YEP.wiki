# HTML
+ `GET /StaticPagesController#root`

# API Endpoints(Backend)

## Users
+ GET `/api/user/:id` - Get user information by ID
+ POST `/api/user` - Sign up as a new user

## Business 
+ GET `/api/businesses`- Grabs all the businesses
+ GET `/api/businesses/:bus_id` - Grabs business page info by ID

## Reviews
+ GET `/api/businesses/:bus_id` - Show all reviews for that Business(id)
+ POST `/api/businesses/:bus_id` - Write a review for that Business(id)
+ PATCH `/api/businesses/:bus_id - Edit a review for that Business(id)
+ DELETE `/api/businessess/:bus_id - Delete a review for that Business(id)

## Sessions
+ POST `/api/sessions` - Sign in(Create new session)
+ DELETE `/api/sessions` - Sign out of session