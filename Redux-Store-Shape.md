```
store = 
  session: {},
  videos: {
    allVideos: {
      [videoId]: {
        videoData,
      },
    },
    singleVideo: {
      videoData,
      Owner: {
        ownerData,
      },
    },
  },
  comments: {
    video: {
      [commentId]: {
        commentData,
        User: {
          userData,
        },
      },
    },
    user: {
      [commentId]: {
        commentData,
        User: {
          userData,
        },
        Video: {
          videoData,
        },
      },
    },
  },
};