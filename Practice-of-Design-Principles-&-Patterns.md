Ex. [Feature Name]
Function: explain of what specific methods do
Design Pattern: explain what design pattern you have used and why it fits the feature.

1. Account
* Function: A feature that lets users create an account and log in. Account creation is done by creating a non-existent username and password.
* Design Pattern:

2. Profile
* Function: A feature that allows users to set up a new profile or modify changes. Users are able to change profile details such as name, pronouns, year of study, the field of study, study styles, and preferred study buddy preferences. As of now, study buddy preferences include year(s) of study, field(s) of study, and study style(s).   
* Design Pattern:

3. Matching Algorithm
* Function: This feature is an algorithm that creates a Linked List of potential study buddies. Potential study buddies are determined by checking the current user's preferences against every other user's details; those with more details that match the current user's preferences are sorted at the front of the LinkedList.
* Design Pattern: This algorithm follows a strategy design pattern. This design pattern was chosen keeping the future in mind. There may be more ways to compare a user's preferences against other details and these ways of comparing will inevitably keep piling up. By following a strategy design pattern, we can add new algorithms or modify existing ones without changing the code of the context or other strategies.

4. Swiper
* Function: This feature allows users to view their most compatible study buddy's profile. While seeing the study buddy's profile, the user can then send a request to match with the study buddy. This feature also allows a user to accept or reject another study buddy's request to match.
* Design Pattern:

5. Chat
* Function: This feature allows users to send chat messages to study buddies they have matched with. When a user has accepted another user's request to match, a chatroom will open between them. In this chatroom, the user will be able to send messages to the study buddy.
* Design Pattern: This feature implemented a Factory Design pattern because users will constantly be sending messages to each other and it would be inefficient to create new objects for each message. 

6. Notifications
* Function: This feature will send a notification to the user for any accepted matches they've received as well as any new chat messages. (idk specifics).
* Design Pattern:

7. Recommended Study Spot
* Function: This feature will recommend a study spot between 2 users in their chatroom. This feature will check through both users' preferred study spots and create a sorted list based on their preferences. Study spots that have a higher preference will be sorted at the front of the list.
* Design Pattern:


