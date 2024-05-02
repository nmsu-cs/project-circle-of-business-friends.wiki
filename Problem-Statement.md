### PROBLEM STATEMENT:
Creating connections on NMSU campus is a difficult task, particularly since Crimson Connection is not a super popular site or app that students use to meet new people, and meeting new people can be difficult to find a match. If there was a application that could use math to facilitate connections and then route users to the already built and secure Crimson Connection site, it could hit two birds with one stone. 

The project would need some way to take in user information and create a profile. To avoid the threat of SQL Injections and unclean queries, an ORM would be useful. Plus using a database file that can be stored in the project would be easier than having to worry about ports and the machine configuration of each developer and deployment server.
We would also need to validate users, so implementing some authentication was important on signup. Email authentication was our chose since we can screen out invalid users by the domain '@nmsu.edu'. The profile development needed to be scalable, so new options can be added easily. 

We also needed some way to figure out how to match users to other users. Math would be easiest, but what math was difficult to choose from. We decided on using vectors to represent a users interests, and calculating the cosine similarity between other vectors (with normalization). For the one-input aspects we defined the similarity to other aspects with a graph structure, and the edges would represent the value of their similarity. Age would be calculated from DOB, compared and normalized. We then would be able to take these separate scores, weight them, and add together for an overall score. If we were to ever get to alpha testing, this would be beneficial as we could tweak the weights and values in the graph to give the best experience.

We also want to implement the ability to chat with other users they are matched with, but this was an unknown field to us so finishing it would be difficult.

For providing events, Crimson Connection did not have an API that we could access so we opted for scraping the actual html and providing the link to the actual page. We would provide the general info for view in the app, and the option to visit the event itself hosted on Crimson Connection. For future implementation, if Crimson Connection had more events, we would have to come up with a way to analyze the content, and identify it as a vector which we would compare to a user and their matches to provide relevant events for the user.

### END USER PROFILE:
The end user profile should be able to log in or sign up. Edit their profile which would intern update matched users that they could interact with (either via built in chat, or establish connection via social media). They would also be able to see events that are happening on campus and the ability to access those events from Crimson Connection.

### VALUE PROPOSITION:
This product will provide a facilitated way to meet new people, and boost event attendance by providing exposure.

### PRODUCT CORE:
The things that this product will do the best is use mathematics to create a pool of people to interact with by filtering out extremes of people. It will also generate more exposure and boost usage of Crimson Connection, making it act as a post board of activities.
