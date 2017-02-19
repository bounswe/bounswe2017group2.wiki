#Project Requirements (Draft 1)

##Functional Requirements

- **1.** Users

 - **1.1** Each user shall have a personal profile page.
    - **1.1.1** Each account shall have a unique nick name.
    - **1.1.2** Each profile shall display the user’s concert history.
       - **1.1.2.1** Concert history shall have two parts: Attended and Will Attend.
           - **1.1.2.1.1** Attended part shall include the events the user has attended.
           - **1.1.2.1.2** Will attend part shall include the events that the user currently wishes to attend in the future.
    - **1.1.3** Users shall be able to follow other users. 
    - **1.1.4** There shall be notifications for followed users’ actions.
    - **1.1.5** Each profile shall have following and followers sections.
    - **1.1.6** Each profile shall have a Liked Artists section.
    - **1.1.7** Each profile shall have a Liked Genres section.
    - **1.1.7** Each profile should have a profile picture, school name, age, gender.

- **2.** Events

  - **2.1** There shall be pages for each event.
    - **2.1.1** The event page shall have information about the artist, venue and event date.
    - **2.1.2** The event page shall have semantic tags. Tags should be about genre, artist’s country of origin, etc.
    - **2.1.3** The event page shall include the rating of the event.
    - **2.1.4** The event page shall have a comments section.
      - **2.1.4.1** Users shall be able to upvote/downvote each comment.

- **3.** Search
  - **3.1** Users shall be able to search for other users.
  - **3.2** Users shall be able to search for events.
     - **3.2.1** Concert search should be done based on one or more of the following: artist name, venue, date, tags and location (city/district).

- **4.** Recommendations
  - **4.1** Users should receive recommendations according to their concert history, users they follow, liked artists/genres.
  - **4.2** Semantic tags should be used to find concerts that may indirectly match a user’s musical interests.

##Non-Functional Requirements

- **1.** Accessibility
   - **1.1** Users shall easily meet their needs via the system
- **2.** Third Party Integration
   - **2.1** Google Maps API shall be used for location finding.
- **3.** Security
   - **3.1** Database system shall be protected from unauthorized access
   - **3.2** User accounts id and password shall be unique 
   - **3.3** Personal info shall be kept private for each user
- **4.** Communication
   - **4.1** Front-end and back-end shall have a proper communication system
- **5.** Portability
   - **5.1** The system shall have both Android and Web versions
- **6.** Performance
   - **6.1** System response time shall be very short.
- **7.** Scalability
   - **7.1** System should handle well continuous increase in data.
