- [Functional requirements](#functional-requirements)
  * [1. Authentication and Authorization](#1-authentication-and-authorization)
  * [2. Searching](#2-searching)
  * [3. Reporting/Results](#3-reporting-results)
  * [4. Database](#4-database)
  * [5. History](#5-history)
  * [6. Backup and recovery](#6-backup-and-recovery)
- [Non-functional requirements](#non-functional-requirements)
  * [1. Authentication and Authorization](#1-authentication-and-authorization-1)
  * [2. Searching](#2-searching-1)
  * [3. Reporting/Results](#3-reporting-results-1)
  * [4. Database](#4-database-1)
- [Scenarios](#scenarios)
  * [User](#user)
    + [Sign up](#sign-up)
    + [Login](#login)
    + [Logout](#logout)
  * [Search and results](#search-and-results)
    + [Keyword already exists in the database](#keyword-already-exists-in-the-database)
    + [Keyword does not exist in the database](#keyword-does-not-exist-in-the-database)
- [External Services:](#external-services)


# Functional requirements
## 1. Authentication and Authorization

|Req No.  |Requirement                                                                  |
|---------|-----------------------------------------------------------------------------|
|FR 1.1   |User creates a profile by providing his/her email, name, surname and password|
|FR 1.2   |User confirms his/her email                                                  |
|FR 1.3   |User logs in the system                                                      |
|FR 1.4   |User can reset his/her password                                              |
|FR 1.5   |User can logout                                                              |
|FR 1.6   |User can delete his/her account                                              |


## 2. Searching

|Req No.  |Requirement                                                                                 |
|---------|--------------------------------------------------------------------------------------------|
|FR 2.1   |User can search for a particular topic                                                      |
|FR 2.2   |System searches for the selected keyword in the database                                    |

## 3. Reporting/Results

|Req No.  |Requirement                                                                                                           |
|---------|----------------------------------------------------------------------------------------------------------------------|
|FR 3.1   |Corresponding twit's text will be presented according to the searched keyword                                         |
|FR 3.2   |Users will be able to go to the twit itself on Twitter                                                                |
|FR 3.3   |System will do entity linking                                                                                         |
|FR 3.4   |System will represent the most used entities in charts or a graph                                                     |
|FR 3.5   |Users can save results or make a request to get them to their email                                                   |
 
## 4. Database

|Req No.  |Requirement                                                                          |
|---------|-------------------------------------------------------------------------------------|
|FR 4.1   |System saves new keywords to the Database as new keywords are searched               |
|FR 4.2   |System saves fetched twits to the Database according to the keyword list periodically|
|FR 4.3   |System saves user data into Database                                                 |
|FR 4.4   |User can save their search history into the Database as long as they prompt it       |

## 5. History

|Req No.  |Requirement                                               |
|---------|----------------------------------------------------------|
|FR 5.1   |Users can display the results that they have already saved|
|FR 5.2   |Users can delete their search history                     |


## 6. Backup and recovery

|Req No.  |Requirement                                  |
|---------|---------------------------------------------|
|FR 6.1   |System will backup the Database periodically |
|FR 6.2   |Database will be recovered in case data loss |


# Non-functional requirements
## 1. Authentication and Authorization

|Req No.  |Requirement                                                                  |Corresponding FR. |
|---------|-----------------------------------------------------------------------------|------------------|
|NF 1.1   |System saves user credentials to the database as not confirmed               |FR 1.1            |
|NF 1.2   |System sends an e-mail for email confirmation                                |FR 1.2            |
|NF 1.3   |User confirms his/her email by clicking on the received link                 |FR 1.2            |
|NF 1.4   |System changes user status according to the confirmation process success     |FR 1.2            |
|NF 1.4   |User longs in  via providing the email and the password                      |FR 1.3            |
|NF 1.5   |User resets his/her password by priding new a password                       |FR 1.4            |

## 2. Searching

|Req No.  |Requirement                                                                  |Corresponding FR.|
|---------|-----------------------------------------------------------------------------|-----------------|
|NF 2.1   |User provides some keywords to get results from the system                   |FR 2.1           |


## 3. Reporting/Results

|Req No.  |Requirement                                                                  |Corresponding FR.|
|---------|-----------------------------------------------------------------------------|-----------------|
|NF 3.1   |Twits will be illustrated in a table                                         |FR 3.1           |
|Nf 3.2   |Users will go to the twits by clicking of an action on the table             |FR 3.2           |
|NF 3.3   |System will do entity linking using linking using Wikidata entities          |FR 3.3           |
|NF 3.4   |Entity linking will be done SoBigData platform                               |FR 3.3           |

## 4. Database

|Req No.  |Requirement                                                                     |Corresponding FR.|
|---------|--------------------------------------------------------------------------------|-----------------|
|NF 4.1   |System fetches data with help of some Python libraries from the API periodically|FR 4.2


# Scenarios
## User
### Sign up
1. User provides credentials
2. User gets an email for email confirmation
3. User clicks on the received link to and redirect him/her to the login page

### Login
1. User provides email and password
2. System authenticates user and generates a JWT token, and return it
3. If user is authenticated successfully web app redirect user to the main page

### Logout
1. User triggers logout action
2. Web app removes the JWT token from the app

## Search and results
### Keyword already exists in the database
1. User provides the system with a keyword, start date, end date, repost type
2. System authorize the user with the JWT token
3. System gets results from the database if it is already in the Database
4. System does entity linking
5. System creates prompted results
6. System returns the results
7. User either saves or makes a request to get results to his/her email

### Keyword does not exist in the database
1. User provides the system with a keyword, start date, end date, repost type
2. System authorize the user with the JWT token
3. System makes a request to the API to fetch data
4. After fetching data Systems saves the keyword as a fetch-periodically-record
5. System does entity linking
6. System creates prompted results
7. System returns the results
8. User either saves or makes a request to get results to his/her email

# External Services
1. Twitter API
2. WikiData API
3. TagMe API
