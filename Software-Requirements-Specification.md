# Non-functional requirements
2. System saves user credentials to the database as not confirmed  
3. System sends an e-mail for email confirmation
4. User receives the email    
5. User clicks on the link he/she received by the email to complete the registration procedure 
6. System updates user credentials to confirmed  
7. System redirects the user to the login page  
8. User provides credentials  
9. System checks the credentials  
10. System sends a response (correct credentials -> generated JWT token, wrong credentials -> error message)  
11. User is redirected to the main page 

### Login
12. User provides credentials  
13. System checks the credentials  
14. System sends a response (correct credentials -> generated JWT token, wrong credentials -> error message)  
15. User is redirected to the main page
### Change Password
7. User make a requests to change the password  
8. User receive a link which redirects to another page to change the password  
9. User sends change request for the password 

# Functional requirements
## 1. Authentication and Authorization

|Req No.  |Requirement                                                                  |
|---------|-----------------------------------------------------------------------------|
|FR 1.1   |User creates a profile by providing his/her email, name, surname and password|
|FR 1.2   |User logs in the system via providing the email and the password             |
|FR 1.3   |User can reset his/her password                                              |
|FR 1.4   |User can logout                                                              |
|FR 1.5   |User can delete his/her account                                              |

## 2. Audit tracking

|Req No.  |Requirement                  |
|---------|-----------------------------|
|FR 2.1   |There will be no audit system|

## 3. Searching

|Req No.  |Requirement                                             |
|---------|--------------------------------------------------------|
|FR 3.1   |User can search for a particular topic                  |
|FR 3.2   |System searches for the selected keyword in the database|

## 4. Reporting/Results

|Req No.  |Requirement                                                                  |
|---------|-----------------------------------------------------------------------------|
|FR 4.1   |Corresponding twit's text will be presented according to the searched keyword|
|FR 4.2   |Users will be able to go to the twit itself on Twitter                       |
|FR 4.3   |Results will be represented in a predefined form of charts illustrating the most used entities processed from Wikidata|
|FR 4.4   |Users can save results or make a request to get them to their email          |
 
## 5. Database

|Req No.  |Requirement                                                                          |
|---------|-------------------------------------------------------------------------------------|
|FR 5.1   |System saves new keywords to the Database as new keywords are searched               |
|FR 5.2   |System saves fetched twits to the Database according to the keyword list periodically|
|FR 5.3   |System saves user data into Database                                                 |
|FR 5.4   |User can save their search history into the Database as long as they prompt it       |

## 6. History

|Req No.  |Requirement                                               |
|---------|----------------------------------------------------------|
|FR 6.1   |Users can display the results that they have already saved|
|FR 6.2   |Users can delete their search history                     |


## 7. Backup and recovery

|Req No.  |Requirement                                  |
|---------|---------------------------------------------|
|FR 7.1   |System will backup the Database periodically |
|FR 7.2   |Database will be recovered in case data loss |


