# Test plans
### Connecting to a database
* Make a connection and run the file to output connection found if the test was successful or connection failed if it was unable to connect
### Creating a login interface for the user
* Allow users to enter their booking reference
* Prints True when user enters a valid booking reference that is in the database table
* Print a descriptive message when validating the user input and it fails (Length check for the booking reference)
* Print a descriptive message when validating the user input and it fails. Validating the format of the booking reference (3 letters and 5 numbers)
* Test data can be gotten based on the valid booking reference entered (First name, Last name, ID, booking reference, and checked in)
### Allowing the user to check in
* If a user has already checked in then a message should be outputted saying they have already checked in
* When a user has not already checked in they should be able to check in
* Retest of the test above
* When a user who has not already checked in, checks in, the database should be updated to reflect they have checked in
* Retest the test above after fix
* When a user has checked in then try to check in again, they should now be unable to check in

# Results
### Connecting to a database
* The test failed as I had tried connecting to the wrong database. I have now changed it and a connection is established
### Creating a login interface for the user
* The test passed - When asked a user is able to provide an input
* The test passed - The user can enter their booking reference which is then found in the database
* The test passed - The correct error message is outputted when the input is too large or too small
* The test passed - The correct error message is outputted when the input is in an incorrect format
* The test passed - The whole row was printed to the console successfully
### Allowing thee user to check in
* The test passed - When a user who has already checked in tries to check in again, a message is outputted to them
* The test failed - When a user who had not checked in yet tried to check in, it was not letting them, saying they had already checked in
* Retest passed - A user who has not already checked in is able to check in and a user who has not already checked in cannot check in again
* The test failed - When the user tried to check in an error would show up or the database would not update
* Retest passed - The database is now updated if a user checks in
* The test passed - When a user who has just checked in logins in with the booking reference and tries to check in again, they are unable to

# Screenshots
### Connecting to a database
* <img width="228" height="84" alt="image" src="https://github.com/user-attachments/assets/de452f0d-2a1c-4833-818d-379bdd5974ac" />
### Creating a login interface for the user
* <img width="285" height="43" alt="image" src="https://github.com/user-attachments/assets/4ffb9a5d-8518-41ad-8dc1-25ee9831d51d" />
* <img width="273" height="50" alt="image" src="https://github.com/user-attachments/assets/9a6b337a-23ee-486e-b984-8676495122b7" />
* <img width="486" height="50" alt="image" src="https://github.com/user-attachments/assets/c2bd0098-59bf-4d86-aac4-50f8929f1b61" />
* <img width="497" height="58" alt="image" src="https://github.com/user-attachments/assets/f5b8243c-f4b6-477a-8dc0-09aa0588a616" />
* <img width="288" height="51" alt="image" src="https://github.com/user-attachments/assets/acd4a5b1-88a0-45f2-9465-954e4048a37e" />
### Allowing the user to check in
* <img width="354" height="52" alt="image" src="https://github.com/user-attachments/assets/3764e206-61af-4ece-8651-3dfa795b6940" />
* <img width="352" height="167" alt="image" src="https://github.com/user-attachments/assets/92d30e66-d97b-4f7c-bd25-b3cd6959fe78" />
* <img width="272" height="102" alt="image" src="https://github.com/user-attachments/assets/5797bc6d-f293-4573-8c15-76a5a8645165" />
* <img width="357" height="53" alt="image" src="https://github.com/user-attachments/assets/e83963d3-9330-4046-827c-8d3ccb79f1cc" />








