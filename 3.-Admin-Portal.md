# Functionality of the Admin Portal
Once an administrator logs in the system, they will be taken to the admin portal (admin.php).
In this page the admin will see two buttons, one for creating a new user and another one for logging out.
Logging out just clears the session and prompts the user back to welcome page, which is the main page of the application. Seeing that the session is clear the welcome page will prompt the user to log in.
Apart from the two buttons, a table will be displayed with all curent users, clicking the email of a user (which kinda opts-in as the username) will let the administrator modify the information of that user.


## Creating another user
Pressing the create user button will take the administrator to a new form where he has to fill in the information : name, surname, email, password (and confirm password), and the type, whether the user is employee or administrator (hence there can be multiple administrators, but it is unclear to why, how the emails are handled and other details that will be ingored for the moment).
When the administrator fills the above information and presses the Create button he will be taken back to the admin portal and the new user will be created.

## Editing a user
If the administrator clicks on a user's email on the admin portal he will be taken to a page very similar to the create user page, with the same fields, only this time name, surname, email, and type are already fileld in with current values. The administrator has the ability to modify these values and the click the Update button to store the new values in the database.