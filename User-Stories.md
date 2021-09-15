# USER FUNCTIONALITY
---
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
#### When I'm on the /signup page:
* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's functionality.
#### When I enter invalid data on the sign-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
#### When I'm on the login page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the login form so that I can seamlessly access the site's functionality.
#### When I enter invalid data on the login form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
#### While on any page of the site:
* I can log out of my account and be redirected to a page displaying recent pet questions.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
#### When I'm on either the /signup or /login pages:
* I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

# QUESTION FUNCTIONALITY
---
## Create Question
* As a logged in user, I want to be able to post new pet questions
#### When I'm on the /question-form page:
* I can write and submit a new question so others may answer it.

## Update Question
* As a logged in user, I want to be able edit an open question.
#### When I'm on the /question/:id page:
* I can click an edit button, to re-enter question information on /question/:id/edit.

## Viewing Question
* As any user, I will be able to view open questions.

## Answering Questions
* As a logged in user, I want to be able to post answers to questions.
#### When I'm on the /question/:id page:
* I can click an answer button, to supply answer to question via a modal form.

## Updating Answers
* As a logged in user, I want to be able to update my answers to questions.
#### When I'm on the /answers/:id page:
* I can click an edit button, to edit answer content.

## Deleting Stuff
* Logged in users should be able to delete stuff... Do I really need to explain this?

# MESSAGING FUNCTIONALITY
---
## Accessing Inbox
* As a logged in user I should be able to access inbox by navigating to profile page.
#### When I'm in profile page; /user/:id
* I can click inbox to read DMs.

## Sending Direct Messages
* As a logged in user I should be able to send direct messages to other users.