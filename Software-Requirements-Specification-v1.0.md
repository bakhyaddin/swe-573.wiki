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

