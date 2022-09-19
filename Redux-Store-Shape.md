# Pseudo code for the Redux store state.

```js

Store = {

    Spots: {
        allSpotsById: {
            1: {
                ownerId: 1,
                address: '210 8th Ave N',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.620224,
                lng: -122.340720,
                name: 'Queen Anne Condo',
                description: 'Eclectic',
                price: 1000
            },
            2: {
                ownerId: 2,
                address: '1632 77th Ave NE',
                city: 'Medina',
                state: 'WA',
                country: 'United States of America',
                lat: 47.628406,
                lng: -122.237693,
                name: 'Medina Mansion',
                description: 'Modest grandeur',
                price: 2500
            },
            3: {
                ownerId: 3,
                address: '62 Cedar St',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.614840,
                lng: -122.352372,
                name: 'Belltown Loft',
                description: 'Stylish with plenty of character',
                price: 200
            },
            4: {
                ownerId: 4,
                address: '2428 NW Market St',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.668678,
                lng: -122.386955,
                name: 'Ballard Apartment',
                description: 'Cozy and inviting',
                price: 300
            },
            5: {
                ownerId: 5,
                address: '1541 Grand Ave',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.614102,
                lng: -122.283928,
                name: 'Madrona House',
                description: 'Classic comfort',
                price: 150
            }
        },
        allSpotsByOwnerId: {
            1: {
                id: 1,
                address: '210 8th Ave N',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.620224,
                lng: -122.340720,
                name: 'Queen Anne Condo',
                description: 'Eclectic',
                price: 1000
            },
            2: {
                id: 2,
                address: '1632 77th Ave NE',
                city: 'Medina',
                state: 'WA',
                country: 'United States of America',
                lat: 47.628406,
                lng: -122.237693,
                name: 'Medina Mansion',
                description: 'Modest grandeur',
                price: 2500
            },
            3: {
                id: 3,
                address: '62 Cedar St',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.614840,
                lng: -122.352372,
                name: 'Belltown Loft',
                description: 'Stylish with plenty of character',
                price: 200
            },
            4: {
                id: 4,
                address: '2428 NW Market St',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.668678,
                lng: -122.386955,
                name: 'Ballard Apartment',
                description: 'Cozy and inviting',
                price: 300
            },
            5: {
                id: 5,
                address: '1541 Grand Ave',
                city: 'Seattle',
                state: 'WA',
                country: 'United States of America',
                lat: 47.614102,
                lng: -122.283928,
                name: 'Madrona House',
                description: 'Classic comfort',
                price: 150
            }
        },
        allSpotIds: [1, 2, 3, 4, 5]
    },

    Reviews: {
        allReviewsById: {
            1: { // Niles reviews Daphne’s
                spotId: 3,
                userId: 2,
                review: 'Placeholder text for review',
                stars: 5,
            },
            2: { // Daphne reviews Roz’s
                spotId: 4,
                userId: 3,
                review: 'Placeholder text for review',
                stars: 5,
            },
            3: { // Roz reviews Martin’s
                spotId: 5,
                userId: 4,
                review: 'Placeholder text for review',
                stars: 4.5,
            },
            4: { // Niles reviews Frasier’s
                spotId: 1,
                userId: 2,
                review: 'Placeholder text for review',
                stars: 3.5,
            },
            5: { // Frasier reviews Niles'
                spotId: 2,
                userId: 1,
                review: 'Placeholder text for review',
                stars: 3,
            },
        },
        allReviewsByUserId: {
            1: { // Frasier reviews Niles'
                id: 5,
                spotId: 2,
                review: 'Placeholder text for review',
                stars: 3,
            },
            2: {
                1: { // Niles reviews Daphne’s
                    spotId: 3,
                    review: 'Placeholder text for review',
                    stars: 5,
                },
                4: { // Niles reviews Frasier’s
                    spotId: 1,
                    review: 'Placeholder text for review',
                    stars: 3.5,
            },
            3: { // Daphne reviews Roz’s
                id: 2,
                spotId: 4,
                review: 'Placeholder text for review',
                stars: 5,
            },
            4: { // Roz reviews Martin’s
                id: 3,
                spotId: 5,
                review: 'Placeholder text for review',
                stars: 4.5,
            }
        },
    },
    allReviewsBySpotId: {
        1: { // Niles reviews Frasier’s
            id: 4,
            userId: 2,
            review: 'Placeholder text for review',
            stars: 3.5,
        },
        2: { // Frasier reviews Niles'
            id: 5,
            userId: 1,
            review: 'Placeholder text for review',
            stars: 3,
        },
        3: { // Niles reviews Daphne’s
            id: 1,
            userId: 2,
            review: 'Placeholder text for review',
            stars: 5,
        },
        4: { // Daphne reviews Roz’s
            id: 2,
            userId: 3,
            review: 'Placeholder text for review',
            stars: 5,
        },
        5: { // Roz reviews Martin’s
            id: 3,
            userId: 4,
            review: 'Placeholder text for review',
            stars: 4.5,
        }
    },
    allReviewIds: [1, 2, 3, 4, 5]
    }
}


```
