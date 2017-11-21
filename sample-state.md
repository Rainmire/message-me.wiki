# Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        displayName: 'Rexxar',
        profileImg: 'https://example.com/abc.jpg',
      },
      2: {
        id: 2,
        displayName: 'Mitch',
        email: 'mitch123@gmail.com',
        profileImg: 'https://example.com/abc.jpg',
        friends: [...user_ids],
        conversations: [...convo_ids]
      },
      3: {
        id: 3,
        displayName: 'Thrall',
        profileImg: 'https://example.com/abc.jpg',
      }
    },
    conversations: {
      11: {
        id: 11,
        title,
        convoImg: "", //defaults to profile pic of author of latest message
        members: [...user_ids], //can by single or multiple people
        messages: [...message_ids] //loaded for selected conversation
      },
      23: {
        id: 23,
        title,
        convoImg: "http://example.com/abc.jpg",
        members: [...user_ids]
      }
    },
    messages: {
      101: {
        id: 101,
        authorId: 1,
        conversationId: 11,
        body: "I will hunt you down"
        createdAt: "HH:MM:SS MM/DD/YYYY"
      },
      102: {
        id: 102,
        authorId: 3,
        conversationId: 23,
        body: "Greetings friend"
        createdAt: "HH:MM:SS MM/DD/YYYY"
      }
    }
  },
  ui: {
    currentConvoId: 11
  },
  errors: {
    session: []
  },
  session: {
    currentUserId: 2
  }
}
```