``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "blue_macaw",      
            },
            2: {
                id: 2,
                username: "blue_toucan",
                imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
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
            currentUserId: 25
        }
    }
}