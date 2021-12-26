```javascript

{
    entitities: {
    users: {
            1: {
                id: 1,
                firstName: "Jason",
                lastName: "Chu",
                zipCode: 95131,
                reviews: []
            },
            2: {
                id: 2,
                firstName: "Isabelle",
                lastName: "Francesca",
                zipCode: 95131,
                reviews: [1,2]
            }
        },
    businesses: {
            1: {
                id: 1,
                name: "McDonalds",
                address: "123 fake street",
                state: "CA",
                zipCode: 95132,
                hoursOperation: "24/7",
                phoneNum: 1234567890,
                website: "www.mcdonalds.com",
                priceRange: "$",
                reviews: [2],
                categories: [1,2,4,5,6]
            },
            4: {
                id: 4,
                name: "Maggianos",
                address: "456 Little italy street",
                state: "CA",
                zipCode: 95111,
                hoursOperation: "11AM to 11PM",
                phoneNum: 9876543210,
                website: "www.maggianos.com",
                priceRange: "$$",
                reviews: [1],
                categories: [1,2,4]
            }
        },
        reviews: {
            1: {
                id:1,
                rating: 4.6,
                message: "The italian food here reminds me of the stuff I can find in ROME!",
                user_id: 2,
                business_id: 4
            }
            2: {
                id:2,
                rating: 2,
                message: "the worker here forgot ketchup for my fries and I suffered dry throat for a good 10 minutes, also got coffee spilled on me here :(",
                user_id: 2,
                business_id: 1,
            }
        },
        categories: {
            1: {
                id: 1,
                name: "Dinner"
            },
            2: {
                id: 2,
                name: "Restaurant"
            },
            3: {
                id: 3,
                name: "Asian"
            },
            4: {
                id: 4,
                name: "Coffee"
            },
            5: {
                id: 5,
                name: "Burger"
            },
            6: {
                id: 6,
                name: "Fast Food"
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect email and/or password"],
        review: ["Please fill in the rating", "Review message cannot be blank"]
    },
    session: {
        currentUser: 1
    }
}

```