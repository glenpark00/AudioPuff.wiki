```javascript
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Stuck Inside a Cloud",
        description: "made this in the studio",
        userId: 2,
        likedUserIds: [1, 2]
      },
      2: {
        id: 2,
        title: "Cloud Nine",
        description: "",
        imageUrl: "cloud_sounds.png",
        userId: 1
      },
      3: {
        id: 3,
        title: "Heaven Is a Place On Earth (RAINY REMIX)",
        description: "credit to: Belinda Carlisle",
        userId: 1
      }
    },
    users: {
      1: {
        id: 1,
        displayName: "Cumulonimbus",
        profileUrl: "cumulus56",
        email: "cumulo_nimbus@icloud.com",
        profileImageUrl: "rainy_cloud.png",
        headerImageUrl: "default_header.png",
        firstName: "Cumulo",
        lastName: "Nimbus",
        city: "Cloud Town",
        country: "Sky"
        bio: ""
      },
      2: {
        id: 2,
        displayName: "Stratus Cloudus",
        email: "stratospherus@icloud.com",
        profileImageUrl: "good_looking_cloud.png"
      }
    },
    likes: {
      1: {
        userId: 1,
        songId: 1,
      },
      2: {
        userId: 2,
        songId: 1,
      },
      3: {
        userId: 2,
        songId: 3,
      },
    },
    follows: {
      1: {
        follower_id: 1,
        followee_id: 2
      }
    },
    comments: {
      1: {
        content: "THAT BEAT DROP THOOO",
        userId: 1,
        songId: 1
      },
      2: {
        content: "great remix!",
        userId: 2,
        songId: 3
      }
    }
  },
  ui: {
    loading: false,
    darkMode: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```