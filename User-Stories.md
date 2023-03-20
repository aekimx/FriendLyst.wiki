# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form I would like the website to inform me of the validations I failed to pass.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to /login so that I can easily log out to keep my information secure.

### (Bonus) User Profile (RU) 
* As a logged in user, I want to be able to view my profile and all my associated posts, photos, and friends. 
* As a logged in user, I want to be able to view my friend's profile and all their associated posts, photos, and friends.


## Posts (CRUD)

### Create Post
* As a logged in user, I want to be able to create a new post.
  * When I'm on the `/` page:
    * I can write and submit a new post that is either just text, or text and image using AWS. 
    * Only my friends can see my posts 


### Viewing Posts
* As a logged in user, I want to be able to view a selection of the most recent posts, from newest on the top to oldest at the bottom 
  * When I'm on the `/` page I can view the 20 most recent posts.
* As a logged in user, I want to be able to view a specific post and its associated comments and likes in modal form when I'm on the `/posts/:id` page.


### Updating Posts
* As a logged in user, I want to be able to edit my post by clicking an Edit button associated with the post anywhere that the post appears.


### Deleting Posts
* As a logged in user, I want to be able to delete my post by clicking a Delete button 
  * Clicking the button should open a modal asking for confirmation whether I would like to delete it 


## Comments (CRUD)

### Create Comment
* As a logged in user, I want to be able to create a new comment on any posts, including my own.
  * No validations needed for comments. 


### View Comments
* As a logged in user, I want to be able to view total comments on each post as I'm scrolling down in my feed. Clicking on the photo or the comments will open up the post in a modal where I can see all of the comments. 


### Updating Comments
* As a logged in user, I want to be able to edit my comment by clicking an Edit button associated. It should open up the comment form and be pre-populated with what the comment was previously. 


### Deleting Comments
* As a logged in user, I want to be able to delete my comment by clicking a Delete button 
  * Clicking the button should open a modal asking for confirmation whether I would like to delete it 


## Friends (CRD)

### Create (Add) Friend
* As a logged in user, I want to be able to send a friend request to someone I am not friends with by typing in their email address.  
  * If I click on someone's profile that I am not friends with, I will see limited view of their profile, but see an add friend. 
* The request will sit in the pending friend requests until the other person accepts. 
* Once the other person accepts, both users are added to the other's friend list. 

* (Bonus) Using websockets, send notification of the friend request. 


### Read (view) Friends
* As a logged in user, I want to be able to view all of my friends in a section on my user profile as well as on its own page. (FriendLyst.com/friends)
* As a logged in user, I want to be able to view the friends list of my friend on her user profile. (FriendLyst.com/:userId/friends)
  * When viewing a friend's friends list - I want to see the number of mutual friends we share. (Bonus) 


### Delete Friend
* As a logged in user, I want to be able to remove a friend by clicking on their unfriend button on their profile. 
  * This will open up a modal that asks to confirm if I want to remove them as a friend or not. 
  * Removing a friend will remove each respective user from both friend lists. 


## Groups (CRUD) 

### Create Group 
* As a logged in user, I want to be able to create a group and add members.
* I want to be able to add group members to my group if I am the owner of the group. 
  * Non member users can request to join a group, as the owner of a group I can choose to accept or deny. 

### Read Group
* As a logged in user I want to be able to able to see all group details and posts if I am a member. 

### Update Group 
* As a logged in user and as the owner of the group I want to be able to edit the details of the group and delete 

### Delete Group 
* As a logged in user and as the owner of the group 


## BONUS Search (R)
* As a logged in user I can search for a user (all friends and nonfriends) to click on their profile. 


## BONUS Messages (CRD)

### Create Message
* As a logged in user, I want to be able to send a message to my friend by typing in their email address using web sockets.

### Read Message
* As a logged in user, I want to be able to see the past history of my messages with someone and see all incoming messages. 
* As a logged in user, I want to be able to create group messages (Bonus)

### Delete Message
* As a logged in user, I want to be able to remove a message by clicking on delete message. 


## BONUS Events (CRD) 

### Create Event
* As a logged in user, I want to be able create an event (using google maps API to show the event). 

### Read Event
* As a logged in user, I want to be able to see the event details, event members (who is going and not going). 

### Delete Event
* As a logged in user, I want to be able to remove a message by clicking on delete message. 

