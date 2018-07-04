# Use Case Diagram:

![Use Case Diagram](https://github.com/GDPNWMSU/GDPTeamBearcats/blob/master/Images/usecase_diagram.PNG)



# Use Case Scenarios:

## Use Case Scenario 1 <br/>
**_Use Case Name_**: Manage User Profile <br/>
**_Actor_**: Student Success Center admin <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: User goal level <br/>
**_Description_**: Student Success Center admin can manage their own profile and can manage the user accounts. The admin can add new user accounts, edit the details, delete existing accounts and can view the users. Once the admin makes necessary changes, the system updates the changes in the database file  <br/>
**_Preconditions_**: Admin account should have been added as a root user account and admin should log in to the account. <br/>
**_Normal Course_**:<br/>
1.1. Admin should log in to the account. (FR 2.1)<br/>
1.2. Navigate to the home page and select the manage account option. (FR 1.4,2.3)<br/>
1.3. In the manage account page, admin can add a new user account, edit, delete the existing user accounts. (FR 1.4,2.2)<br/>
1.4. Admin can be able to view the updated user accounts and their information. (FR 2.3)

## Use Case Scenario 2<br/>
**_Use Case Name_**: Login <br/>
**_Description_**: Student success center staff should provide their username and password to log in to the account. Once they click on submit button, the system validates the provided credentials and allows the users to the account if the information matches or else error message will be shown. <br/>
_**Actor**_: Student Success Center admin/staff<br/>
**_Scope_**: In reporting application <br/>
_**Level**_: Strategic level <br/>
**_Preconditions_**: User should have an existing account to log in. <br/>
**_Normal Course_**:<br/>
2.1. The user should provide their unique username/id and password. (FR 1.1,1.4,2.1)<br/>
2.2. The user should click on submit button. (FR 1.1,1.4,2.1)<br/>
2.3. The system validates the credentials provided by the user. (FR 1.4,2.1)<br/>
2.4. The user is logged into the account if the credentials are correct or else an error message will be displayed. (FR 1.1,1.2,1.4,2.1,2.2)<br/>

## Use Case Scenario 3<br/>
**_Use Case Name_**: Password Reset<br/>
**_Description_**: Student success center staff should provide their username and password to log in to the account. If the user forgets the password, the user can request for password change. <br/>
**_Actor_**: Student Success Center staff/admin <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User should be a registered member. <br/>
**_Normal Course_**:<br/>
3.1. The user should provide their unique username/id and password. (FR 1.1,1.4,2.1)<br/>
3.2. If the password provided by the user is wrong or if the user forgets the password, the system requests for an email id or phone number to send the link to reset the password.(FR 1.1,1.4,2.1)<br/>
3.3. By clicking on the link provided, the user can reset the password by providing the old password and new password.  (FR 1.2,1.3,2.1)<br/>
3.4. The system updates and confirms the new password.

## Use Case Scenario 4<br/>
**_Use Case Name_**: Import Notes Excel File <br/>
**_Description_**: Student Success Center Admin/Staff imports the notes report excel data into the database. Imported files are used to generate notes reports. <br/>
**_Actor_**: Student Success Center Admin/Staff <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**:  The user will login into the account through valid login credentials. <br/>
**_Normal Course_**:<br/>
4.1. The user will navigate to the home page and selects upload data option to upload data files (FR 3.1)  <br/>
4.2. Select file type from the drop-down list provided (FR 3.2) <br/>
4.3. To upload, the user should select at least one file type provided (FR 3.2)<br/>
4.4. If the user selects incorrect file then an error message is displayed to select correct file (FR 3.5)<br/>
4.5. After correct file upload, uploaded excel file is saved into the database. (FR 3.6) <br/>


## Use Case Scenario 5<br/>
**_Use Case Name_**: Import activity excel files <br/>
**_Description_**: Admin/staff members of the student success center imports the activity excel file into the database. Imported files are used for making individual advisory reports and summary reports.<br/>
**_Actor_**: Student Success Center Admin/Staff <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User must log-in to the account.  <br/>
**_Normal Course_**:<br/>
5.1. The user navigates to the home page and selects upload data option to upload the data file. (FR 3.1)<br/>
5.2. Select file type from the drop-down list provided in the upload page. (FR 3.2)<br/>
5.3. To upload, the user should select at least one file type provided. (FR 3.2 )<br/>
5.4. If the user selects an incorrect file, then an error message should be displayed to select correct file. (FR 3.5) <br/>
5.5. Once the file is uploaded, the excel file is saved into the database. (FR 3.6) <br/>

## Use Case Scenario 6<br/>
**_Use Case Name_**: Import flags excel files <br/>
**_Description_**: Admin/staff members of the student success center must able to Flags report excel file data into the database in order to view the records.<br/>
**_Actor_**: Student Success Center Admin/Staff <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User must log-in to the account.  <br/>
**_Normal Course_**:<br/>
6.1. The user will select the upload option to upload the files. (FR 3.1)<br/>
6.2. After choosing this option, the user must select the type of file "excel" from the drop-down menu. (FR 3.2, 3.3)<br/>
6.3. If the user selects an incorrect file, then an error message should be displayed to select correct file. (FR 3.5) <br/>
6.4. After uploading the excel file. The excel data is saved into the database (FR 3.6)<br/>


## Use Case Scenario 7<br/>
**_Use Case Name_**: Generate individual adviser reports <br/>
**_Description_**: Student Success Center Admin or Staff should log in to the account and generates reports from the system. Based on the specific date or date range selection, they can pull specific adviser reports.  <br/>
**_Actor_**: Student Success Center user <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: The user must have a valid username and password and required data should be present in the database on specific dates  <br/>
**_Normal Course_**:<br/>
7.1. The user should log in to the account (FR 1.1,2.1)<br/>
7.2. Navigate to the homepage and click on generate report option (FR 1.5,2.4,4.1)<br/>
7.3. Select ‘Individual Adviser Report’ option from the drop-down list provided (FR 4.1,4.4,5.1,5.3,5.4)<br/>
7.4. In the generate reports page, select a specific date (or) select “From date” and “To date” in the calendar displayed (FR 4.1,4.4,5.1,5.2) <br/>
7.5. Provide the required adviser's ID  to generate the appointment report (FR 4.1,4.4,5.1,5.3)<br/>
7.6. The specific report is generated and to save the report into the local system, select the required format in which report is (Excel/PDF) needed. (FR 4.2,4.3,4.4) <br/>
Exceptions: If the user entered incorrect adviser ID, then an error message is displayed to provide valid details.

## Use Case Scenario 8<br/>
**_Use Case Name_**: Generate Appointment summary report <br/>
**_Description_**: Student success center staff/admin login to their account. The admin or the staff can generate a summary report that contains all the appointments scheduled and the appointments canceled within a date range. <br/>
**_Actor_**: Student Success Center staff/admin <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User should log in to the account. The date range that is in the database should be provided. <br/>
**_Normal Course_**:<br/>
8.1. The user should log in to the account. (FR 1.1,2.1)<br/>
8.2. The user should select the from date and to date. (FR 4.1,4.4,5.1,5.2)<br/>
8.3. After selecting the date Range the user can generate the summary report by clicking on the generate summary option. (FR 4.4,5.5)<br/>
8.4. The user can save the report into the system by selecting the format. (FR 4.2,4.3)<br/> 

## Use Case Scenario 9<br/>
**_Use Case Name_**: Generating Flags Reports <br/>
**_Description_**: Admin/staff members of the student success center must able to generate reports based on the flags raised. <br/>
**_Actor_**: Student Success Center User/Admin <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User must log in to the account. The date range that is in the database should be provided.  <br/>
**_Normal Course_**:<br/>
9.1. The user must able to login into account. (FR 1.1, 2.1)  <br/>
9.2. After validation, the user must able to select the "type of the flag" from the drop-down menu. (FR 3.2)<br/>
9.3. Simultaneously the user has to specify date (or) "To date" and "From date". So that the reports related to that specific date can be generated. (FR 4.1,4.4,5.1,5.2) <br/>
9.4. After selecting the option, the user must click on the generate report button to get the reports of the flag raised. (FR 4.4, 5.5)<br/>
9.5. And now, the user can able to save the reports in the required format. (FR 4.2, 4.3) <br/>

## Use Case Scenario 10<br/>
**_Use Case Name_**: Generate Notes Report <br/>
**_Description_**: Admin/staff members of the student success center must able to generate notes reports.<br/>
**_Actor_**: Student Success Center Admin/Staff <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User must log-in to the account. The date range that is in the database should be provided. <br/>
**_Normal Course_**:<br/>
10.1. The user should login to the account. (FR 1.1, 2.1) <br/>
10.2. After choosing this option, the user must select "Notes Report" from the drop-down menu. (FR 3.2)<br/>
10.3. Simultaneously the user has to specify Date (or) "To date" and "From date".So that the reports related to that specific date can be generated. (FR 4.1,4.4,5.1,5.2)<br/>
10.4. After selecting, the user must click on the generate report button to get the reports of the notes. (FR 4.4, 5.5) <br/>
10.5. Now, the user can able to save the notes reports in the required format(Text, Excel format). (FR 4.2, 4.3) <br/>

## Use Case Scenario 11<br/>
**_Use Case Name_**: Exporting from online report <br/>
**_Description_**: Student success center staff/admin login to their account and generate the reports. Once they generate the report, they can export the online report to excel, pdf or CSV file depending upon the requirement.  <br/>
**_Actor_**: Student Success Center staff/admin <br/>
**_Scope_**: In reporting application <br/>
**_Level_**: Strategic level <br/>
**_Preconditions_**: User should log in to the account and filter the user requested fields to generate the report. <br/>
**_Normal Course_**:<br/>
11.1. The user should log in to the account. (FR 1.1, 2.1) <br/>
11.2. The user should generate the report by filtering the user requested fields.(FR 5.1, 5.2)<br/>
11.3. Based on the requirement, the user can export the online report to excel, pdf or CSV file. (FR 4.2, 4.3) <br/>