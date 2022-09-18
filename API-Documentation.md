# API routes used to interact with the database.

## Contents
1. [Session](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#session)
2. [User](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#users)
3. [Spots](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#spots)
4. [Reviews](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#reviews)
5. [Bookings](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#bookings)
6. [Spot-Images
](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#spot-imagesimageid)
7. [Review-Images](https://github.com/kevinlongboy/AirBnB/wiki/API-Documentation/_edit#review-imagesimageid)

_note: all routes are prepended with 'api/'_


***

## "/session"

> Get the Current User
> * Method: GET
> * URL: /api/session

> Log In a User
> * Method: POST
> * URL: /api/session


***

## "/users"

> Sign Up a User
> * Method: POST
> * URL: /api/users


***

## "/spots"

> Get all Spots
> * Method: GET
> * URL: /api/spots

> Create a Spot
> * Method: POST
> * URL: /api/spots

### "/spots/current"

> Get all Spots owned by the Current User
> * Method: GET
> * URL: /api/spots/current

### "/spots/:spotId"

> Get details of a Spot from an id
> * Method: GET
> * URL: /api/spots/:spotId

> Edit a Spot
> * Method: PUT
> * URL: /api/spots/:spotId

> Delete a Spot
> * Method: DELETE
> * URL: /api/spots/:spotId

### "/spots/:spotId/images"

> Add an Image to a Spot based on the Spot's id
> * Method: POST
> * URL: /api/spots/:spotId/images

### "/spots/:spotId/bookings"

> Get all Bookings for a Spot based on the Spot's id
> * Method: GET
> * URL: /api/spots/:spotId/bookings

> Create a Booking from a Spot based on the Spot's id
> * Method: POST
> * URL: /api/spots/:spotId/bookings

### "/spots/:spotId/reviews"

> Get all Reviews by a Spot's id
> * Method: GET
> * URL: /api/spots/:spotId/reviews

> Create a Review for a Spot based on the Spot's id
> * Method: POST
> * URL: /api/spots/:spotId/reviews


***

## "/reviews"

### "/reviews/current"

> Get all Reviews of the Current User
> * Method: GET
> * URL: /api/reviews/current

### "/reviews/:reviewId"

> Edit a Review
> * Method: PUT
> * URL: /api/reviews/:reviewId

> Delete a Review 
> * Method: DELETE
> * URL: /api/reviews/:reviewId

### "/reviews/:reviewId/images"
> Add an Image to a Review based on the Review's id
> * Method: POST
> * URL: /api/reviews/:reviewId/images


***

## "/bookings"

### "/bookings/current"

> Get all of the Current User's Bookings 
> * Method: GET
> * URL: /api/bookings/current

### "/bookings/:bookingId"

> Edit a Booking
> * Method: PUT
> * URL: /api/bookings/:bookingId

> Delete a Booking
> * Method: DELETE
> * URL: /api/bookings/:bookingId


***

## "/spot-images/:imageId"
> Delete a Spot Image
> * Method: DELETE
> * URL: /api/spot-images/:imageId


***

## "/review-images/:imageId"
>  Delete a Review Image
> * Method: DELETE
> * URL: /api/review-images/:imageId