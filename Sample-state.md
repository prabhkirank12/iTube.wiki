```javascript
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "Learn CSS",
        description: "This video will teach you CSS in 30mins",
        uploaderId: 1,
        numOfLikes: 3492,
        numOfDislikes: 1,
        commentIds: []
      },
      2: {
        id: 1,
        title: "Learn JS/jQuery",
        description: "This video will teach you JS/jQuery in 45mins",
        uploaderId: 2,
        numOfLikes: 34,
        numOfDislikes: 13,
        commentIds: [1,2,4]
      },
    },
    users: {
     1: {
        id: 1,
        username: "kikiKaur",
        email: "kiki@gmail.com',
        uploadedVideos: [1,3,5],
        likedVideosId: []
    },
     2: {
        id: 1,
        username: "amgaa",
        email: "amgaa@gmail.com',
        uploadedVideos: [],
        likedVideosId: [1,3,5]
    },
   },
   comments: {
     2: {
       id: 2,
       content: "I am such a big fan.",
       commenterId: 1,
       videoId: 1,
       likerIds: [],
       dislikerIds: [1,2],
     },
   12: {
       id: 6,
       content: "I love your video.",
       commenterId: 1,
       videoId: 1,
       likerIds: [],
       dislikerIds: [],
     },
   },
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUpForm: ["Email cannot be blank"],
    likeAComment: ["You have to be logged in"],
    dislikeAComment: ["You have to be logged in"],
  },
  ui: {
     loading: true/false
  },
  session: { currentUserId: 1 }
}