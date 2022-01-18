# Log-in/Log-out and Sign-Up
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
       * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As an unregistered/unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
        password).
         * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered/unauthorized user, I would like an easy-to-find and clear button on the `/users/login` page to allow me to 
  visit the site as a guest without manually signing up or logging in.
   * When I'm on the `/login` page:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy-to-find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to log-in form.


# Posts
## Create Posts
* As a logged in user I wanna be able to create posts
  * When I am on the `/posts/new` page:
     * I can create a post with an image, description, quantity and price
         * So I can share the inventory I have to sell to others

## Edit Posts
* As a logged in user I wanna be able to edit the image, description, price, and/or quantity
  * When I am on the `/post/:postId/edit` page:
    * I can update the content of the post
       * Just in case I made an error or new stock comes out or price fluctuates

## View Posts
* As a logged in or logged out user, I want to be able to view a selection of recent posts
  * When I am on the home page:
    * I can view a list of posts
      * So that I can view and interact with other people's recent posts
* As a logged in or logged out user I want to be able to view a specific post and its associated reviews
  * When I am on the `/posts/:postId` page:
    * I can view the description, image, price, and quantity of the post as well as the reviews
      * So I can decide whether or not I am going to purchase the item in the post

## Delete Posts
* As a logged in user, I want to be able to delete a specific post I created
  * When I am on the home or `/posts/:postId` page:
    * I can delete the game if I am the creator
      * Just in case I change my mind about selling or inventory is out