## User Stories and Implementation Status

### Completed User Stories

#### As a student, I want to have a safe experience so that I don’t feel scared to make friends.
- **Implementation:** By implementing email authentication, we ensure that only those with an '@nmsu.edu' email suffix can sign up for NMSUandMe.

#### As a freshman, I want to know about events on campus because I don't know where to go to make friends.
- **Implementation:** We have implemented an events page that uses a web scraping tool to generate a list of upcoming events on campus from Crimson Connection.

#### As an individual, I want to be able to edit my profile to reflect who I am.
- **Implementation:** We have implemented a profile edit page that allows users to change their interests at any time.

### Partially Completed / Work in Progress

#### As a friend, I want to know which events my friends are interested in because I don't want to spend a long time coordinating what to do.
- **Current Status:** We have a functional events page.
- **Next Steps:** We plan to add the ability to RSVP to events within the app and display these RSVPs to other users you have matched with. This feature will allow users to quickly see how many of their friends will be attending an event.

#### As a student, I want to meet new people so that I don't feel alone at school.
- **Current Status:** We have successfully implemented a matching algorithm that uses vectors to generate a similarity score, showing other users with the most similarity first.
- **Next Steps:** We are working on implementing chat functionality to enable users to message other users they connect with.
