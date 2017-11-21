```javascript
{
  session: {
    currentUser: {
      id: 1,
      email: "wookiewok@gmail.com",
      displayName: "chewie"
      img_url: 'default_avatar.svg'
    }
  }
  entities: {
    users: {
      1: {
        id: 1, 
        email: "wookiewok@gmail.com",
        displayName: "chewie",
        img_url: "default_avatar.svg"
      }
      2: {
        id: 2, 
        email: "rick@gmail.com",
        displayName: "rick",
        img_url: "default_avatar.svg"
      }
      3: {
        id: 3, 
        email: "morty@gmail.com",
        displayName: "morty",
        img_url: "default_avatar.svg"
      }
      4: {
        id: 4, 
        email: "anakin@gmail.com",
        displayName: "darthvader",
        img_url: "default_avatar.svg"
      }
    }
    channels: {
      1: {
        id: 1,
        name: "general",
        member_ids: [1, 2, 3, 4],
        message_ids: [1, 2]
      }
      2: {
        id: 2,
        name: "app academy",
        member_ids: [1, 2, 3, 4],
        message_ids: []
      }
      3: {
        id: 3,
        name: "the jedi council",
        member_ids: [1, 2, 3],
        message_ids: [3, 4]
      }
    }
    directmessages: {
      1: {
        id: 1,
        name: "rick and morty",
        member_ids: [2, 3],
        message_ids: [5, 6]
      }
    }
    messages: {
      1: {
        id: 1,
        user_id: 1,
        interfaceType: 'channel',
        interfaceId: 1,
        body: "first in the general channel!"
      }
      2: {
        id: 2,
        user_id: 3,
        interfaceType: 'channel',
        interfaceId: 1,
        body: "second in the general channel!"
      }
      3: {
        id: 3,
        user_id: 4,
        interfaceType: 'channel',
        interfaceId: 1,
        body: "first in the jedi council channel!"
      }
      4: {
        id: 4,
        user_id: 1
        interfaceType: 'channel',
        interfaceId: 1,
        body: "second in the jedi council channel!"
      }
      5: {
        id: 5,
        user_id: 2,
        interfaceType: 'room',
        interfaceId: 2,
        body: "i'm pickle rick!"
      }
      6: {
        id: 6,
        user_id: 3
        interfaceType: 'room',
        interfaceId: 2,
        body: "why'd you turn yourself into a pickel, rick?"
      }
    }
    ui: {
      loading: true/false
    },
    errors: {
      signup: ["Email can't be blank"],
      login: ["Email can't be blank"],
      login: ["Invalid username/password combination"],
    },
  }
}
```