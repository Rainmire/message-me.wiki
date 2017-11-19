# Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        display_name: 'Rexxar',
        profile_img: 'https://example.com/abc.jpg',
      },
      2: {
        id: 2,
        display_name: 'Mitch',
        email: 'mitch123@gmail.com',
        profile_img: 'https://example.com/abc.jpg',
        friends: [...user_ids],
        conversations: [...convo_ids]
      },
      3: {
        id: 3,
        display_name: 'Thrall',
        profile_img: 'https://example.com/abc.jpg',
      }
    },
    group_convos: {
      11: {
        id: 11,
        title: "Secret Chat",
        convo_img: "http://example.com/abc.jpg",
        members: [...user_ids],
        messages: [...message_ids]
      },
      23: {
        id: 23,
        title: "Cool kids only",
        convo_img: "http://example.com/abc.jpg",
        members: [...user_ids],
        messages: [...message_ids]
      }
    },
    direct_convos: {
      1: {
        id: 1 //id of user that the currentUser is talking to
        messages: [...message_ids]
      },
      3: {
        id: 3 //id of user that the currentUser is talking to
        messages: [...message_ids]
      }
    },
    group_messages: {
      101: {
        id: 101,
        author_id: 1,
        group_convo_id: 11,
        body: "I will hunt you down"
      },
      102: {
        id: 102,
        author_id: 2,
        group_convo_id: 23,
        body: "Anyone there?"
      }
    },
    private_messages: {
      201: {
        id: 201,
        sender_id: 3,
        recipient_id: 2,
        body: "Greetings friend"
      }
    }
  },
  ui: {
    current_convo: 2
  },
  errors: {
    session: []
  },
  session: {
    currentUserId: 2
  }
}
```