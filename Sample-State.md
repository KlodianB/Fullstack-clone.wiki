```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "name@email.io",
                firstName: 'John',
                lastName: 'Doe',
                gender: 'male', 
                birthday: '1990-01-01', 
            }
        },
        posts: {
            1: {
                id: 1,
                authorId: 1,
                content: 'This is my first post',
            },
            2: {
                id: 2,
                authorId: 1,
                content: 'This is my second post',
            }
        },
        comments: {
            1: {
                id: 1,
                authorId: 1,
                postId: 1,
                content: 'First comment on first post',
            },
            2: {
                id: 2,
                authorId: 2,
                postId: 2,
                content: 'First comment on second post',
            }
        },
        likes: {
            1: {
                id: 1,
                userId: 1,
                postId: 2,
            },
            2: {
                id: 2,
                userId: 2,
                postId: 1,
            }
        },
        friendships: {
            1: {
                id: 1,
                friendId: 1,
                userId: 2,
                requestStatus: 'pending',
            },
            2: {
                id: 2,
                friendId: 2,
                userId: 3,
            }
        },
        session: { 
           currentUserId: 1 
        },
        errors: {
            login: ["Password is invalid."]
        },
        ui: {
            modal: "sign-up/login"
        }
    }
}
```