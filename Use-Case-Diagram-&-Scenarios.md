To see in detail, open the image in a new tab.
![Use Case Diagram](https://www.lucidchart.com/publicSegments/view/741ef03f-f8e6-4efb-a429-386863c3d2ae/image.jpeg)

## Scenarios:
### Leroy Velasquez

It was Leroy's childhood dream to become a singer. Just turning 21, he has gained some popularity with his 3-year-old band called "Harmonic Kids". His band has a Spotify account, a Facebook and an Instagram page. However, no matter how hard they try, they cannot let enough people know of their concerts. So, Leroy goes on the Internet to search for a platform where his band can post their concerts and get valuable feedback from the users. Shortly he comes across "Looking4Concerts" and likes the sincere atmosphere of the application. He is especially astounded by how detailed some user profiles are and is entertained by the exclusive information about specific concerts in comments sections such as; how the rapper George Watsky jumped into the crowd and broke a woman's arm in his concert at Alexandra Palace in 2013. He and his friends have an upcoming concert in two weeks and it is the perfect time to put it up on the app. Leroy quickly signs up and creates the concert event. Scrolling through the comments after the concert, he has a thankful smile on his face.

### John Smith
Meet John, a 21-year-old student who loves music and is playing the guitar himself. He frequently goes to concerts, but is desperate when it comes to finding them. Facebook he thinks is way too general, including all types of events. He wants to be able to easily search for concerts. He also has a Spotify account and a certain taste in music and he wishes that someone who knew him could just suggest him concerts. While he wanders around his college campus thoughtfully, he bumps into his friend Josephine. He opens up the situation to her and finds out about a new application called **"Looking4Concerts"**. He takes out his laptop right away to give it a shot.

* John opens the Web application. He sees the main page for a non-registered user.
* He searches a Maroon 5 concert. He clicks on one of the concerts that come up after the search.
* He tries to post a comment in the concert page but fails since he is not registered.
* He signs up (and then automatically signs in and is taken to the main page).
* He goes to his profile page and fills in the details (liked artists, genres...), puts up a cool profile picture.
* He goes to the Recommendations and sees a list of concerts.
* He clicks on one of the concerts and then selects "Will Attend".
* He remembers his friend Josephine who suggested the app and goes to Search and types her name.
* He clicks on her profile and follows her.
* He looks at Josephine's concert history and clicks on a Pink concert.
* He posts a comment in the concert page: "I was there too! Wish I knew this app back then."
* John goes to his profile page and creates a new concert.

### Sarp and Mert
Sarp is 20 years old and he is a student in Massachusetts Institute of Technology(MIT). He likes going concerts. Especially, Anatolian Rock concerts are indispensable for him. However, this style is organized only in Turkey and he goes Turkey only once in a year. Therefore, he should choose a date according to an Anatolian Rock concert. His friend Mert recommends him 'Looking for Concert' app. Then, Sarp registers the app with his Facebook account easily and he starts to follow Mert. He goes Mert’s profile page and he notices that Mert is going an Anatolian Rock concert. Urgently, he goes the concert page and looks the date, venue, ratings, artists informations. Then, he decides to go that concert with his friend Mert and he marks as 'Will attend' and comments as 'Wait for me Turkey, I will be there :))'. The concert date comes, Sarp and Mert go to İstanbul in Turkey. They enjoy it well. After concert, Sarp comments again as 'I did not go to any other concert like this. That was awesome!'.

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

- Registered Users will be able to edit the concert page, report concert info and report system merge. 

##Use Case 3: View Profile Page

Actors: Registered user, Unregistered user

Goal: View a profile page.

Preconditions:

none

Steps:

- User will open the profile page he will view.
- Registered User will see the following details about the profile:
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
- Unregistered User will see the following details about the profile:
   - Name

Postconditions:

- Registered Users will be able to edit their account if they are viewing their own profile page, and report a user if they are viewing another user's profile page.

##Use Case 4: Search Another User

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

##Use Case 5: Search Concert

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

##Use Case 6: Registration/Sign-up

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

##Use Case 7: Sign-in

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

##Use Case 8: Get Recommendations

Actor: Registered user

Goal: Get recommendations to find a concert that suits the user's musical taste.

Preconditions:

- User must be logged in.

Steps:

- User will click the "Newsfeed" button to be redirected to the Newsfeed.
- User will see recommended concerts under the recommendations section.

Postconditions:

- User might attend to one of the recommended concerts. 

##Use Case 9: Follow Another User 

Actors: Registered users  

Goal: Follow a registered user which is a friend of the user or someone that have musical taste similar to the user's.

Preconditions: 

- Being logged in

Steps: 

- User will search a user by his / her name then clicks his / her link or clicks his / her link from a concert attendees section. 
- In the page of the viewed user clicks on the follow button. 

Postconditions: 

- User will get notifications about the newly followed users activities.  

##Use Case 10: Mark A Concert As Attended/Will Attend
Actors: Registered users

Goal: Marking a concert as attended or will attend 

Preconditions:

- Being logged in

Steps:

- User will go to the concert page that they are going to mark themselves.
- If the concert date hasn't arrived yet, user will click the "Will Attend" button. Else, user will click the "Attended" button.

Postconditions:

- User will be able to rate and comment on the concert. User can also upvote/downvote comments.


