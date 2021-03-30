## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
* Will the user enter a username or an email address to login?
  * User will login via email or username and password
* Where should the user be redirected after login?
  * User will be redirected to a ‘/HomePage’ page
* What happens if the user doesn't exist yet?
  * Users will be redirected to the login/sign-up page to create an account and interact with the site.
* What happens if the user enters the wrong password?
  * Display the message Invalid Login.
* Should logging in use session-based or use token-based authentication?
  * We will use token-based authentication. -------------verify----------------

### Acceptance Criteria
* When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a message indicating an invalid Login.
* When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a message indicating an invalid email.
* When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be directed to the home '/HomePage' page.

## Logout

As an authorized user, I want to be able to log out of the website by clicking a button in order to end my current session.

### Questions
* How will the user know they are logged out after clicking the logout button?
  * The user will be redirected to the '/login' page

### Acceptance Criteria

* Given that I'm a logged-out user and
  * When I'm on the `/Login` route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.

## Signup

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access the website as a normal user or as a chef.

### Questions
* What features are accessible to a user who is not logged in?
  * The user will only have access to the splash page. 
* Will the user enter a username, email, and password to signup?
  * Yes, the user will enter all of these fields. 
* Where should the user be redirected after signup?
  * The user will be redirected to `/` the homepage
* What happens if the user with the email already exists or username?
  * Due to the unique constraint, the user will be given a message explaining the email is already in use or the username

### Acceptance Criteria
* Given that I'm a user who has not yet signed up and
  * When I'm on the `/` route
  * Then there will be a signup modal with an email, username, and password field and a "Sign Up" button to submit the form.
* When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a message “User with that email already exists”.
* When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to the dashboard at the `/` route.
* Given that I am a user that just signed up
  * When I refresh the dashboard at the `/` route
  * Then I will still be logged in

## Demo User

This website will have a Demo User under Login Form where demo have all access as a User

## Search Bar

As a logged-in user, I want to be able to use a search bar to search for movies by name or categories 

### Questions
* Where will the search bar be displayed?
  *The search bar will be displayed in the center of the Navigation Bar at the top of the page
* How will the search results be displayed?
  * Search will autocomplete as they are typing their search query.
  * Once a user hits enter, the top results of their search will show up on the same page.

### Acceptance Criteria
* Given that I am a logged-in user
  * When I want to search for a movie
    * Then I will be presented with movies that are available on the website
  * When I want to search for a categories 
    * Then I will be presented with all of the categories 
  * When I want to make a new search
    * Then the new search results will be populated on the same page 




