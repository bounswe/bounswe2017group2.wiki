To see in detail, open the image in a new tab.
![Use Case Diagram](https://www.lucidchart.com/publicSegments/view/d45b230a-c25e-4863-b2b7-e725b5e58833/image.jpeg)

#Use Case Scenarios

##Use Case 1: Create Concerts

Actor: Registered user

Goal: Create a page for a concert.

Preconditions:

- User must be logged in.

Steps:

- User will press the "Create A Concert" button on his profile page.
- User will enter the following details about the concert:
   - Venue
   - Concert Info
   - Concert Name
   - Ticket Price
   - Concert Date
   - Artist(s)
- User will create tags for the concert.
- User will press the "Publish" button when he is done.

Postconditions:

- Other users will be able to view, comment, rate and report information on the new concert page. 

##Use Case 2: View Concert Page

Actors: Registered user, Unregistered user

Goal: View a concert page.

Preconditions:

none

Steps:

- User will open up the concert page, either by searching for it or clicking the page link found on the web.
- User will see the following details about the concert:
   - Venue
   - Concert Info
   - Concert Name
   - Ticket Price
   - Concert Date
   - Artist(s)
   - Tag(s)
   - Report Section
   - Rating
   - Comments Section

Postconditions:

none 

##Use Case 3: View Profile Page

Actors: Registered user, Unregistered user

Goal: View a profile page.

Preconditions:

none

Steps:

- User will open the profile page he will view.
- User will see the following details about the profile:
   - Name
   - Profile Picture
   - Gender
   - Age
   - Location
   - Following
   - Followers
   - Will Attend Section
   - Concert History
   - Liked Artists
   - Liked Genres
   - Biography
- If the user is viewing another user's profile page, he will see a report button.

Postconditions:

none 

##Use Case 4: Edit Account

Actor: Registered user

Goal: Change the profile account features.

Preconditions:

- User must be logged in.

Steps:

- User will press the "Edit Account" button on his profile page.
- User will edit one or more of the following details about the profile:
   - Name
   - Profile Picture
   - Gender
   - Age
   - Location
   - Following
   - Followers
   - Will Attend Section
   - Concert History
   - Liked Artists
   - Liked Genres
   - Biography
   - Change Password
-  User will press the "Save Changes" button when he is done.

Postconditions:

none 

##Use Case 5: Search Another User

Actors: Registered user, Unregistered user

Goal: Search for another user.

Preconditions:

none

Steps:

- User will click on the search bar.
- User will enter the name of the user he would like to search for.
- User will press the "Search" button when he is done.
- After pressing the button, user will see other user's accounts with the searched user's name.

Postconditions:

- User will find the user he was searching for.

##Use Case 6: Search Concert

Actors: Registered user, Unregistered user

Goal: Search for a concert.

Preconditions:

none

Steps:

- User will click on the search bar.
- User will be able to select one or more of the following:
   - Search by Name
   - Search by Artist(s)
   - Search by Venue
   - Search by Date
   - Search by Tags
   - Search by Location
   - Search by Price Range
- User will enter the words he wants to search for according to his selections.
- User will press the "Search" button when he is done.
- After pressing the button, user will be able to see the concerts he was searching for.

Postconditions:

- User will find the concert he was searching for.

##Use Case 7: Registration/Sign-up

Actor: Unregistered user

Goal: Create a Looking4Concerts account.

Preconditions:

none

Steps:

- User will click the "Sign-up" button to be redirected to the sign-up page.
- User will fill in the required fields:
  - Name
  - E-mail address
  - Password
- If the user will sign-up using an existing social media account, he will press the relevant social media icon and fill in the required field:
   - Password
- After filling in, he will click the "Create Account" button.

Postconditions:

- User will become a registered user. 

##Use Case 8: Sign-in

Actor: Registered user

Goal: Sign in to the Looking4Concerts account.

Preconditions:

- Being a registered user

Steps:

- User will click the "Sign-in" button to be redirected to the sign-in page.
- User will sign in by filling in:
  - E-mail address
  - Password
- After filling in, he will click the "Sign in" button.

Postconditions:

- User will become logged in. 

##Use Case 9: Get Recommendations

Actor: Registered user

Goal: Get recommendations to find a concert that suits the user's musical taste.

Preconditions:

- User must be logged in.

Steps:

- User will click the "Newsfeed" button to be redirected to the Newsfeed.
- User will see recommended concerts under the recommendations section.

Postconditions:

- User might attend to one of the recommended concerts. 


##Use Case 10: Get Notifications

Actors: Registered users

Goal: Get notifications from followed users.

Preconditions:

Being logged in

Steps:
- User will click the "Newsfeed" button on top bar to go to the Newsfeed.
- User will click the "Notifications" button to be redirected to the Notifications feed.
- User will see the recent actions of followed users under the notifications section.

Postconditions:

User might attend to a concert which one of the followed users attends to. 



##Use Case 11: Follow Another User 

Actors: Registered users  

Goal: Follow a registered user which is a friend of the user or someone that have musical taste similar to the user's.

Preconditions: 

Being logged in

Steps: 

- User will search a user by his / her name then clicks his / her link or clicks his / her link from a concert attendees section. 
- In the page of the viewed user clicks on the follow button. 

Postconditions: 

User might see notifications from the newly followed users activities.  


##Use Case 12: Report Other Users

Actors: Registered users

Goal: Reporting frequently misdirecting users to prevent them giving false info, or users that post unappropriate content. 

Preconditions:

Being logged in

Steps:

- User will go to misdirecting users profile page via use case 3.
- On that profile page the user clicks on the report button. 

Postconditions:

None

##Use Case 13: Rate Concerts

Actors: Registered users

Goal: Rating a concert to give a general idea about admiration of people interested in that concert

Preconditions:

Being logged in

Steps:

- User will go through steps indicated in user case 2 to open up the concert page, that is ; either by searching for it or clicking the page link found on the web.
- User will be able to rate the concert on a certain scale, which is going to be determined later.

Postconditions:

None

##Use Case 14: Comment on Concerts

Actors: Registered users

Goal: Commenting on concerts to build a communication network among users interested in that concert

Preconditions:

Being logged in

Steps:

- User will go through steps indicated in user case 2 to open up the concert page, that is ; either by searching for it or clicking the page link found on the web.
- User will click on 'Leave a comment' button and type his comment in the designated box.
- User will click on the submit button after he is done writing his comment.

Postconditions:

None

##Use Case 15: Upvote/Downvote Comments

Actors: Registered users

Goal: Upvoting/Downvoting comments of other users to make important or useful information appear at the top of comment section and prevent comments containing false information to mislead other users

Preconditions:

Being logged in

Steps:

- User will go through steps indicated in user case 2 to open up the concert page
- User will see the comments about that concert in the comment section
- User will click on the upvote button near a comment he likes or he finds useful
- User will click on the downvote button near a comment he finds disturbing or misleading

Postconditions:

None



##Use Case 16: Social Media Integration

Actors: Unregistered users

Goal: Social Media integration will help the user to enter the system easily as a registered user. User does not have to fill the registration informations such as e-mail, password, username etc.

Preconditions:

User should have a Facebook account.

Steps:

- User will try to comment or give vote but s/he will not be able to do this.
- User should register the system.
- In 'Sign In' page, there will be an option as "Login with Facebook".
- User will easily enter the application via his/her Facebook account.

Postconditions:

None

##Use Case 17: Reporting Concert Informations

Actors: Registered users

Goal: Some malicious people may give incorrect information. To prevent this information pollution, report system will function.

Preconditions:

- Being Registered User

Steps:

- Users will see incorrect information.
- Users will report the concert. 
- If number of reports exceed the limit, the concert page will be automatically removed.

Postconditions:

None