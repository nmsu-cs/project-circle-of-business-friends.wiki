# Welcome to the project-circle-of-business-friends wiki!

## Project name: NMSU&Me (social media website)

### Sprint 1: Core Infrastructure and User Registration **FINSIHED**
* Essential routes have been established, landing page routes to both login or sign up, sign up can route to profile creation, and both login and signup route to the user portal. Overall, a user can now register, login, and view their specific user portal
* Database using SQLAlchemy has been established. Since we are new to this project, the database may be updated to include other attributes that we may be unaware of at the moment. 

### Sprint 2: Refining Core Infrastructure and User Registration **IN PROGRESS**
Must-haves:
* Implement email verification
* Implement age verification
* Add a feature to upload images to profile creation
* Add the ability to edit profile information
* Change profile creation from string input to select from pre-defined options (this is to help the matching algorithm development)
* Matching algorithm must start development.
* User portal to display match options and confirmed matches.

Should haves:
* Test data set that can easily be inserted into the database (this is for the case that the database must be cleared to add new attributes or tables)
* CSS Templates to make pages more visually appealing
* Error message handling fixed. 

Could haves:
* Certificate authentication so users can access without issue after deployment (more of a learning opportunity if anything)
* Add "fancy" HTML or CSS functionality, for example, the ability to swipe between a user's matches.
* Regarding SQLAlchemy, when accessing a user object, also access matched user objects to make updating simpler.

Potential issues to think about: (May be overthinking this)
* Comparisons across the entire database if the database becomes very large.
* Matches table holding information of every single match. Perhaps we can just exclude matches that are below a certain score.
* If two users are accessing the database, how can we be sure that if an update to the database is made on one user, it'll show for the users? 
* How often should the matching algorithm be run? At each instance a profile is made/updated? Or set times for updates?

These will be added to the issues page for now. We can figure out once we meet about what issues should be posted where since these aren't bug-related but more conceptual. 
