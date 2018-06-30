# Iteration 1:

**Some of the Non-Functional requirements are listed below:**

**1. Performance:**<br/> 
* This application should be available 24x7, 365 days for users except during maintenance and allow users to log in quickly.<br/>
* Login information should store in no time.  
* There should not be any page loading delays which cause inconvenience to users.<br/>
* Importing data into the database should be fast.<br/>
* Generate data promptly requested by users.<br/>

**2. Operational:**<br/>
* This application will run on any system which has the browser.
* Imported data should be present in the database. 
* It should support with commonly used browsers like Google Chrome, IE.

**3. Cultural/Political:**<br/>
* The information of students is protected with data protection act.
* Data of the students is collected and stored after an agreement with the student.

**4.  Backup:**<br/>
* In case the data is lost, a copy of data is maintained as a backup to recover the data in the local systems.
* If need "cron jobs" is a service which is available used for regularly updating the data to the database.

**5.  Security:**<br/>
* The system should allow only the NW student center staff members to access the website.
* The data which is being accessed here is confidential so the system should only allow authorized users to access the data.
* The system shouldn't allow the staff members to edit the contents of the data.

**6.  Availability:**<br/>
* The data from this application is stored in a secured database and is made available to the authorized persons.
* If the internet service is disrupted while sending data to server the information can be sent again on verification.

**7. Scalability:<br/>**
* It specifies the availability of the factors required for this application in terms of the physical components of the process i.e., data storage, network bandwidth, hardware etc.
* To improve the performance of work, there should be different software and hardware entities on a single unit.<br/> 
* The resources in this application should handle more work and additional capacities.<br/>

**8. Mobility:**<br/>

* Mobility specifies the suitability of the system for different platforms. <br/>
* The system should be operational on mobile devices with various operating conditions like different screen sizes, performances.
* The system should also make use of different input devices on a mobile device like touch screen, camera. 


**9. Code Re-Usability:**<br/>
* The application makes use of different libraries and classes(helper in PHP) which can be used in different pages for updating and for generating the reports from the server.
* While designing UI  we can use the .ejs rather than be coding repeatedly.

**10. Platform Compatibility:**<br/>
* The application is cross platform compatible .
* It is also cross browser comaptible and can be opened with all major browsers.

**11. Easy Access:**<br/>
* The report generation with the application using multiple filters is easy.
* The import and export of data from database is easy with the options like import data and export data.

**12. Stability:**<br/>

* The application should perform consistently the specified functions without failure.<br/> 
* In the case of a failure, application should be able to rebuilt its performance level and recover the data directly affected.<br/>  
* It should be more specific on the software failure consequences, how to protect from failures, an action plan for error detection and for correction.<br/> 

**13. Reliability:**<br/>
* The probability that a product will operate for a specified number of transactions without failure is reliability. 
* The application meets all the requirements of the client and is designed as it was intended to perform.
* The data stored from the application has no redundancy.
* The test results of reliability should be stated in terms of measurements.</br>

**14. Integrity:**<br/>
*  The application can handle interface failures, by fixing the errors as soon as possible.
*  Any bad data coming through the application can be filtered out while importing data.
*  Referential integrity constraint in databases tables is applied to maintain consistency of the database.
*  Image standards are maintained if any images used in the application.

**15. Robustness:<br/>**
* The application should tackle with errors during execution and cope with erroneous input.<br/>
* Handle these kind of the problems like when internet connection goes down, power outage problems, hardware failure or replacement, invalid inputs etc., to avoid inconvenience to the users.<br/>
* It should determine the recovery time, percentage of events causing catastrophic failure and probability of a data corruption after a failure.<br/>