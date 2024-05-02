# Nonfunctional Requirements

**Hardware Requirements:** 
You must have internet access to run the application.
Any pseudo-modern PC should be able to run this, there is nothing that is very intense in terms of computational resources.

**Security:**
Currently, the application is not very secure. Passwords are stored as plaintext in the current version, and user authentication is minimal, a user could easily gain access to another account. 
We have measures to ensure only people with a valid @nmsu.edu email are able to register, by sending an authentication code to their email which the user then has to input to finish registering their account. 
User security could also be improved, we had intentions to allow users to block other users, but that functionality was not implemented due to time constraints. 

**Performance:** 
The application should have minimal loading times, with the exception of the event scraper. 
The way the application is currently written, each time the user loads the event page, the events are scraped then and there, which is a somewhat computationally expensive. 
Our original intention was to scrape events hourly on a server and then store them in our database, and simply retrieve event information when the user loads events, but due to time constraints we were unable to implement this functionality.
Furthermore, as currently written the application is not very scalable, and would likely begin experiencing issues if a large amount of users tried to use it at once, due to the way we interact with Flask. 

**Usability:**
Our application is very usable in its current state (though we would NOT make this version publicly available yet due to the security concerns addressed above.) It is very easy for the user to navigate the UI.

**Reliability:**
In order to become reliable, a more scalable solution would need to be found. Furthermore, the event scraping relies on crimsonconnection staying reachable, and not experiencing significant changes to its design. 
