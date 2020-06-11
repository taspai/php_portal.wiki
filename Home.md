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