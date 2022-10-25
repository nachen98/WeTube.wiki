store = {
  session: {},
  videos: {
    allVideos: {
      [videoId]: {
        videoData,
      },
    },
    singleVideo: {
      VideoData,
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