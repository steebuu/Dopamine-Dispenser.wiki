# Sample State

    {
      entities: {
        images: {
          1: {
            id: 1,
            image_url: "dummy_url_1",
            caption: "dummy_caption_text_1",
            user_id: 5,
          },
          2: {
            id: 2,
            image_url: "dummy_url_2",
            caption: "dummy_caption_text_2",
            user_id: 10,
          },
          3: {
            id: 3,
            image_url: "dummy_url_3",
            caption: "dummy_caption_text_3",
            user_id: 15,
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
            liker_id: 11,
            image_id: 1,
          },
          13: {
            liker_id: 25,
            image_id: 1,
          },
          15: {
            liker_id: 25,
            image_id: 3,
          },
        },
        Comments: {
          1: {
            commenter_id: 11,
            image_id: 2,
            body: "yo follow 4 follow?",
          },
          13: {
            commenter_id: 25,
            image_id: 3,
            body: "please join my mlm",
          },
          15: {
            commenter_id: 25,
            image_id: 5,
            body: "<3 <3 <3",
          },
        },
        Followers: {
          1: {
            followed_id: 11,
            follower_ids: [5, 6, 7, 8, 9],
          },
          13: {
            followed_id: 25,
            follower_ids: [5, 6, 7, 8, 9],
          },
          15: {
            followed_id: 25,
            follower_ids: [5, 6, 7, 8, 9],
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