# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on /login page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the Log In.
      * So that I can easily log out to keep my information secure.


# Posts

### Create Posts
* As a logged in user, I want to be able to make a new post.
  * When I'm on the /posts and /users/:id pages:
    * I can write and submit a new post.
      * So that I can share my thoughts, threats and screams with my friends.

### Viewing Posts
* As a logged in user, I want to be able to view a selection of the most recent posts from people I follow.
  * When I'm on the /posts page:
    * I can view the ten most recent posts and associated likes.
      * So that I can read and interact with the thoughts, threats and screams of my friends.
* As a logged in user, I want to be able to view a specific post and its associated comments and likes.
  * When I'm on the /posts page:
    * I can view the full content of the post, as well as the associated comments after clicked on a post.
      * So that I can read and interact with the thoughts, threats, and screams of my friends, and add my own thoughts, threats and screams in the comments.

### Updating Posts
* As a logged in user, I want to be able to edit my posts by clicking a menu button that displays an edit option on the associated post anywhere that post appears.
  * When I'm on the /posts, or /users/:id/posts pages:
    * I can click "Edit" to make permanent changes to posts I've made.
      * So that I can fix any errors I make in my posts.

### Deleting Posts
* As a logged in user, I want to be able to delete my posts by clicking a menu button that displays a delete option on the associated post anywhere that post appears.
  * When I'm on the /posts, or /users/:id/posts pages:
    * I can click "Delete" to permanently delete a post I've made.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.


# Products

### Create Product
* As a logged in user, I want to be able to make a new product by clicking 'Add new product'.
  * When I'm on the /users/:id/products page:
    * I can write and submit a new product.
      * So that I can share my items I'd like to sell to any user on the platform.

### Viewing Products
* As a logged in user, I want to be able to view all my listed products.
  * When I'm on the /users/:id page, I can click 'My products' to see /users/:id/products page:
    * I can view all the products I've posted.
      * So that I can review all the listings.
* As a logged in user, I want to be able to view all products.
  * When I'm on the /products page:
    * I can view all the products posted by all users
      * So that I can browse all the items shared by others
* As a logged in user, I want to be able to view a specific product's details.
  * When I'm on the /users/:id/products or /products page:
    * I can view the full details of the product by clicking the product.
      * So that I can review the details of the product

### Updating Products
* As a logged in user, I want to be able to edit my products by clicking a menu button that displays an edit option on the associated product anywhere that product appears.
  * When I'm on the /products, or /users/:id/products pages:
    * I can click "Edit" to make permanent changes to products I've made.
      * So that I can fix any errors I make in my product details.

### Deleting Posts
* As a logged in user, I want to be able to delete my products by clicking a menu button that displays a delete option on the associated product anywhere that product appears.
  * When I'm on the /products, or /users/:id/products pages:
    * I can click "Delete" to permanently delete a product I've made.
      * So that when I realize I shouldn't have offered this item, I can easily remove it.


# Friends

### Viewing Friends
* As a logged-in user, I want to be able to view my list of friends.
  * When I'm on my /users/:id page:
    * I can see a list of my friends' usernames or profile pictures.
      * So that I can quickly access and navigate to their profiles.

### Adding Friends
* As a logged-in user, I want to be able to add friends to my friends list.
  * When I'm on the /users/:id page or viewing a user's profile:
    * I can click on an "Add Friend" button to add that user to my friends list.
      * So that I can connect and interact with other users/user's posts on the platform.

### Deleting Friends
* As a logged-in user, I want to be able to remove friends from my network.
  * When I'm on my friends /users/:id page:
    * I can click on a "Remove Friend" button next to a friend's name or profile.
      * So that I can remove friends that I don't want to be connected with.


# Comments

### Viewing Comments
* As a logged-in user, I want to be able to view comments on a specific post or page.
  * When I'm on a /users/:id page,
    * I can see a list of comments related to that post, including the comment author's name or profile picture and the content of the comment.
      * So that I can read and engage with the comments left by other users. 

### Adding Comments
* As a logged-in user, I want to be able to add comments to a post or page.
  * When I'm on /users/:id page,
    * I can enter my comment in a comment input field and click a "Post Comment" button to submit my comment.
      * So that I can share my thoughts, opinions, or feedback on the post. I can even scare the people I follow with my spells

### Deleting Comments
* As a logged-in user, I want to be able to delete my own comments.
  * When I'm viewing /users/:id/ page and I have previously left a comment:
    * I can click on a "Delete" button next to my comment to remove it.
      * So that I can remove my comment if I change my mind or decide not to put a spell on someone anymore.