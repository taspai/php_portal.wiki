# Welcome to the php_portal wiki!

## Purpose and security
This project is created solely for demonstration purposes. It does not handle real data, and consists of the simplest methods that can be possibly used to create this result.
This project does not focus in security, and since, as stated above, it does not handle real data and will not be used in any other context than demonstration this is okay for the time being. Given enough time this shall be looked into.

## Mentality
This project is created in a REST API mentality, but with a simplified implementation. Normally a REST API would have the back-end and front-end devided, with only a single means of communication being GET/POST/... commands on specific endpoints of the backend and JSON replies for the front-end to display content, but for simplicity and time constraint reasons it is implemented as traditional html-php website.

## Structure
In the above sense we have the root of the project holding all of the HTML that will be displayed to a user, while the folder 'scripts' contains the "back-end" of the server, that does the computing. Of course this is all an illusion as the "front-end" includes the "back-end" files. But let us not waste time in trifling details.

## Config
The basic configuration in config.php contains the database (simple mysql database) credentials and link to connection, as well as a path for logging that suits better for debugging.
Other configuration to be noted is that this was created to be run locally on the linux machine with apache2. It is not made to be accessible through the web, and I was only accessing it through `localhost/page.php` endpoint.

## Database
There are very few entities in this application, there is administrators, users and applications. It is heavily implied that administrators are also users with extra privilage so they share a single table with a flag `type_admin` to distinguish them. Now  normally in situations that you have two full entities where one is connected to the other you would use 3 tables, one for each entity and one that only make the connection between the ids of those two.
For simplicity reasons the 3rd table was not created as in this scenario an application will always be connected to a single user, therefore I included the user id in the application to make things easier and simpler. Therefore the only tables in the EER will be `user` and `application`.

### Table user 
Table user contains information about administrators and employees, as they both belong in the superclass user. 
The fields of this table are: 
* id - Primary key, auto ascending, the unique identification of the user
* name  - The name of the user
* surname - The surname of the user
* email - The email of the user, also used as username for loging in
* password - The password this user needs to log into the system
* type_admin - Whether the user is an employee or an administrator 

### Table application
Table application contains information about the applications submitted by the users. The fields are : 
* id - Primary key, auto ascending, the unique identification of the application
* uid - (You could maybe call it Foreign Key?) It is the unique id of the user who made the application
* date_submitted - The current date when the submit button was pressed
* date_from - The date that the user requests to leave
* date_to - The last date that the user requests to be away
* days - how many days the above is (Note this normally isn't needed as we know the dates, but it could later mean how many working days are in the above period.
* text - The reason the user makes the application
* status - Whether the application is accepted, rejected, or still pending