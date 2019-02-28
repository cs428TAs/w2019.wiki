# General
## Code Reviews
* Every pull request must be reviewed by a developer on the same team as the implementer, the chief architect or the project manager.
## Performance Testing
* We want our login page to move to the suggested actions layout within 2 seconds.  
* We also want a suggestion to be posted to a Yahoo Fantasy Sports NBA League account with 3 seconds. 
## Testing Tools
* For the front end, we will use Xcode’s built-in Unit and UI testing functionality. We will also do user testing with friends and acquaintances who are familiar with fantasy sports.
* For the backend, we will use JUnit testing. We will also run mock SQL queries using JetBrains’ DataGrip IDE.

# Login Page (03/16 Demo)
## UI Tests
A user can login or register through Yahoo FantasySports. When registering, they will login through Yahoo FantasySports and will complete registration after that login. There will be form validation in the remaining registration fields and will not allow registration to be completed until all forms are filled in with valid information.

## API/Database Unit Tests
We will test that the user information is being stored correctly in the database and that the information is retrievable and modifiable. We will also test that the presenter classes will send and receive the correct request and response shaped for the Yahoo Fantasy Sports API.

## Integration Tests
We will test the integration points between the Route and Repo layer. We will test that a request to login and register at the given endpoint will be properly handled down to the database for both happy and bad paths.
 
# Settings (03/16 Demo)
## UI Tests
A user can change their selected settings on the settings page. Make sure the screen responds correctly when a user changes settings. Test to make sure when settings are changed and you exit the view and come back, the new settings show up. 
## API/Database Tests
We will test to make sure that the backend accurately updates settings for a given user when that user adjusts their settings in the app. 
## Integration Tests
We will test that a request to change settings will be properly handled down to the database. As we add new settings, make sure that everything is still being updated correctly in the database. Set default values for any new settings we add that users may not have seen yet.

# Suggested Actions (03/16 Demo)
## UI Tests
Test that new suggested actions show up in the list. Make sure you can choose to accept or reject a suggested action. When you accept or reject a trade is should disappear from the list. 
## Database/API Unit Tests
We will test to make sure the users selected action for the trade are being stored correctly in the database. We will also test to make sure that the user’s Yahoo FantasySports account accurately reflects any swaps the user has made in the app.
## Algorithms Tests
Test to make sure the algorithms are performing correctly. Test to see if a trade that should be suggested is actually suggested. Test to make sure no unrealistic or impossible trades are suggested. 
## Integration Tests
We will test that a request to accept a trade at the given endpoint will be properly handled down to the database.
