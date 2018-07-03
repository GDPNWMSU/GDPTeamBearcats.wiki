**<h1>Iteration-1</h1>**

<h3>Summary of data storage </h3> 
According to the client requirements, the main features in the application are :<br />As if now we have plan these entities.<br />
<ul><li>Student Details : Student_ID,Student_last name,Student_firstname,Student_username,Student_Email.<br />
<li>Advisor Details : Advisor_ID,Advisor_last name,Advisor_firstname,Advisor_username,Advisor_Email.<br />
<li>Appointments and its details : Schedule_timinngs,Appointnment_type,Appointment_reason,Appointment_Location.<br />
<li>Notes : Notes_type,Note_date,Subject_of_Notes,Notes_content,Notes_author.<br />
<li>Flags Raised and its details : Flag_Defination{Flag_name,Flag Description,Flag_Category}.<br /></ul>

<h3>ER Diagram</h3> 
As we are not requirement clear and our client has declined this week meeting we will be discussing with our client next week and draw the ER-diagram.

<h3>Initial plans to secure your data, including access restriction, encryption </h3>
<ul><li>For the storing the passwords in the encrypted format we are using MD5 algorithm.<br />
<li>Database that we are planning to use is MYSQL.<br />
<li>As all the data will be in the server in case of the system crash we the pull the records from server.<br />
<li>As data here is very confidential we can restricting by giving only read access to the staff members.<br /></ul>

<h3>Mapping of functional requirements to data storage</h3>

<h3>Access, sharing and re-use</h3> 
<li> The uploaded data in the application is managed by Student Success Center Staff and admin. 
<li> The data is confidential and users with valid accounts can be able to access this data based on their predefined roles.
<li> Users within the organization can access the data and cannot be shared with any external organizations.
<li> As the data contains confidential information, re-use and redistribution of this data sets is not allowed and access to the database is not provided to any external agencies. 