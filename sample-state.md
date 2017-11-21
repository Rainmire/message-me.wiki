# Sample State

```
{
  entities: {
    //load all users
    users: {
      1: {
        id: 1,
        displayName: 'Rexxar',
        profileImg: 'https://example.com/abc.jpg',
      },
      2: {
        id: 2,
        displayName: 'Mitch',
        profileImg: 'https://example.com/abc.jpg',
      },
      3: {
        id: 3,
        displayName: 'Thrall',
        profileImg: 'https://example.com/abc.jpg',
      }
    },
    //all conversations of current user
    conversations: {
      11: {
        id: 11,
        title,
        convoImg: "", //defaults to profile pic of author of latest message
        members: [...user_ids], //can by single or multiple people
      },
      23: {
        id: 23,
        title,
        convoImg: "http://example.com/abc.jpg",
        members: [...user_ids]
      }
    },
    //all messages for current conversation
    messages: {
      101: {
        id: 101,
        authorId: 1,
        body: "I will hunt you down"
        createdAt: "HH:MM:SS MM/DD/YYYY"
      },
      102: {
        id: 102,
        authorId: 3,
        body: "Greetings friend"
        createdAt: "HH:MM:SS MM/DD/YYYY"
      }
    }
  },
  errors: {
    session: []
  },
  session: {
    currentUserId: 2
  }
}
```