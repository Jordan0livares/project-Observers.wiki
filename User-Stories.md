# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into. 

## Log In 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User 
* As a unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 
* As a logged in user, I want to log out via an easy find an log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent published stories.
      * So that I can easily log out to keep my information secure. 

# Stories 

## Create Stories 
* As a logged in user, I want to be able to publish new stories.
  * When I'm on the `/new-stories` page:
    * I can write and submit a new story.
      * So that I can share my stories with the public. 

## Viewing Stories 
* As a logged in or logged out user, I want to be able to view a selection to choose from the most recent stories published, so I can be able to view a specific story and it's associated comments and likes. 
  * When I'm on the `/stories` page: 
    * I can view the five most recently publish stories titles. 
      * So that I can click which story I want to read and interact with. 
  * Once I am on the `/stories/:id` page:
    * I can view the content of the story, as well as the associated comments and likes.
      * So that I can read and interact with the stories of the observers, and add my own thoughts in the comments. 

## Updating Stories 
* As a logged in user, I want to be able to edit my stories by clicking on **Edit** button associated with the story anywhere that story appears. 
  * When I'm on the `/stories`, or `/stories/:id` pages: 
    * I can click "Edit" to make permanent changes to stories I have published. 
      * So that I can fix any errors I make in my stories. 

## Deleting Stories
* As a logged in user, I want to be able to delete my stories by clicking a **Delete** button associated within the story page. 
  * When I'm on the `/stories/:id` page: 
    * I can click "Delete" to permanently delete a story I have published.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it. 