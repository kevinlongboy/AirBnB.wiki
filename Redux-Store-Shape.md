_Pseudo code for the Redux store state._

![](assets/logo/CraneBnB-logo-large.png)
***

```js

const store = {


    // Slice 1
    session: {

        // Branch A
        user: {
            id: Number,
            firstName: String,
            email: String,
            username: String,
            token: String,
        }
    },


    // Slice 2
    spots: {

        // Branch A
        // normalized objects
        allSpots: {
            [spotId]: {
                id: Number,
                ownerId: Number,
                address: String,
                city: String,
                state: String,
                country: String,
                lat: Number,
                lng: Number,
                name: String,
                description: String,
                price: Number,
                createdAt: String,
                updatedAt: String,
                avgRating: Number,
                previewImage: String,
            },
        },

        // Branch B
        singleSpotDetails: {
            id: Number,
            ownerId: Number,
            address: String,
            city: String,
            state: String,
            country: String,
            lat: Number,
            lng: Number,
            name: String,
            description: String,
            price: Number,
            createdAt: String,
            updatedAt: String,
            numReviews: Number,
            avgStarRating: Number,
            SpotImages: [
                {
                    id: Number,
                    url: String,
                    preview: Boolean,
                },
            ],
            Owner: {
                id: Number,
                firstName: String,
                lastName: String,
            },
        },

        // Branch C
        // normalized object
        singleSpotReviews: {
            [reviewId]: {
                id: Number,
                userId: Number,
                spotId: Number,
                review: String,
                stars: Number,
                createdAt: String,
                updatedAt: String,
                User: {
                    id: Number,
                    firstName: String,
                    lastName: String,
                },
                ReviewImages: [
                    {
                        id: Number,
                        url: String,
                    },
                ],
            },
        },
    },


    // Slice 3
    // normalized object
    reviews: {
        [reviewId]: {
            id: Number,
            userId: Number,
            spotId: Number,
            review: String,
            stars: Number,
            createdAt: String,
            updatedAt: String,
            User: {
                id: Number,
                firstName: String,
                lastName: String,
            },
            Spot: {
                id: Number,
                ownerId: Number,
                address: String,
                city: String,
                state: String,
                country: String,
                lat: Number,
                lng: Number,
                name: String,
                price: Number,
                previewImage: String,
            },
            ReviewImages: [
                {
                    id: Number,
                    url: String,
                },
            ],
        },
    },


   // Slice 4
    bookings: {

        // Branch A
        // normalized object
        userBookings: {
            [bookingId]: {
                id: Number,
                spotId: Number,
                Spot: {
                    id: Number,
                    ownerId: Number,
                    address: String,
                    city: String,
                    state: String,
                    country: String,
                    lat: Number,
                    lng: Number,
                    name: String,
                    price: Number,
                    previewImage: String,
                },
                userId: Number,
                startDate: String,
                endDate: String,
                createdAt: String,
                updatedAt: String,
            },
        },

        // Branch B
        // normalized object
        userReservations: {
            [spotId]: {
                id: Number,
                ownerId: Number,
                address: String,
                city: String,
                state: String,
                country: String,
                lat: Number,
                lng: Number,
                name: String,
                price: Number,
                previewImage: String,
                // normalized object
                Reservations: {
                    [bookingId]: {
                        id: Number,
                        spotId: Number,
                        userId: Number,
                        User: {
                            id: Number,
                            firstName: String,
                            lastName: String,
                        },
                        startDate: String,
                        endDate: String,
                        createdAt: String,
                        updatedAt: String,
                    },
                },
            },

        // Branch C
        // normalized object
        spotReservations: {
            [bookingId]: {
                id: Number,
                spotId: Number,
                Spot: {
                    id: Number,
                    ownerId: Number,
                    ownerName: String,
                    address: String,
                    city: String,
                    state: String,
                    country: String,
                    lat: Number,
                    lng: Number,
                    name: String,
                    price: Number,
                    previewImage: String,
                },
                userId: Number,
                User: {
                    id: Number,
                    firstName: String,
                    lastName: String,
                },
                startDate: String,
                endDate: String,
                createdAt: String,
                updatedAt: String,
            }
        },
    },
};

```
