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
    conversations: {
      11: {
        id: 11,
        title,
        convo_img: "", //dafaults to profile pic of author of latest message
        members: [...user_ids], //can by single or multiple people
        messages: [...message_ids] //loaded for selected conversation
      },
      23: {
        id: 23,
        title,
        convo_img: "http://example.com/abc.jpg",
        members: [...user_ids]
      }
    },
    messages: {
      101: {
        id: 101,
        author_id: 1,
        conversation_id: 11,
        body: "I will hunt you down"
        created_at: "HH:MM:SS MM/DD/YYYY"
      },
      102: {
        id: 102,
        author_id: 3,
        conversation_id: 23,
        body: "Greetings friend"
        created_at: "HH:MM:SS MM/DD/YYYY"
      }
    }
  },
  ui: {
    current_convo_id: 11
  },
  errors: {
    session: []
  },
  session: {
    current_user_id: 2
  }
}
```