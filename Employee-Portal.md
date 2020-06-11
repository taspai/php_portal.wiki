# Functionality of the Welcome Portal
The welcome portal is basically the central page. It is just only accessible if you log in. Administrators could enter this page but at this point it is not necessary so they are only taken to the admin portal.
The Employee can see in this page all the applications anyone (or himself if we decide so) has submitted along with their status, ordered by date (note that applications submitted on the same day can appear at random order, due to database only keeping the date and not the time).
Additionally the employee has two button choices. One logs him out of the system, just clearing the session and taking him to the login again, and the other button takes him to the form to submit a new leave request.

## Submiting a Request
Upon entering this form the employee will be expected to give two valid dates that are later to the current date, and fill in a text area with the reason of their request. They can then submit the request which leads to an email being sent to the Administrator. This email contains link to approve or reject the request and in turn another email will be sent to the employee with the result.

### Note 
I tested the emails with tempmail accounts and though they worked, they delayed greatly (over 2 minutes) and made the page irresponsive for that time. This is caused by my current linux sendmail command configuration and the mail sender service will be a major suspect if things do not go as expected.