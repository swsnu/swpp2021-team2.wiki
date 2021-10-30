# Smart Travel
Requirements and Specification Document
<br>
10/30/2021, version 1.1

## Project Abstract
Whether you are planning for a short break in between your business trip or for a month long backpacking trip across the country, planning a trip is never easy. Especially with the breakout of the worldwide pandemic, COVID-19. It has become even more difficult to travel without worrying about safety. It can also be confusing and overwhelming to find the most recent information regarding regulations before traveling internationally. Not only this, but the process of planning for a trip becomes stressful when you just want to pack your bags and leave. In order to provide a more efficient process, we suggest using Smart Travel, an application that plans a trip for the user by generating an editable itinerary without the stress and hassle. The user simply enters information such as location, type of travel, number of days, and number of people. Then, Smart Travel uses the given data to create an itinerary for the number of days. There is also an easy to use drag-and-drop feature, so the user can customize locations to their likings by adding or deleting parts of the itinerary. In addition, there are other features such as social distancing levels for different countries and a chatbot to provide personalized guidance.

## Document Revision History
* Rev. 1.0 2021-10-07 - initial version
* Rev. 1.1 2021-10-30 - revised version
  * Added explanation for each pages in the UI Requirements section
  * Break itinerary generation into parts and move login to sprint 3

## Customer
For travelers and explorers who…
* Want to easily create a travel plan
* Struggle with making an itinerary
* Still want to keep a degree of control with the drag-and-drop feature
* Want to travel safely and efficiently during the pandemic
* Don't want to lose too much time by looking for information across numerous website

## Competitive Landscape
There are three other companies that we have identified as competitors: _Airbnb_, _Expedia_, and _Trip Advisor_
<br>
While all the websites aid in planning for travel, Smart Travel differs from this by...
* Generating an editable itinerary for the user
* Providing information on social distancing levels
* Including a chatbot to provide guidance for the user
<br>

* Airbnb
  * Provides information for finding housing
  * Has a review system for both hosts and users
  * Does not have a page dedicated to travel planning
* Expedia
  * Allows one to search for flight tickets, hotel stays, and car rentals
  * Can be purchased in a package or separately
  * Does not have a space to search for or organize activities
* TripAdvisor
  * Provides a lot of information regarding lodgings, restaurants and activities
  * Has a huge customer base which gives a lot of feedback and information on travel experiences
  * But fail to deliver a simple trip planner
  * Is time consuming because of all the information that you have to filter because they might not fit in your schedule
  * Has too much features which makes the process of planning a simple trip too complicated

## User Stories

### Feature 1. Logging in (Sprint 3)
* Primary Actor: Standard User
* Preconditions:
  * The user is not already logged in
* Scenario:
1. The user inputs their login informations and click the confirm button
2. The system confirms the authentication
* Exceptions:
  * 2.a. One of the login information is incorrect
    * The system tells the user that one of the input is invalid, then go back to step 1
* Acceptance Tests:
  * Checks if the login worked
  * Checks if the user is correctly redirected

### Feature 2. Viewing locations (Sprint 3)
* Primary Actor: Standard User
* Preconditions:
* Scenario:
1. The anonymous user fills in the destination of their choice
2. The system outputs locations at the destination along with the type of travel for each
* Exceptions:
  * 2.a. The location is input is invalid
    * The system tells the user that the corresponding input is invalid, then go back to step 1
* Acceptance Tests:
  * Checks if the input is invalid and properly sends an alert in that case
  * Checks if the valid input generates locations along with the travel type

### Feature 3. Generate an itinerary (Sprint 3)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
* Scenario:
1. The user chooses a location and a period
2. The user chooses a type of travel (leisure, very active...)
3. The system confirms the informations and make a list of suggested places
4. The system generates a random itinerary based on that list of suggested places
5. The system presents a list of places that might interest the user but was not included in the itinerary to the user
* Exceptions:
  * 3.a The location or the period is incorrect
    * The system informs the user of that issue, then go back to step 1
  * 3.b The type of travel is incorrect
    * The system informs the user of that issue, then go back to step 2
* Acceptance Tests:
  * Checks if the location and period is correctly sent
  * Checks if the type of travel is correctly sent
  * Checks if the system properly take a list of suggested places
  * Checks if the system properly make a random itinerary

### Feature 4. Favorite the itinerary (Sprint 3)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
  * The user is on a generated itinerary
* Scenario:
1. The user clicks the favorite button
2. The system saves it to their favorited itineraries
* Exceptions:
* Acceptance Tests:
  * Checks if the system properly saves the itinerary

### Feature 5. Delete an itinerary (Sprint 3)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
  * The user must have at least one favorited itinerary
* Scenario:
1. The user clicks the delete button
2. The system asks if the user is sure of their choice
3. The user confirms their choice
4. The system deletes it from their favorited itineraries
* Exceptions:
  * 3.a. The user instead clicks the cancel button or quits without confirming
    * The itinerary should not be deleted, then the user stays on their favorited page
* Acceptance Tests:
  * Checks if the system properly deletes the itinerary
  * Checks if the system does not delete the itinerary if the user cancels

### Feature 6. Add a place to the itinerary (Sprint 4)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
  * The user is on a generated itinerary
* Scenario:
1. The user drags a place from a list of suggested places
2. The user drops it to the itinerary
3. The system adds it to the itinerary and modify its informations
4. The user clicks the confirm button
5. The systems confirms the changes and saves the modifications
* Exceptions:
  * 2.a. The user does not drop the place at a correct location
    * Nothing should happen, then go back to step 1
  * 4.a. The user instead clicks the cancel button or quits without confirming
    * The itinerary should not change, then the user gets redirected to the main page
* Acceptance Tests:
  * Checks if the modified itinerary is properly saved
  * Checks if the itinerary is not changed if the user cancels

### Feature 7. Delete a place from the itinerary (Sprint 4)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
  * The user is on a generated itinerary
* Scenario:
1. The user drags a place from the itinerary
2. The user drops it to a trash
3. The system deletes it from the itinerary and modify its informations
4. The user clicks the confirm button
5. The systems confirms the changes and saves the modifications
* Exceptions:
  * 2.a. The user does not drop the place at a correct location
    * Nothing should happen, then go back to step 1
  * 4.a. The user instead clicks the cancel button or quits without confirming
    * The itinerary should not change, then the user gets redirected to the main page
* Acceptance Tests:
  * Checks if the modified itinerary is properly saved
  * Checks if the itinerary is not changed in case of cancelling

### Feature 8. See social distancing levels (Sprint 5)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
  * The user must have a generated itinerary
* Scenario:
1. The user clicks on one of their itinerary
2. The system pulls the correct locations of the places of the itinerary
3. The system pulls the corresponding social distancing levels
4. The system shows the social distancing levels to the user
* Exceptions:
  * 3.a. The system can not find informations on the social distancing levels
    * The sytem should warn the user that they did not find the safety guidelines and suggest them to look for them
* Acceptance Tests:
  * Checks if the system properly shows the safety guidelines if they are found
  * Checks if the system properly shows the warning if it's not found

### Feature 9. Chatbot (Sprint 5)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
* Scenario:
1. The user types in the chatbox for recommendations
2. The user clicks the send button
3. The chatbot searches for keywords in the message that was sent
4. The chatbot gives recommended places based on the message sent by the user
* Exceptions:
  * 3.a. The chatbot fails to find keywords in the message
    * The chatbot should ask the user to reformulate their question
  * 4.a. The chatbot does not find places matching the user needs
    * The chatbot should state that they could not find a place suitable to the user
* Acceptance Tests:
  * Checks if the message is properly sent
  * Checks if the chatbot gives correct suggestions (e.g. if the user ask for recommendations in Seoul, they should not get recommendations in the US)
  * Checks if the chatbot properly shows exceptions messages

## User Interface Requirements
![Sprint1 UI](https://github.com/swsnu/swpp2021-team2/blob/main/ui_pics/Sprint1%20UI.png)

### Login Page:
This is the first page every user arrives at. If a user is not connected, then they have to log in on this page.
If a user does not have login information, then they can click on the sign up link to go to the SignUp Page. Otherwise they can enter their login information (username + password) in the corresponding boxes and connect.

### SignUp Page:
This is the page where a user can make an account for the website. They need to enter an username, a password, confirm their password and their email. Once done, they confirm and should they have correctly entered their information, the account will be created.

### Selection Page:
If a user clicks on the “Get Started” button on the previous two pages, they will be redirected to this page.
Here an user can select their destination, select their preferred type of travel and the dates of the trip. This is a mandatory step before generating an itinerary. Once they have chosen the details of their trip and confirm, it will redirect them to the Itinerary page.

### Itinerary Page:
This is where a user will have their itinerary generated and displayed.
If it’s a newly generated itinerary, it will take the information chosen during the Selection page.
If the user arrived at this page from the Favorites page, it will display whatever itinerary they have selected.
At the side of the page, it will also display other suggestions/recommendations. The user can drag and drop whatever recommended activities they want from this list. Also, a user can delete an activity from their itinerary with the same drag and drop feature.
A user can save the currently displayed itinerary if they are satisfied with it.

### Favorites Page:
This is the page where the favorite itineraries of the user are stored. The user can select one of their favorite itineraries to modify them. It will redirect the user to the Itinerary page.
They can also simply delete an itinerary.
