# Smart Travel
Requirements and Specification Document
<br>
10/07/2021, version 1.0

## Project Abstract
Whether you are planning for a short break in between your business trip or for a month long backpacking trip across the country, planning a trip is never easy. Especially with the breakout of the worldwide pandemic, COVID-19. It has become even more difficult to travel without worrying about safety. It can also be confusing and overwhelming to find the most recent information regarding regulations before traveling internationally. Not only this, but the process of planning for a trip becomes stressful when you just want to pack your bags and leave. In order to provide a more efficient process, we suggest using Smart Travel, an application that plans a trip for the user by generating an editable itinerary without the stress and hassle. The user simply enters information such as location, type of travel, number of days, and number of people. Then, Smart Travel uses the given data to create an itinerary for the number of days. There is also an easy to use drag-and-drop feature, so the user can customize locations to their likings by adding or deleting parts of the itinerary. In addition, there are other features such as social distancing levels for different countries and a chatbot to provide personalized guidance.

## Document Revision History
Rev. 1.0 2021-10-07 - initial version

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

Notably,
* TripAdvisor
  * Provides a lot of information regarding lodgings, restaurants and activities
  * Has a huge customer base which gives a lot of feedback and information on travel experiences
  * But fail to deliver a simple trip planner
  * Is time consuming because of all the information that you have to filter because they might not fit in your schedule
  * Has too much features which makes the process of planning a simple trip too complicated

## User Stories

### Feature X. Name (Sprint X)
* Primary Actor:
* Preconditions:
  * Pre
* Scenario:
1. 
* Exceptions:
  * stepNumber and what went wrong
    * What it should do to correct the issue
* Acceptance Tests:
  * Test

### Feature 1. Signing up (Sprint 2)
* Primary Actor: Anonymous User
* Preconditions:
* Scenario:
1. The anonymous user fills in their username, password and email and click the confirm button
2. The system confirms the input, creates a new account and informs the user that the sign up process is done
* Exceptions:
  * 2.a. One of the input is invalid
    * The system tells the user that the corresponding input is invalid, then go back to step 1
* Acceptance Tests:
  * Checks if the input is invalid and properly sends an alert in that case
  * Checks if the valid input is properly stored

### Feature 2. Logging in (Sprint 2)
* Primary Actor: Standard User
* Preconditions:
  * The user is not already logged in
* Scenario:
1. The standard user input their login informations and click the confirm button
2. The system confirms the authentification
* Exceptions:
  * 2.a. One of the login information is incorrect
    * The system tells the user that one of the input is invalid, then go back to step 1
* Acceptance Tests:
  * Checks if the login worked
  * Checks if the user is correctly redirected

### Feature 3. Generate an itinerary (Sprint 3)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
* Scenario:
1. The user choose a location and a period
2. The user choose a type of travel (leisure, very active...)
3. The system confirms the informations and make a list of suggested places
4. The system generates a random itinerary based on that list of suggested places
5. The system presents a list of places that might interest the user but was not included in the itinerary to the user
* Exceptions:
  * 3.a The location or the period is incorrect
    * The system informs the user of that issue, then go back to step 1
  * 3.b The type of travel is incorrect
    * The system informs the user of that issue, then go back to step 2
* Acceptance Tests:
  * Check if the location and period is correctly sent
  * Check if the type of travel is correctly sent
  * Check if the system properly take a list of suggested places
  * Check if the system properly make a random itinerary

### Feature 4. Add a place to the trip (Sprint X)
* Primary Actor: Standard User
* Preconditions:
  * The user must be connected
  * The user has correctly filled their preferences and travel informations
* Scenario:
1. 
* Exceptions:
  * stepNumber and what went wrong
    * What it should do to correct the issue
* Acceptance Tests:
  * Test

## User Interface Requirements