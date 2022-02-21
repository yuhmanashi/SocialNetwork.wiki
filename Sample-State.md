```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: 'Yao',
                lastName: 'Xu',
                email: 'yao@yao.com',
                biography: 'My name is Yao',
                birthday: '3/28/2000',
                location: 'Somewhere',
                friendsIds: [],
                postIds: [],
                commentIds: [],
            }
        },
        posts: {
            1: {
                id: 1,
                authorId: 1,
                body: 'POSTY POST',
            }
        },
        comments: {
            1: {
                id: 1,
                body: 'awesome post man',
                authorId: 1,
                postId: 1,
            }
        },
        session: {
            currentUser: 1
        },
        ui: {
            modalOpen: true
        },
        errors: {
            login: ["Invalid credentials"]
        }
    }
}