# Smart Travel
Design and Planning Document
<br>
12/15/2021, version 2.0

## System Architecture
<img src = "https://github.com/swsnu/swpp2021-team2/blob/main/ui_pics/system_architecture_2.png" width="50%" height="50%">

## Document Revision History
Rev. 1.0 2021-10-30 - initial version
Rev. 2.0 2021-12-15

## Design Details
### Model
<img src = "https://github.com/swsnu/swpp2021-team2/blob/main/ui_pics/UML%20Diagram.png" width="50%" height="50%">

### View
1. `Header`
   * header block will always be on the top of the page
   * clicks 'Map' -> Redirect to the map page
   * clicks 'Itinerary' -> Redirect to the itinerary page
   * clicks 'Favorites' -> Redirect to favorite page
   * search bar -> Type in the destination you want to go

2. `Map (/map/)`
   * move around the map
   * see places of interest
   * filter the type of places of interest
   * clicks 'Generate Itinerary' -> Redirect to the itinerary page

3. `Login page (/login/)`
   * logging in with the user account
   * if a user clicks ‘Log in’ button -> moves to 2. Map page

4. `Signup page (/signup/)`
   * sign up the user with the infos they inputted

5. `Itinerary (/itinerary/:itinerary_id/)`
   * view start and end date
   * view location and description
   * drag location 
   * drop location in itinerary list
   * delete location
   * view other activities
   * drag other activities
   * drop other acitivites to itinerary list

6. `Favorites (/favorites/)`
   * view saved locations
   * delete saved location
   * view recommendations

### Backend Design
| API                             | GET | POST | PUT | DELETE |
|---------------------------------|-----|------|-----|--------|
| `/api/map/`                     | Get locations list | Create new itinerary | Update position | X |
| `/api/login/`                   | X | Log in | X | X |
| `/api/signup/`                  | X | Sign up | X | X |
| `/api/itinerary/:itinerary_id/` | Get specified itinerary and itinerary list | X | Edit specified itinerary | Delete specified itinerary |
| `/api/favorites/`               | Get favorited itineraries | X | Edit favorited intineraries | Delete specified itinerary |

## Implementation Plan
* The generation of an itinerary is a pivotal point for the project. This is why we want to implement it as early as possible. This is the very basic functionality for making this application. After that, we plan on implementing the possibilities of modifying the itineraries. This is when the Favorites Page will be needed.

* The social distancing levels and chatbot are the innovative and original aspects of the projects. This is what will separate the project from the other trips generating applications. We want to implement them as early as possible (as it will be discussed in the risk discussion section), but we have to make sure that everything else works before it. This is why these functionalities come later in the project.

### User Stories
| Story                  | Difficulty (1-5) | Time (days) | Dependencies | Sprint | Division |
|------------------------|------------------|-------------|--------------|--------|----------|
| Logging in                                               | 2 | 2 | none                    | 3 | Ellen |
| Log out                                                  | 2 | 2 | Logging in              | 3 | Teddy |
| Search a destination on the map with the search bar      | 2 | 3 | none                    | 3 | Jennie |
| Move around the map                                      | 2 | 3 | none                    | 3 | Ellen |
| Show places of interest around the selected destination  | 3 | 4 | Generate an itinerary   | 3 | Jennie |
| Generate an itinerary                                    | 5 | 5 | Show places of interest | 3 | Ellen, Jennie, Teddy |
| Choose type of itinerary                                 | 2 | 3 | none                    | 5 | Jennie |
| Favorite the itinerary                                   | 1 | 2 | Generate an itinerary   | 4 | Teddy |
| Delete an itinerary                                      | 1 | 2 | Generate an itinerary   | 4 | Teddy |
| Add a place to the itinerary                             | 4 | 4 | Generate an itinerary   | 4 | Ellen, Jennie |
| Delete a place from the itinerary                        | 4 | 4 | Generate an itinerary   | 4 | Jennie, Teddy |
| See social distancing levels                             | 5 | 4 | none                    | 5 | Ellen, Teddy |
| Chatbot                                                  | 5 | 4 | none                    | 5 | Jennie |

### Risk discussion:
* The biggest risk is the story “Generate an itinerary”. This is the main feature of the project and a lot of other stories are dependent on this one. This is why we are going to focus a lot of effort and time early on this feature. Also, given the TA feedback, we decided to break down the user story into multiple ones so it can be more precise and detailed. It will also better pinpoint what may block in case of difficulties.

* While the stories “See social distancing levels” and “Chatbot” are not dependent on others stories, we have to make sure that when implemented they will not break the other features. However, most of the app will work without these two features. This is why we will make sure the other stories are fully functional before working on them. It will be better to implement as early as possible naturally, but because they can be implemented “on top” of the others, they can be done after the core functionalities.

## Testing Plan
We will test in an automated manner with the tools presented in class and practice sessions.

### Unit Testing
We will test every component, reducers and models. We aim for 80% coverage. We will mock external connections (to database, requests…)
Frontend: Jest
Backend: pytest

### Functional Testing
We will test all the apis with pytest-django. We will follow the simple use cases to cover the project. Models will be mocked.
pytest will be used as well and on top of that, pytest-cov, will be used to check coverage.

### Acceptance and Integration Testing
For continuous integration, we will use Travis CI.