# User Stories

# 1. Login 
* As a User, I want to login to my account so I can use the website.
### Acceptance Criteria
* Login form included on Splash page `/`
* User will need to fill out form fields: valid email and password
* After filling out form and clicking a Submit button, User account is logged into
* User is redirected to `/home` page
* User's name is displayed at top of page to indicated User is logged in

# 2. Sign Up 
* As a User, I want to create an account so I can use the website.
### Acceptance Criteria
* Sign Up form can be accessed via Splash page `/` and appear as a modal. 
* User will need to fill out form fields: first name, last name, valid email, create new password, and confirm password
* After filling out form and clicking a Submit button, User account is created
* User is redirected to `/home` page
* User's name is displayed at top of page to indicated User is logged in


# 3. Logout 
* As a User, I want to log out of my account when I am done using the website.
### Acceptance Criteria
* A link/button on header can be clicked to Logout of User's account
* User is redirected to Splash page `/`

# 4. Demo User
* As a User, I want to bypass the sign up process and be able to use the website's full functionality.
### Acceptance Criteria
* A link/button on header can be clicked to Login as a Demo User
* User is redirected to `/home` page
* The name "Demo User" is displayed at top of page to indicated Demo User is logged in

# 5. Error Handling 
* As a developer, I will validate the forms for signing up and logging in a user. 
### Acceptance Criteria
* log in - if a user types the wrong email or password, or the user doesn't exist in the database, the user won't be able to log in. 
* sign up - a user cannot sign up if the inputted email already exists. A error message will pop up if a user enters an incorrect field. 

------------------------------

# 6. Message 

## View (GET) 
* As a Logged-in User, I can see all conversations I have with my matches on a page. If I click on a conversation, I can view messages from one of my matches so I can read my match's messages and reply to my match. 
### Acceptance Criteria  
* On `/conversations`, I should be able to scroll through and view all conversations I currently have with my matches.     
* On `/conversations/chat/:id`, I should be able to scroll through one conversation and see messages between me and one of my matches. 

## Create (POST)
* As a logged-in User, I want to be able to send messages to users that I match with. 
### Acceptance Criteria
* There is a chat box in which a user can send a message and also read replies from the user's match. 
* When a user sends a message, their text will be rendered in the chatbox. 
* The most recent message is displayed at the bottom. 
  
## Update (PUT)
* As a Logged-in User, I want to be able to edit my messages so that I can fix any errors I made
### Acceptance Criteria
* As a user I will be able to click an edit button that is only authorized (visible) to me, allowing me to change the contents of my message. 
* As a user, I cannot edit other users' text messages. 

## Delete (DELETE)
* As a Logged-in User, I want to be able to delete my messages so that when I can take back my embarrassing jokes.
### Acceptance Criteria
* As a user I will be able to click a delete button that is only authorized (visible) to me, allowing me to delete my post. 
* As a user, I cannot delete other users' text messages. 




# 7. Questions 

## View (GET) 
* As a Logged-in User, I want to view Questions available for me to answer.
### Acceptance Criteria
* On `/questions`, I should be able to scroll through the question form and see what I have answered. 
* If I'm a brand new user, this page will have been rendered already with default answers that I can edit. 
* There is an edit button I can click on to edit the answers in the question form.  
  
## Update (PUT)
* As a Logged-in User, I want to be able to edit my answers to questions, so they will correctly reflect who I am to my potential matches. 
### Acceptance Criteria
* As a user I will be able to click an edit button that is only authorized (visible) to me, allowing me to change the contents of my answers. 
* The answers in this question form are only visible to the logged-in user. Another user cannot edit the question form for another user. 
* When I click submit, my answers to the question form will be updated, and I will receive new matches based on the answers. 



# 8. Profile 

## View (GET) 
* As a Logged-in User, I want to be able to view my profile and other profiles on okSign.
### Acceptance Criteria
* On `/profiles/id`, I should be able to view my profile at whatever id (number) it is at. 
* If I'm a brand new user, this page will have a profile form that I can fill out to generate my profile. 
* There is an edit button I can click on to edit the details in my profile

## Create (POST)
* As a logged-in User, I want to be able to create a profile. 
### Acceptance Criteria
* There is a profile form that is first rendered for brand new users on their profile page. 
  
## Update (PUT)
* As a Logged-in User, I want to be able to edit my profile 
### Acceptance Criteria
* As a user I will be able to click an edit button that is only authorized (visible) to me, allowing me to change the contents of my profile. 
* When I click submit, my profile will be updated. 

## Delete (DELETE)
* As a Logged-in User, I want to be able to delete my profile. 
### Acceptance Criteria
* As a user I will be able to click a delete button that is only authorized (visible) to me, allowing me to delete my profile. 
* I will not be able to delete another user's profile.
 