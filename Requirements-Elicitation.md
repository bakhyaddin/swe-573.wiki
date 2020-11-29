# Project's highlights:
* Analyzing and visualizing short texts from social media (Twitter is preferred).
* Following and making sense about the content on social media about a certain topic.
* This project is not commercial

# Requirements Specifications
## Functional Requirements

### Business rules
1. What the system is supposed to do?  
2. What are the features to achieve the goals?  
  2.1.	What does this feature need to do?  
  2.2.	What is the end result of doing this?  
  2.3.	What happens next?  

### Authentication
3. What is required to register to the system?  
4. What is required to login to the system?  

### Authorization
5. What kind of users is the system going to have? (admin, customer). 
6. What contents are going to be allowed to be created by what users?  
7. What contents are going to be allowed to be deleted by what users?  
8. What contents are going to be allowed to be updated by what users?  
9. What contents are going to be allowed to be read by what users?  

### Audit tracking (if it is required)
10. What data is required to be tracked by whom?  

### Searching/reporting requirements. 
11. What can be searched?  
12. What can be reported to the users? 
 
### Historical data and Database. 
13. What is the expected size of data saved in Database?  
14. What kind of data is going to be in Database except for user data?  
15. What is the time interval for the system should query data from API? (it is known that Twitter API return twits from the last couple of weeks). 
### Backup and recovery. 
16. What is the time interval for the system user should backup?  



## Non-functional Requirements
1. Are there any performance requirements?  
  1.1. Number of concurrent users or operations?   
  1.2. What would be a reasonable amount of time that you would expect to wait for the XXXXX page to appear after logging in  
  1.3. What would be a reasonable amount of time that you would expect to wait for get results?  
 
2. Are there any security requirements?  
  2.1. Who should have access to the data?  
  2.2. Are there any governmental privacy agreements to which we must adhere (GDPR)?  
  2.3. How will user authorization be assigned?  

3. Are there any software quality attribute requirements?  
  **Flexibility**  
  3.1. Will we need to add new features?  
  3.2. Will this be used as a model for other projects?  
  3.3. How easy will it be to modify features?  
  **Integrity**  
  3.4. How will we resist unauthorized entry?  
  3.5. How will we need to protect the privacy of the data?  
  **Reliability**  
  3.8. What are some of the crucial areas where if the system displays incorrect data?  
  **Maintainability**  
  3.12. How easy will it be to correct a problem in the software?  
 
4. Searching/reporting requirements. 
  4.1. How the users supposed to search? (input, dropdown)  
  4.2. How the users get reports?  
  4.3. How the results should be displayed?  

5. Database.  
  5.1. How the system is going query data from the API?  



