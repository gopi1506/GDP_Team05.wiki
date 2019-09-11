### Functional Requirements List: 

| SI.NO    |                            Requirement                                          | Priority | Use Case Mapping |
| -------- | ------------------------------------------------------------------------------  | :------: | :--------------: 
|   **1**  |                 **Functional requirements for the user management**                       |          |               
|    1.1   | The system SHALL allow the user to register successfully by entering an email id, full name, password and confirm password.  |    | [Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up)                
|    1.2   | The system SHALL require user email verification.                            |      |   [Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up)             
|    1.3   | The system SHALL allow already registered user to log in successfully.       |    | [Use Case 2](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-2-login)             
|    1.4   | The system SHALL NOT allow the user to register with the already existing or registered email Id.| | [Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up)        | 
|    1.5   | The system SHALL show an alert message to the user after entering an incorrect username/password. | | [Use Case 2](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-2-login)
|    1.6   | The system SHALL navigate the user to reset password page after clicking on a reset password link sent to the registered email id.  |  | [Use Case 4](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-4-password-reset)                 
|    1.7   | The system SHALL store the user credentials to the database.                 |   | [Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up) |             
|    1.8   | The system SHALL hide the contents of the password field for the user.       |    |[Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up),      [Use Case 2](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-2-login)                                    
|    1.9   | The system SHALL store the encrypted user password in the database for security reasons.|  |[Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up)|   
|    1.10  | The system SHALL allow the user to log out upon request.| | [Use Case 3](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-3-logout)   |                                                                                                   
|   1.11   | The system MAY indicate if the password is weak.|      | [Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up)|
|   1.12   | The system MAY provide hints to set a strong password.|      | [Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up), [Use Case 4](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-4-password-reset-or-forgot-password)|
|   **2**  |                 **Functional requirements for a student**                       |          |                                  
|    2.1   | The system SHALL allow the student to view the course list.   |    | [Use Case 6](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-6-display-course-list-by-filtering-the-courses) |            
|    2.2   | The system SHALL allow the student to filter the course list such as completed/current/both. | | [Use Case 6](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-6-display-course-list-by-filtering-the-courses)|  
|    2.3   | The system SHALL allow the student to get a codeword for a course upon request. | | [Use Case 5](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-5-student-obtains-a-code-word)|
|    2.4   | The system SHALL allow the student to navigate to the course start and end survey link if the link is available.|      | [Use Case 5](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-5-student-obtains-a-code-word) |
|    2.5  | The system SHALL inform the student that the course start/end survey is not yet available if the survey links are not available.|      | [Use Case 5](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-5-student-obtains-a-code-word) |
|    2.6   | The system SHOULD allow the student to copy a codeword from the student dashboard.|      | [Use Case 5](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-5-student-obtains-a-code-word)|
|    2.7   | The system SHALL randomly distribute a unique codeword to a student upon request.|      |[Use Case 13](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-13-instructor-randomly-distributes-a-codeword-to-the-students) |
|    2.8   | The system SHALL allow the student to request instructor access. |      |[Use Case 7](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-7-student-request-for-instructor-access) |
|    2.9   | The system SHALL display student dashboard well on iPhone 6s.   |      | |
|    **3** | **Functional requirements for an instructor**                        
|    3.1   | The system SHALL allow the instructor to create a class by providing mandatory details such as unique course name, uploading student roster text file, choosing a frozen codeword set for a class .| | [Use Case 9](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-9-creating-codeword-set-by-an-instructor), [Use Case 14](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-14-display-codeword-sets-for-an-instructor)| 
|    3.2   | The system SHALL allow the instructor to create a class in which he may provide optional details such as course start and end default dates, course start, and end survey link.| | [Use Case 9](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-9-creating-codeword-set-by-an-instructor), [Use Case 14](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-14-display-codeword-sets-for-an-instructor)| 
|    3.3   | The system SHALL allow an instructor to upload a student roster text file that contains a list of student email ids and names separated by a comma. | | | 
|    3.4   | The system SHALL force an instructor to give a course start date before a course end date. | | |
|    3.5   | The system SHALL show a warning message to the instructor when the number of codewords in a codeword set is too close to the number of students.                                                                       
|    3.6  | The system SHALL allow the instructor to manage classes.| |[Use Case 7](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-7-display-classes-for-an-instructor) [Use Case 8](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-8-creating-a-class-by-an-instructor)|   
|    3.7  | The system SHALL allow the instructor to add a student by entering their email id and name. | | [Use Case 12](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-12-editing-a-class-by-an-instructor)|  
|    3.8  | The system SHALL allow the instructor to delete more than one student at a time. | | [Use Case 12](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-12-editing-a-class-by-an-instructor)|    
|    3.9  | The system SHALL display card view of completed classes and current classes with details such as unique course name, codeword acknowledge status, course start, and end survey status and an edit me link to edit a course on the instructor dashboard. | |[Use Case 7](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-7-modification-of-a-class)|
|    3.10 | The system SHALL allow the instructor to download a codeword set file and send to another instructor via an email.| | [Use Case 14](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-14-display-codeword-sets-for-an-instructor)|
|    3.11  | The system SHALL allow an instructor to view the codeword sets created by him. | | |
|    3.12  | The system SHALL allow the instructor to act as a student too.   | | [Use Case 16](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-16-student-view-for-an-instructor)|
|    3.13  | The system SHALL display an instructor dashboard well on iPhone 6s.   |      | |
|    **4** | **Functional requirements for a codeword set**
|    4.1   | The system SHALL allow a user to create a codeword set by entering all mandatory details such as unique codeword set name, uploading a codeword set text file. | | |
|    4.2   | The system SHALL allow a user to upload a codeword set text file that contains a list of codewords separated by a new line. | | |
|    4.3  | The system SHALL allow a user to see all the codeword sets. | | [Use Case 14](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-14-display-codeword-sets-for-an-instructor)|
|    4.4  | The system SHALL allow a user to manage the codeword sets. | | |
|    4.5  | The system SHALL display all codewords present in a codeword set to a user.  | | [Use Case 14](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-14-display-codeword-sets-for-an-instructor)|
|    4.6  | The system SHALL allow a user to validate a codeword set file.| | [Use Case 9](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-9-creating-codeword-set-by-an-instructor), [Use Case 15](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-15-editing--codeword-set-by-an-instructor)|
|    4.7  | The system SHALL disable create/save buttons in the create/edit codeword set page until the codeword set file is valid.| | [Use Case 9](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-9-creating-codeword-set-by-an-instructor), [Use Case 15](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-15-editing--codeword-set-by-an-instructor)|
|    4.8   | The system SHALL allow a user to continue editing the codeword set until it is frozen.    | | [Use Case 15](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-15-editing--codeword-set-by-an-instructor)| 
|    **5** | **Functional requirements for codewords**
|    5.1   | The system SHALL allow a user to make a choice to accept/decline codewords that are violating the soft rules.   |      | [Use Case 10](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-10-upload-codeword-set-file-by-an-instructor), [Use Case 15](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-15-editing--codeword-set-by-an-instructor)|
|    5.2   | The system SHALL NOT allow the codewords which are violating the hard rules.   |      | [Use Case 10](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-10-upload-codeword-set-file-by-an-instructor), [Use Case 15](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-15-editing--codeword-set-by-an-instructor)|                     
|    5.3  | The system SHALL delete the codewords automatically which are violating the hard rules and inform the user about it. |      | |
|    5.4 | The system SHALL give an appropriate message of why a codeword is violating a hard rule. |      | |
|  **6**   |        **Soft rule Functional Requirements for codewords in a codeword set**  |
|    6.1   | The system SHALL consider codewords as similar if the similarity check results in x percent.   |      | [Use Case 10](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-10-upload-codeword-set-file-by-an-instructor), [Use Case 15](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-15-editing--codeword-set-by-an-instructor)|
|    6.2   | The system SHALL consider a codeword as violating a soft rule having a length four.|      | |
|    6.3   | The system SHALL consider a codeword as violating a soft rule having a length less than fifteen and greater than ten. |      | |
|    **7** | **Hard rule Functional Requirements for codewords in a codeword set**  
|    7.1   | The system SHALL allow only codewords that are present in the local English word list. |      | |
|    7.2   | The system SHALL NOT allow codewords with length less than or equal to three. |      | |
|    7.3   | The system SHALL NOT allow codewords with length greater than or equal to fifteen. |      | |
|    7.4   | The system SHALL convert all codewords to lowercase. |      | |
|    7.5   | The system SHALL NOT allow codewords with numbers or special characters. |      | |
|    7.6   | The system SHALL NOT allow codewords with spaces. |      | |
|    7.7   | The system SHALL NOT allow duplicate codewords in a codeword set. |      | |
|   **8**  |                 **Functional requirements for an Admin**                                             
|    8.1   | The system SHALL NOT allow the admin to create classes. |   | [Use Case 19](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-19-admin-permissions)|
|    8.2   | The system SHALL allow the admin to accept/reject the instructor requests on admin dashboard.| | [Use Case 17](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-17-instructor-requests-approval-by-an-admin)|
|    8.3   | The system SHALL allow the admin to revoke instructor privileges.  |  | [Use Case 18](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-18-admin-deletes-inactive-users)|
|    8.4   | The system SHALL NOT allow the admin to register.| |[Use Case 1](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-1-sign-up) |
|    8.5   | The system SHALL NOT allow the admin to delete and edit the classes. | | [Use Case 19](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-19-admin-permissions)|
|    8.6   | The system SHOULD NOT allow the admin to delete students.| |[Use Case 19](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-19-admin-permissions) |
|    8.7   | The system SHALL automatically delete the inactive users in the background who are inactive for 5 years.| |[Use Case 19](https://github.com/HarshithaChettyRagava/GDP1_Team1/wiki/Use-Cases#use-case-19-admin-permissions) |
|    8.8   | The system SHALL allow all the instructors to view the built-in frozen codeword sets created by the admin.    |