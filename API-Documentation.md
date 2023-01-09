## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Videos

### Get all Videos

Returns all the videos.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/videos
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Videos": [
        {
          "id": 1,
          "uploader_id": 1,
          "title": "Flying over France",
          "body": "video_url"
          "thumbnail_pic": "image url"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          
          "Owner" :{
             "id" : 1,
             "username": "JohnSmith",
             "profile_pic": "img url"
               },
         }
      ]
    }
    ```

### Get all videos owned by the Current User

Returns all the videos owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/videos/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
      "Videos": [
        {
          "id": 1,
          "userId": 1,
          "title": "Flying over France",
          "description": "Enjoy the beautiful architectures, nature and people in France",
          "body": "video_url"
          "thumbnail_pic": "image url"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a Video from an id

Returns the details of a video specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/videos/:videoId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
          "id": 1,
          "uploader_id": 1,
          "title": "Flying over France",
          "description": "Enjoy the beautiful architectures, nature and people in France",
          "body": "video_url"
          "thumbnail_pic": "image url"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
    
         "Owner": {
           "id": 1,
           "username": "JohnSmith",
           "profile_pic": "img url"
              }
       }
    ```

* Error response: Couldn't find a Video with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```

### Post a Video

Creates and returns a new video.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/videos
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "uploader_id": 1,
      "title": "Flying over France",
      "description": "Enjoy the beautiful architectures, nature and people in France",
      "body": "video_url"
      "thumbnail_pic": "image url"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "uploader_id": 1,
      "title": "Flying over France",
      "description": "Enjoy the beautiful architectures, nature and people in France",
      "body": "video_url"
      "thumbnail_pic": "image url"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```

### Edit a Video

Updates and returns an existing video.

* Require Authentication: true
* Require proper authorization: Video must belong to the current user
* Request
  * Method: PUT
  * URL: /api/videos/:videoId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "uploader_id": 1,
      "title": "Flying over France",
      "description": "Enjoy the beautiful architectures, nature and people in France",
      "body": "video_url"
      "thumbnail_pic": "image url"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "uploader_id": 1,
      "title": "Flying over France",
      "description": "Enjoy the beautiful architectures, nature and people in France",
      "body": "video_url"
      "thumbnail_pic": "image url"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```


### Delete a Video

Deletes an existing video.

* Require Authentication: true
* Require proper authorization: Video must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/video/:videoId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Video with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```

## COMMENTS

### Get all Comments by a video's id

Returns all the comments that belong to a video specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/videos/:videoId/comments
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "userId": 1,
          "videoId": 1,
          "content": "This was an awesome video!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "username": "JohnSmith",
            "profile_pic": "image url"
          },
        }
      ]
    }
    ```

* Error response: Couldn't find a Video with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Comment for a Video based on the Video's id

Create and return a new comment for a video specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/videos/:videoId/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "body": "This was an awesome video!",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "videoId": 1,
      "body": "This was an awesome video!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a video with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```


### Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: PUT
  * URL: /api/comments/:commentId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "body": "This was an awesome video!",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "videoId": 1,
      "body": "This was an awesome video!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```


* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/comments/:commentId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```



## VIDEOLIKES

### Get all Likes by a video's id

Returns all the likes that belong to a video specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/videos/:videoId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "VideoLikes": [
        {
          "id": 1,
          "is_like": True
          "userId": 1,
          "videoId": 1,
  
          "User": {
            "id": 1,
            "username": "JohnSmith",
            "profile_pic": "image url"
          },
        }
      ]
    }
    ```

### Create a Like for a Video based on the Video's id

Create and return a new comment for a video specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/videos/:videoId/likes
  * Headers:
    * Content-Type: application/json
 
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "videoId": 1,
    }
    ```

* Error response: Couldn't find a video with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```

### Remove a Like

Remove an existing like.

* Require Authentication: true
* Require proper authorization: Like must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/videos/:videoId/likes/:likeId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```


## COMMENTLIKES

### Get all Likes by a Comment's id

Returns all the likes that belong to a comment specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/comments/:commentId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "CommentLikes": [
        {
          "id": 1,
          "is_like": Boolean
          "userId": 1,
          "commentId": 1,
  
          "User": {
            "id": 1,
            "username": "JohnSmith",
            "profile_pic": "image url"
          },
        }
      ]
    }
    ```

### Create a Like for a Comment based on the Comment's id

Create and return a new like for a comment specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/comments/:commentId/likes
  * Headers:
    * Content-Type: application/json
 
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "commentId": 1,
    }
    ```

* Error response: Couldn't find a comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

### Remove a Like

Remove an existing like.

* Require Authentication: true
* Require proper authorization: Like must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/comment/:commentId/likes/:likeId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```