```

    entities: {
        users: {
            1: {
                id: 1,
                name: "Billy Phan",
                email: "billy.phan4@gamil.com",
            },
            1: {
                id: 2,
                name: "Bob Dole",
                email: "BobDole714@gamil.com",
            },
            3: {
                id: 3,
                name: "John Doe",
                email: "mysteryman@yahoo.com",
            },
        },
        products: {
            1: {
                id: 1,
                title: "Fidget Activity Mat",
                bulllet: 
                    [
                        "bullet1", 
                        "bullet2",
                        "bullet3", 
                        "bullet4", 
                        "bullet5"
                    ],
                description: "This should be nore more than 300 characters long",
                price: 45.00,
                quantity: 50 
            },
            1: {
                id: 1,
                title: "Pour Over Coffee Filter Steel",
                bulllet: 
                    [
                        "Made out of stainless steel", 
                        "No filter paper needed",
                    ],
                description: "Enjoy a good cup of coffee that is environment friendly",
                price: 13.99,
                quantity: 12 
            },
            1: {
                id: 1,
                title: "Sora from Kingdom Hearts Action Figure",
                bulllet: 
                    [
                        "Comes with the keyblade", 
                        "Not suitable for children under 3",
                        "1 year warranty", 
                        "Other accessories not included",
                        "Collectors item"
                    ],
                description: "People say he is overpowered in Super Smash Bros",
                price: 64.99,
                quantity: 2 
            },
        },
        cart_items: {
            1: {
                quantity: 3,
                product_id: 1,
                user_id: 1,
            },
            2: {
                quantity: 12,
                product_id: 2,
                user_id: 2,
            },
            3: {
                quantity: 2,
                product_id: 1,
                user_id: 3,
            },
    	},
        reviews: {
            1: {
                user_id: 1,
                product_id: 2,
                rating: 4.5,
                comment: "This is the best item I've sever used.  I would give it a 10 if I could",
            },
            1: {
                user_id: 2,
                product_id: 6,
                rating: 3,
                comment: "Product did its job, but it was a bit on the pricier side"
            },
            1: {
                user_id: 5,
                product_id: 10,
                rating: 1.3,
                comment: "This product broke after 1 use.  I would not recommend this product to anyone",
            },
        }
    }
```