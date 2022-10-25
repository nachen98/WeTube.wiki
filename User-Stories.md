# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying most recently posted videos.
      * So that I can easily log out to keep my information secure.

## Videos

### Viewing Videos

* As a logged in _or_ logged out user, I want to be able to view a selection of the videos.
  * When I'm on the `/` page:
    * I can view the most recently posted videos.
* As a logged in _or_ logged out user, I want to be able to view a specific video.
  * When I'm on the `/videos/:videoId` page:
    * I can view the content of the video.

### Create Videos

* As a logged in user, I want to be able to post new videos.
  * When I'm on the `/new-video` page:
    * I can create and upload a new video.
      * So that I can share my life and thoughts with my friends.

### Updating Videos

* As a logged in user, I want to be able to edit my video by clicking an Edit button associated with the video anywhere that video appears.
  * When I'm on the `/videos/:videoId` page:
    * I can click "Edit" to make permanent changes to videos I have posted.
      * So that I can fix any errors I make in my videos.

### Deleting Videos

* As a logged in user, I want to be able to delete my videos by clicking a Delete button associated with the video anywhere that video appears.
  * When I'm on the `/videos/:videoId` page:
    * I can click "Delete" to permanently delete a video I have posted.
      * So that when I realize I don't like my video to be publicly watched, I can easily remove it.

## Comments

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view the comments associated with particular videos.
  * When I'm on the `/videos/:videoId` page:
    * I can view all the comments posted.

### Posting Comments

* As a logged in user, I want to be able to post new comments.
  * When I'm on the `/videos/:videoId` page:
    * I can create and upload a new comment.

### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking an Edit button anywhere that comment appears.
  * When I'm on the `/videos/:videoId` page:
    * I can click "Edit" to make permanent changes to comment I have posted.

### Deleting Comments

* As a logged in user, I want to be able to delete my comment by clicking a Delete button anywhere that comment appears.
  * When I'm on the `/videos/:videoId` page:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
