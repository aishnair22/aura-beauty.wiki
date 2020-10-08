``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Jane",
                lastName: "Smith",
                email: "janesmith@aa.io"
            }
        },
        products: {
            1: {
                id: 1,
                name: "Soft Pinch Liquid Blush",
                description: "A weightless, long-lasting liquid blush.",
                details: "Available in matte and dewy finishes.",
                ingredients: "Hydrogenated Polyisobutene, Hydrogenated Poly(C6-14 Olefin), etc...",
                how_to_use: "Use the doe-foot applicator and place 1-2 dots on each cheek.",
                price: 20,
                category: "Face"
            }
        },
        categories: {
            2: {
                id: 2,
                name: "Face"
            } 
        },
        shades: {
            1: {
                id: 1,
                name: "Bliss",
                image_url: "bliss_blush.png",
                productId: 1
            }
        },
        cartItems: {
            1: {
                id: 1,
                productId: 1,
                cartId: 1,
                quantity: 2
            },
            2: {
                id: 2,
                productId: 1,
                cartId: 15
                quantity: 1
            }
        },
        carts: {
            1: {
                id: 1,
                userId: 1
            }, 
            15: {
                id: 2,
                userId: 13
            }
        },
        reviews: {
            1: {
                id: 1,
                title: "Amazing!",
                body: "Love this product, it works so well!", 
                score: 5,
                authorId: 1,
                productId: 1
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect email/password combination"],
            reviewForm: ["Title cannot be blank, Body cannot be blank, Must be logged in to leave a review"]
        },
        session: { 
            currentUserId: 25,
            currentCartId: 1
        }
    }
}