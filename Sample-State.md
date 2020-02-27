```js
{
  entities: {
    
    users: {
        1: {
            id: 1,
            username: "Yetta Raymond",        
        },
        2: {
            id: 2,
            username: "Melodios Valdez",
        }
    },

    organization: {
        1: {
            id: 1,
            name: "GoFlowers",
        },

        2: {
            id: 2,
            name: "TeriTerra",
        }
    },

    event: {
        1: {
            id: 1,
            title: "Rent Money",
            details: "...",
            code: "AbY846",
            organization_id: 2,
            ended: true
        },
        
        2: {
            id: 2,
            title: "Greenware Ewerywhere",
            details: "...",
            code: "Roa30L",
            organization_id: 1,
            ended: true
            },
     }
    

    questions: {
        1: {
            id: 1,
            body: "Do we have to pay?",
            user_id: 1,
            event_id: 1
        },

        2: {
            id: 2,
            body: "Are bills included?",
            user_id: 2,
            event_id: 1
        },

        3: {
            id: 3,
            body: "Who made the chicken soup? it smells delicious!!",
            user_id: 1,
            event_id: 1
        }
    },
    
    vote: {
        1: {
            user_id: 1,
            question_id: 1,
            is_upvote: false
        },

        2: {
            user_id: 2,
            question_id: 1,
            is_upvote: true
        },

        3: {
            user_id: 2,
            question_id: 2,
            is_upvote: false
        },
    }

    ui: {
        loading: true/false
        },

    errors: {
        login: ["Incorrect username/password"],
        question: ["Question body can't be blank"],
        },

    session: { currentUserId: 2 }
}
