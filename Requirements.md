# Project Requirements (Revised after the first set of feedback)

## Glossary
- **User:** A person (hopefully not a bot!) who opens and uses the application on either Web or mobile platforms. Can be registered or non-registered.
- **Page:** A screen view of the application which is exposed to the user. Contains text, media, and links for navigation within the app. Can be the homepage, sign-up page, profile page, concert page etc.
- **Concert:** It is the same as a concert real-life, but it is only just information about the concert stored and displayed on a page.
- **Non-registered User:** A user who has not signed up for the application. Can anonymously browse pages but cannot create any kind of new content.
- **Registered User:** A user who has signed up for the application. Has a profile page that includes personal information. Can benefit from all the features of the application.
- **Profile picture:** A picture that can optionally be provided by a registered user. Will appear on the user's profile page, on the news feed of his followers upon an action of the user (attending a concert, commenting on a concert), by the comments he makes.
- **Concert history:** A list of concerts a registered user has attended in the past.
- **Will attend:** A list of concerts a registered user wishes to attend in the future.
- **Tag:** Basically a piece of informative text a user associated with a concert. Remember Instagram #hashtags? Just like that!
- **Comment:** A body of text written by a registered user. Can be posted in the comments section of a concert page. Can be upvoted or downvoted by other registered users.

## Functional Requirements

- **1.** User Requirements
    - **1.1** Registered Users
       - **1.1.1** Registered users shall be signed up.
          - **1.1.1.1** Registered users shall sign-in using their sign-up information. 
          - **1.1.1.2** Registered users shall stay signed-in until they logout.
       - **1.1.2** Registered users shall have a personal profile page.
          - **1.1.2.1** In each profile page, each user shall have a name, profile picture, birth date, and location.
             - **1.1.2.1.1** Users shall enter these pieces of information when signing up. 
             - **1.1.2.1.2** Users shall be able to edit their profiles whenever they want to.
          - **1.1.2.2** In each profile page, each user shall be able to see his concert history, following/followers, liked artists and liked genres.
             - **1.1.2.2.1** Users shall be able to see the concerts they will attend to and the concerts they have attended in the concert history.
       - **1.1.3** Registered users shall be able to connect their accounts with a Spotify account.
       - **1.1.4** Registered users shall be able to follow other users.
          - **1.1.4.1** Users shall get notifications when a user they follow goes to a concert.
       - **1.1.5** Users shall be able to search for concert pages based on one or more of the following: artist name, venue, date, tags, and location (city/district).
       - **1.1.6** Users shall be able to create concerts by providing the required information.
       - **1.1.7** Users shall see and interact with concert pages.
          - **1.1.7.1** In the concert page, users shall be able to see the artist, venue, concert date, tags, ratings, minimum and maximum ticket prices and comments.
          - **1.1.7.2** Users shall be able to add semantic tags about genres, artist’s country of origin, etc. by entering text and then choosing from the presented options retrieved from a 3rd party semantic tag repository such as Wikidata.
          - **1.1.7.3** Users shall be able to rate a concert.
          - **1.1.7.4** Users shall be able to comment on a concert.
             - **1.1.7.4.1** Users shall be able to upvote/downvote comments.
          - **1.1.7.5** Users should be able to report false information on concert pages (fake concert pages, fake tags, etc.) and make suggestions for correction.
             - **1.1.7.5.1** Suggestions should be made by reporting the page.
                - **1.1.7.5.1.1** Users should be able to report the whole concert page if they think it is a fake concert.
                - **1.1.7.5.1.2** Users should be able to report each information (artist, date, venue...) on the concert page separately.
             - **1.1.7.5.2** Users should be able to upvote a report.
          - **1.1.7.6** Users shall be able to suggest merges if two concert pages are for the same concert.
       - **1.1.8** Users should be able to report other users.

    - **1.2** Non-Registered Users
       - **1.2.1** Non-registered users shall be able to sign-up anytime.
       - **1.2.2** Non-registered users shall only be able to view concert pages and user profiles.
          - **1.2.2.1** In the concert pages, non-registered users shall be able to see the artist, venue, concert date, tags, rating, and comments.
          - **1.2.2.2** In user profiles, non-registered users shall only be able to view the name of the user. 
          - **1.2.2.3** Non-registered users shall not be able to interact with the concert pages or user profiles.
             - **1.2.2.3.1** Non-registered users shall not rate concerts.
             - **1.2.2.3.2** Non-registered users shall not mark a concert as Attended or Will attend.
             - **1.2.2.3.3** Non-registered users shall not comment on concerts.
                  - **1.2.2.3.3.1** Non-registered users shall not upvote/downvote comments. 
             - **1.2.2.3.4** Non-registered users shall not follow registered users.
             - **1.2.2.3.5** Non-registered users shall not report concert pages.
       - **1.2.3** Non-registered users shall be able to search for concert pages based on one or more of the following: artist name, venue, date, tags and location (city/district).

- **2.** System Requirements
   - **2.1** User
      - **2.1.1** System shall save the user's login information, concert history, liked artists liked genres, followers and the users they follow. 
      - **2.1.2** System shall check whether each user e-mail is unique.
      - **2.1.3** When a user is signing up, the system shall require a name, an email address and a password. Adding a profile picture, age and gender should be optional.
   - **2.2** Concert Page
      - **2.2.1** System shall require information about the artist, venue and concert date during the creation of a concert page.
      - **2.2.2** System should decide on the sorting order of comments based on the upvotes/downvotes.   
      - **2.2.3** System shall merge concert pages if the dates and artists of two concerts are the same. It can also merge concert pages based on suggestions provided by users.
         - **2.2.3.1** If 10 users suggest that two concert pages are for the same concert, the system should merge them.
      - **2.2.4** Each separate information in a concert page shall have a Report option (where the user enters a suggestion). If enough votes are collected, the system shall automatically change that information with the suggestion.
   - **2.3** False Information/Inappropriate Behaviour
      - **2.3.1** System should remove inappropriate comments, fake concert pages, etc. based on user feedback.
      - **2.3.2** System should close reported accounts based on user feedback.   
   - **2.4** Recommendations 
      - **2.4.1** System shall send users recommendations according to their concert history, users they follow, liked artists/genres.
      - **2.4.2** System should use semantic tags to find concerts that may indirectly match a user’s musical interests.
   - **2.5** Annotation
      - **2.5.1** System shall allow users to annotate images or texts which will be used for further enhancements to the system.

## Non-Functional Requirements

- **1.** Usability
   - **1.1** Users shall navigate to every page within the application using at most 3 links.
   - **1.2** There shall be a support team available 7/24 that the users can consult if they need any help (in English or Turkish).
   - **1.3** The language of the application shall be in English since it is the most widely used language in the world.
- **2.** Third Party Integration
   - **2.1** Google Maps API shall be used for location finding.
   - **2.2** Spotify API shall be used for connecting Users to their Spotify account and be giving them recommendations.
   - **2.3** Wikidata API shall be used for fetching semantic tags.
- **3.** Security
   - **3.1** Database system shall be protected from unauthorized access.
   - **3.2** To prevent DoS attacks, a Captcha shall be asked upon sign-up.
   - **3.3** User account email shall be unique.
   - **3.4** User account email shall be valid.
   - **3.5** If the user signs up using another social media account, the system shall check for validity.
   - **3.6** Personal info shall be kept private for each user.
- **4.** Portability
  - **4.1** The system shall have both Android and Web versions.	
     - **4.1.1** Android version shall be available to versions 4.4 (KitKat) and higher.
     - **4.1.2** Web version shall run on latest versions of Google Chrome, Mozilla Firefox browsers.
- **5.** Performance
   - **5.1** Any search shall return results in no more than 5 seconds with a good internet connection.
   - **5.2** There shall be no noticeable lag, scrolling should be smooth with a good internet connection.
- **6.** Scalability
   - **6.1** The system should be able to handle at least 10000 registered users.
- **7.** Reliability
   - **7.1** When the system is down, it shall be recovered within 48 hours.
   - **7.2** All data should be backed up and no data shall be lost in case of a system failure.
