# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `signup modal`:
    * I would like to be able to enter my email, username, first name, last name, optional profile image, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm in the `login modal`:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button in both the `signup` and `login` modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm in the `login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.


## Communities

### Create Community

* As a logged in user, I want to be able to create a new Community. 
   * When I'm on the `/` page:
      * I can click on the create community button on the side bar, so that I can create a community that myself or other users can post to.

### Viewing Communities

* As a logged in or logged out user, I want to be able to view a selection of the most popular communities.
   * When I'm on the `/` page:
     * I can view communities posted in the order of most popular first.
      * So that I can read the recent communities that may interest me.

* As a logged in or logged out user, I want to be able to view a specific community.
   * When I'm on the `/communities/:community_name` page:
      * I can view the content of the community.

* As a logged in user I want to be able to see a list of all of the communities I have created.
   * When I am on the `/communities/current` page:
     * I can view all of the communities that I have created.

### Updating Communities

* As a logged in user, I want to be able to edit my communities by clicking an Edit button associated with the community anywhere that the community appears.
  * When I'm on the `/communities/:community_name`, or `/communities/current` pages:
    * I can click "Edit" to make permanent changes to communities I have created. 

### Deleting Communities

* As a logged in user, I want to be able to delete my communities by clicking a Delete button associated with the community anywhere that community appears.
  * When I'm on the `/communities/:community_name` or `/communities/current` pages:
    * I can click "Delete" to permanently delete a community I have created.

## Posts

### Create Posts

* As a logged in user, I want to be able to create new posts.
  * When I'm on the `/communities/:community_name` or `/` page:
    * I can click on the create a post button and make a post

### Viewing Posts

* As a logged in or logged out user, I want to be able to view a list of the posts
  * When I'm on the `/communities/:community_name` page:
    * I can view the most recent posts in that community.

 * When I’m on `/posts/current`:
    * I should see a list of posts that I have made

  * When I'm on `/posts/:postId` I should get a postDetails page.


### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking on an `Edit Post` button.

  * When I'm on the `communities/:community_name` and `/posts/:postId` pages:
    * I should click on an edit button to edit a post I’ve made
 
  * When I’m on `/posts/current`:
    * I should see a list of posts that I have made with a button to edit post.

  * When I click on `Edit Post` I should be taken to `/posts/:postId/edit` with a form prepopulated with my old information to be updated.

* As a not logged in user, I should not have access to editing a post.

### Deleting Posts

* As a logged in user, I want to be able to delete my post by clicking a delete option that pops up with a modal to confirm deletion.

   * When I'm on the `communities/:community_name` and  `posts/:postId` pages:
     * I should click on a delete button and get a modal confirming if I really want to delete my post. 
       * Clicking confirm should delete the post, clicking cancel or out of the modal should close the modal with no changes.
  
  * When I’m on `/posts/current`:
    * I should see a list of posts that I have made with a button to delete my post that will bring up a modal confirming if I want to delete. 
      * Clicking confirm should delete the post, clicking cancel or out of the modal should close the modal with no changes.

* As a not logged in user, I should not have access to deleting posts.


## Extra

### More user stories will be added as more extra features are done for the application!