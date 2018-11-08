# Sample State
 ```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: michael_scar,
        user_server_ids: [55, 300, 600],
        avatar: image_url_here,
      },
      2: {
        id: 2,
        username: mr_poop,
        user_server_ids: [15, 30, 45],
        avatar: image_url_here,
      },
      3: {
        id: 3,
        username: fire_guy,
        user_server_ids: [1, 3, 7],
        avatar: image_url_here,
      },
    },
    servers: {
      1: {
        id: 1,
        name: nashua_branch,
        server_avatar: image_url_here,
        member_ids: [1, 2, 3],
        channel_ids: [1, 2, 3, 4, 5]
      },
      2: {
        id: 2,
        name: scranton_branch,
        server_avatar: image_url_here,
        member_ids: [1, 2, 3],
        channel_ids: [1, 2, 3, 4, 5]
      },
      3: {
        id: 3,
        name: corporate_ny,
        server_avatar: image_url_here,
        member_ids: [1, 2, 3],
        channel_ids: [1, 2, 3, 4, 5]
      },
    },
    channels: {
      
    }
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Invalid username/password"],
  },
  session: {
    currentuser_id: 1,
  }
}
```