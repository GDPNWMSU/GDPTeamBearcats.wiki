# Use Case Diagram:

![Use Case Diagram](https://github.com/GDPNWMSU/GDPTeamBearcats/blob/master/Images/usecase_diagram.PNG)



# Use Case Scenarios:

## Use Case Scenario 1 <br/>
Use Case Name: Manage User Profile <br/>
Actor: Student Success Center admin <br/>
Scope: In reporting application <br/>
Level: User goal level <br/>
Description: Student Success Center admin can manage their own profile and can manage the user accounts. The admin can add new user accounts, edit the details, delete existing accounts and can view the users. Once the admin makes necessary changes, the system updates the changes in the database file  <br/>
Preconditions: Admin account should have been added as a root user account and admin should log in to the account. <br/>
Normal Course:
1. Admin should log in to the account. <br/>
2. Navigate to the home page and select the manage account option. <br/>
3. In the manage account page, admin can add a new user account, edit, delete the existing user accounts. <br/>
4. Admin can be able to view the updated user accounts and their information.

## Use Case Scenario 2<br/>
Use Case Name: Login <br/>
Description: Student success center staff should provide their username and password to log in to the account. Once they click on submit button, the system validates the provided credentials and allows the users to the account if the information matches or else error message will be shown. <br/>
Actor: Student Success Center admin/staff<br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User should have an existing account to log in. <br/>
Normal Course:
1. The user should provide their unique username/id and password. <br/>
2. The user should click on submit button. <br/>
3. The system validates the credentials provided by the user. <br/>
4. The user is logged into the account if the credentials are correct or else an error message will be displayed. <br/>

## Use Case Scenario 3<br/>
Use Case Name: Password Reset<br/>
Description: Student success center staff should provide their username and password to log in to the account. If the user forgets the password, the user can request for password change. <br/>
Actor: Student Success Center staff/admin <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User should be a registered member. <br/>
Normal Course:
1. The user should provide their unique username/id and password. <br/>
2. If the password provided by the user is wrong or if the user forgets the password, the system requests for an email id or phone number to send the link to reset the password.<br/>
4. By clicking on the link provided, the user can reset the password by providing the old password and new password. <br/>
5. The system updates and confirms the new password.

## Use Case Scenario 4<br/>
Use Case Name: Import Notes Excel File <br/>
Description: Student Success Center Admin/Staff imports the notes report excel data into the database. Imported files are used to generate notes reports. <br/>
Actor: Student Success Center Admin/Staff <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions:  The user will login into the account through valid login credentials. <br/>
Normal Course:
1. The user will navigate to the home page and selects upload data option to upload data files <br/>
2. Select file type from the drop-down list provided </br>
3. To upload, the user should select at least one file type provided <br/>
4. If the user selects incorrect file then an error message is displayed to select correct file <br/>
5. After correct file upload, uploaded excel file is saved into the database <br/>
6. The uploaded file status will be updated by the system to the user <br/>

## Use Case Scenario 5<br/>
Use Case Name: Import activity excel files <br/>
Description: Admin/staff members of the student success center imports the activity excel file into the database. Imported files are used for making individual advisory reports and summary reports.<br/>
Actor: Student Success Center Admin/Staff <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User must log-in to the account.  <br/>
Normal Course:<br/>
1. The user navigates to the home page and selects upload data option to upload data file.<br/>
2. Select file type from the drop-down list provided in the upload page.</br>
3. To upload, the user should select at least one file type provided. <br/>
4. If the user selects an incorrect file, then an error message should be displayed to select correct file. <br/>
5. Once the file is uploaded, the excel file is saved into the database. <br/>
6. The uploaded file status will be updated by the system to the user and it is retrieved during reports generation. <br/>

## Use Case Scenario 6<br/>
Use Case Name: Import flags excel files <br/>
Description: Admin/staff members of the student success center must able to Flags report excel file data into the database in order to view the records.<br/>
Actor: Student Success Center Admin/Staff <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User must log-in to the account.  <br/>
Normal Course:<br/>
1. The user will select the upload option to upload the files.<br/>
2. After choosing this option, the user must select the type of file "excel" from the drop-down menu.<br/>
3. after uploading the excel file. The excel data is saved into the database <br/>
4. The user gets an acknowledgment showing the data is saved into the database.<br/>
6. The user logs out from the account.<br/>

## Use Case Scenario 7<br/>
Use Case Name: Generate individual adviser reports <br/>
Description: Student Success Center Admin or Staff should log in to the account and generates reports from the system. Based on the specific date or date range selection, they can pull specific adviser reports.  <br/>
Actor: Student Success Center user <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: The user must have a valid username and password and required data should be present in the database on specific dates  <br/>
Normal Course:
1. The user should log in to the account <br/>
2. Navigate to the homepage and click on generate report option </br>
3. Select ‘Individual Adviser Report’ option from the drop-down list provided <br/>
4. In the generate reports page, select a specific date (or) select “From date” and “To date” in the calendar displayed <br/>
5. Provide the required adviser's ID  to generate the appointment report <br/>
6. The specific report is generated and to save the report into the local system, select the required format  in which report is (Excel/PDF) needed<br/>
Exceptions: If the user entered incorrect adviser ID, then an error message is displayed to provide valid details.

## Use Case Scenario 8<br/>
Use Case Name: Generate Appointment summary report <br/>
Description: Student success center staff/admin login to their account. The admin or the staff can generate a summary report that contains all the appointments scheduled and the appointments canceled within a date range. <br/>
Actor: Student Success Center staff/admin <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User should log in to the account. The date range that is in the database should be provided. <br/>
Normal Course:
1. The user should log in to the account. <br/>
2. The user should select the from date and to date. <br/>
3. After selecting the date Range the user can generate the summary report by clicking on the generate summary option. <br/>
4. user can save the report into the system by selecting the format.<br/> 
5. user can log out off the account. <br/> 

## Use Case Scenario 9<br/>
Use Case Name: Generating Flags Reports <br/>
Description: Admin/staff members of the student success center must able to generate reports based on the flags raised. <br/>
Actor: Student Success Center User/Admin <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User must log in to the account. The date range that is in the database should be provided.  <br/>
Normal Course:
1. The user must able to login into account. <br/>
2. After validation, the user must able to select the "type of the flag" from the drop-down menu. <br/>
3. Simultaneously the user has to specify date (or) "To date" and "From date". So that the reports related to that specific date can be generated. <br/>
4. After selecting the option, the user must click on the generate report button to get the reports of the flag raised. <br/>
5. And now, the user can able to save the reports in the required format. <br/>
6. The user logs out from the account. <br/>

## Use Case Scenario 10<br/>
Use Case Name: Generate Notes Report <br/>
Description: Admin/staff members of the student success center must able to generate notes reports.<br/>
Actor: Student Success Center Admin/Staff <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User must log-in to the account. The date range that is in the database should be provided. <br/>
Normal Course:<br/>
1. The user will select the generate report option.<br/>
2. After choosing this option, the user must select "Notes Report" from the drop-down menu.<br/>
3. Simultaneously the user has to specify Date (or) "To date" and "From date".So that the reports related to that specific date can be generated. <br/>
4. After selecting, the user must click on the generate report button to get the reports of the notes.<br/>
5. Now, the user can able to save the notes reports in the required format(Text, Excel format). <br/>
6. The user logs out from the account.<br/>

## Use Case Scenario 11<br/>
Use Case Name: Exporting from online report <br/>
Description: Student success center staff/admin login to their account and generate the reports. Once they generate the report, they can export the online report to excel, pdf or CSV file depending upon the requirement.  <br/>
Actor: Student Success Center staff/admin <br/>
Scope: In reporting application <br/>
Level: Strategic level <br/>
Preconditions: User should log in to the account and filter the user requested fields to generate the report. <br/>
Normal Course:
1. The user should log in to the account. <br/>
2. The user should generate the report by filtering the user requested fields.<br/>
3. Based on the requirement, the user can export the online report to excel, pdf or CSV file. <br/>