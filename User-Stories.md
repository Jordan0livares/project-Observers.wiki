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
* As a logged in or logged out user, I want to be able to view a selection to choose from the most recent stories published, so I can be able to view a specific story and its associated comments and likes. 
  * When I'm on the `/stories` page: 
    * I can view the five most recently publish stories titles. 
      * So that I can click which story I want to read and interact with. 
  * Once I am on the `/stories/:id` page:
    * I can view the content of the story, as well as the associated comments and likes.
      * So that I can read and interact with the stories of the observers and add my own thoughts in the comments. 

## Updating Stories 
* As a logged in user, I want to be able to edit my stories by clicking on **Edit** button associated with the story anywhere that story appears. 
  * When I'm on the `/stories`, or `/stories/:id` pages: 
    * I can click "Edit" to make permanent changes to stories I have published. 
      * So that I can fix any errors I made in my stories. 

## Deleting Stories
* As a logged in user, I want to be able to delete my stories by clicking a **Delete** button associated within the story page. 
  * When I'm on the `/stories/:id` page: 
    * I can click "Delete" to permanently delete a story I have published.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it. 

# Commenting on Stories 

## Creating Comments 
* As a logged in user, I want to be able to comment on observer's stories by clicking on Comment button associated with the story. 
  * When I'm on the `/stories/:id` page:
    * I can click on "Comment" to create a new comment on the story I am reading.
      * So that I can express my ideas or thoughts about the story. 

## Viewing Comments 
* As a logged in or logged out user, I want to be able to view the comments once I am done reading the story. 
  * When I'm on the `/stories/:id` page:
    * I can scroll to the end of the story, where the comment section will be displayed.
      * So that I can read comments that others have posted.

## Updating Comments 
* As a logged in user, I want to be able to edit my comments by clicking a **Edit** button associated with the comment. 
  * When I'm on the `/stories/:id` page:
    * I can click on the "Edit" icon to update or edit the comment.
      * So that I can rectify any errors or add new content to the comment. 

## Deleting Comments 
* As a logged in user, I want to be able to delete any comments I have posted by clicking the **Delete** button associated with each comment. 
  * When I'm on the `/stories/:id` page:
    * I can click on the "Delete" icon to delete the comment. 
      * So that I can remove any comments at will. 

# Following and Feed
* As a logged in user, I want to be able to follow an Observer to receive their stories on my feed. 
  * When I'm on `/stories/:id` page:
    * Near the beginning of the story and at the end, there'll be a **Follow** button I can click. 
      * So that I can stay updated with the Observers most recent publish stories on feed. 

# Likes 
* As a logged in user, I want to be able to Like a story that I have read to show my support. 
  * When I'm on `/stories/:id` page: 
    * Near the beginning or at the end of the story, close to the Follow button a **Thumb-Up** button will be available to click on. 
      * So that I can show my support that I have liked the Observer story. 