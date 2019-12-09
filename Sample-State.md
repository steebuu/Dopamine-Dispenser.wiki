# Sample State

    {
      entities: {
        images: {
          1: {
            id: 1,
            caption: "dummy_caption_text_1",
            userId: 5,
          },
          2: {
            id: 2,
            caption: "dummy_caption_text_2",
            userId: 10,
          },
          3: {
            id: 3,
            caption: "dummy_caption_text_3",
            userId: 15,
          }
        },
        users: {
          5: {
            id: 5,
            id: "dummy_bio_1",
            username: "oversharer119234",
            uploadedImagesId: [1, 3],
          },
          10: {
            id: 25,
            id: "dummy_bio_2",
            username: "food_blogger314159",
            uploadedImagesId: [ 2 ],
          }
        },
        Likes: {
          1: {
            likerId: 11,
            imageId: 1,
          },
          13: {
            likerId: 25,
            imageId: 1,
          },
          15: {
            likerId: 25,
            imageId: 3,
          },
        },
        Comments: {
          1: {
            commenterId: 11,
            imageId: 2,
            body: "yo follow 4 follow?",
          },
          13: {
            commenterId: 25,
            imageId: 3,
            body: "please join my mlm",
          },
          15: {
            commenterId: 25,
            imageId: 5,
            body: "<3 <3 <3",
          },
        },
        Followers: {
          1: {
            followedId: 11,
            followerIds: [5, 6, 7, 8, 9],
          },
          13: {
            followedId: 25,
            followerIds: [5, 6, 7, 8, 9],
          },
          15: {
            followedId: 25,
            followerIds: [5, 6, 7, 8, 9],
          },
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: [
          "wrong username/password"
        ],
        image: [
          "image cannot be blank"
        ],
      },
      session: { currentUserId: 25 }
    }