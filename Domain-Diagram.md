![image](https://github.com/nmsu-cs/project-circle-of-business-friends/assets/49569914/c291c95b-2c68-40dd-9adc-2dfcea5caa7b)

# Entities

User: Represents individuals who use the app. Key attributes might include user ID, username, password, profile information (e.g., age, gender, preferences, bio, location), and contact information.

Profile: Often a part of the User entity or managed separately to detail personal preferences, interests, biographical data, and multimedia elements like photos or videos.

Match: Represents a pairing or potential connection between two users, based on criteria such as mutual interests, geographical proximity, compatibility scores, etc.

Message: Facilitates communication between users. Attributes could include sender, receiver, message content, timestamp, and status (read/unread).

Preferences: Stores user preferences for potential matches, which could include age range, interests, location radius, etc.

Interaction: Logs and manages interactions such as swipes (like, dislike), views, and other engagement metrics between users.

# Relationships

User to Profile: One-to-one relationship where each user has one profile.

User to Match: Many-to-many relationship, as users can have multiple matches and each match can involve two users.

User to Message: One-to-many relationship, as a user can send and receive multiple messages.

User to Preferences: One-to-one or one-to-many, if users can set multiple sets of preferences for different contexts.

# Challenges

Dynamic User Data: User preferences and profiles may change frequently, which must be accurately reflected in real-time in the app.

Scalability: The system must handle potentially large volumes of data and interactions due to user base growth.

Complex Queries: The need to efficiently execute complex queries for matches and interactions.

User Experience: Ensuring a smooth, enjoyable user experience that keeps personalization and responsiveness at the forefront.