# Iteration 1:
## <b>1. User Account Management</b>
1.1 The system SHALL allow the user to log in and authenticate the user if he/she enter proper credentials. | (Use case 2) | Priority 3 | <br/>
1.2 The system MUST show an error message if the user provides invalid credentials. | (Use case 2, 3) | Priority 4 | <br/>
1.3 The system SHALL allow the user to reset the password. | (Use case 3) | Priority 4 | <br/>
1.4 The system SHALL allow only authorized users like (admins of the NW success 360, staff members) to log in. The visiting user will have only access to the information and contact info in the Page. | (Use case 2) | Priority 2 | <br/>
1.5 The system SHALL provide staff members to have a dashboard with two options one for Uploading data and other for generating reports. | (Use case 4, 5, 6, 7, 8, 9, 10) | Priority 2 |<br/>
1.6 The system SHALL provide admin to Manage users, along with the uploading of data and generating reports. | (Use case 1, 4, 5, 6, 7, 8, 9, 10) | Priority 1 | <br/>

## <b>2. Admin Account Management</b>
2.1 The system SHALL authorize the user to log in as Admin/Superuser after authenticating their credentials. | (Use case 1) | Priority 3 |<br/>
2.2 The system MUST show an error message if admin provides invalid credentials. | (Use case 1, 3) | Priority 3 | <br>
2.3 The system SHALL allow admin to manage users and super users. | (Use case 1) | | Priority 2 |<br/>
2.4 The system SHALL allow admin to generate reports based on Appointments and Student flags. | (Use case 8, 9) | Priority 1 |<br/>

## <b>3. Import Report Data into Application</b>
3.1 The system SHALL allow the user to import the report data into the application. | (Use case 4.1, 5.1, 6.1) | Priority 1 |<br/>
3.2 The system MUST allow the user to select the required format from the dropdown list. | (Use case 4.2, 5.2) | Priority 3 |<br/>
3.3 The system MUST allow the user to upload excel file to the application. | (Use case 4.3, 5.3, 6.2) | Priority 2 |<br/>
3.4 The system MAY allow the user to upload CSV file to the application. | (Use case 4.3, 5.3) | Priority 2 |<br/>
3.5 The system SHALL show an error message if the user uploads incorrect file format. | (Use case 4.4, 5.4, 6.3) | Priority 5 | <br/>
3.6 The system MAY allow the user to filter the required columns in the application, once the report is uploaded. | (Use case 9.3, 10.3, 11.2) | Priority 4 |<br/>

## <b>4. Report Generation</b>
4.1 The system SHALL allow the user to select columns that can be generated for the desired report. | (Use case 8.2, 9.2 9.3, 10.3, 11.2) | Priority 2 |<br/>
4.2 The system MUST allow the user to generate reports in .csv format. | (Use case 8.3, 8.4, 9.4, 9.5, 10.4, 10.5) | Priority 1 | <br/>
4.3 The system MAY allow the user to generate a report in .pdf format. | (Use case 8.3, 8.4, 9.4, 9.5, 10.4, 10.5) | Priority 1 | <br/>
4.4 The system MAY allow the user to export reports from the application. | (Use case 11.2, 11.3) | Priority 3 | <br/>

# Iteration 2:
## <b>5. Data filters based on user preferences</b> <br/>
5.1 The system SHALL allow the user to filter imported data. | (Use case 8.2, 9.3, 10.3) | Priority 1 |<br/>
5.2 The system MUST allow admin to filter data based on the date range (4 weeks, Midterm, Trimester and Annual) durations | (Use case 8.2, 9.3, 10.3) | Priority 1 |<br/>
5.3 The system MUST allow the user (based on role classification) to generate reports by grouping students or faculty based on department or area of work or designation. | (Use case 7, 8, 9, 10) | Priority 2 |<br/>
5.4 The system MUST allow the user to filter data for individual and adding specific fields such as meetings, how many notes student/faculty recorded. | (Use case 11.2) | Priority 3 |<br/>
5.5 The system MUST allow the user to get summarized report on Flags/Kudos. | (Use case 9) | Priority 4 |<br/>