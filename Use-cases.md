### Use Cases

### Use Case 1: Sign Up

**Goal:** User creates his/her login credentials for the initial login to the system.

**Primary Actor:** Organization member(Instructor, Student)

**Scope:** System

**Level:** Primary function

**Action Sequence:** 

1. Every member of the organization must create their credentials first using signup functionality in the system(FR 1.1, 2.1).
2. Email verification will be done for every member of the organization while registering into the system(FR 1.2, 1.7, 1.9, 2.2, 2.4).
3. If any organization member is trying to register with existing details it will not allow them to register. Also, admin registrations are not allowed(FR 1.4, 3.5).   
4. Password creation hints are provided and should satisfy the password policy(FR 4.1, 4.2).

**Use case diagram:**

![Sign up](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Sign%20Up.PNG)


### Use Case 2: Login 

**Goal:** User (i.e., Admin, Instructor, Student) can able to login into a portal to perform any action in the system.

**Primary Actor:** Organization member(Admin, Instructor, Student)

**Scope:** System

**Level:** User function

**Action Sequence:**

1. User must provide a username and password in which password data will be hidden(FR 1.8).
2. Based on the data stored in the database, validations will be performed.
3. If the user logged in with the incorrect details, it will show a warning message to the user that the credentials are incorrect and will not allow the user to login into the application(FR 1.5, 2.16).
4. Once the credentials are valid, the user will be navigated to the home page of the application(FR 1.3, 2.5, 3.1).

**Use case diagram:**

![LoginUseCaseDiagram](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/LoginUseCase.JPG)


### Use Case 3: Logout 

**Goal:** User (i.e., Admin, Instructor, Student) can able to log out from any page in the application.

**Primary Actor:** Organization member(Admin, Instructor, Student)

**Scope:** System

**Level:** User function

**Action Sequence:** 

User can simply log out by clicking on the logout button which is available on the upper right corner of the application(FR 1.15, 2.23, 3.9).

**Use case Diagram:**

![Log out](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Log%20out.PNG)


### Use Case 4: Password Reset or Forgot password

**Goal:** User can reset his/her login password for login to the system.

**Primary Actor:** Organization member(Instructor, Student)

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. User clicks on forgot password link(FR 1.6, 2.3, 2.4, 2.6).
2. A reset link will be sent to their registered codeword email address.
3. Once the user clicks on the reset password button, it will get navigated to reset password page in a browser.
4. User is asked to enter a new password and confirm password.
5. Once the validation is done, the new password will be stored in the database.

**Use case Diagram:**

![Reset Password](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Reset.PNG)



### Use Case 5: Student obtains a code word

**Goal:** Student would be able to obtain his/her codeword successfully.

**Primary Actor:** Student

**Scope:** System

**Level:** Primary function

**Action Sequence:**

1. Student clicks on to get a codeword button(FR 1.12).
2. A random codeword from the set of codewords will be assigned to a student(FR 1.12).
3. A student will take course start/end surveys based on the availability of them(FR 1.13).
4. A student can copy a codeword from the student dashboard(FR 1.15).

**Use case Diagram:**

![Student get Codeword](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Student_Get%20codeword.PNG)


### Use Case 6: Display course list by filtering the courses for a student

**Goal:** Student would be able to view the course list by filtering the courses either as completed/current/both courses.

**Primary Actor:** Student

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. A student can sort the courses by filtering the courses(FR 1.11).
2. A student could see the list of courses in the student dashboard(FR 1.11).

**Use case Diagram:**

![Display student courses](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Student_Courses%20Display.PNG)

### Use Case 7: Student request for instructor access

**Goal:** Student would be able to request the instructor access from the student dashboard.

**Primary Actor:** Student

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. A student can see a button of request for instructor access(FR 2.7).
2. A student can click on the request for the instructor access and those request will go to the admin pool(FR 2.7).

**Use case Diagram:**
![Instructor Access](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor%20Access.PNG)

### Use Case 8: Display classes for an Instructor

**Goal:** Instructor can see completed/current/both classes on the instructor home page.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Primary function

**Action Sequence:**
1. An instructor login to the system(FR 2.5).
2. An instructor filters the classes by filtering completed/current/both classes(FR 2.22).
3. An instructor can see course list with course name, course start/end survey link, statistics, edit link(FR 2.13, 2.14).


**Use case Diagram:**

![InstructorDisplayClasses.PNG](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/InstructorDisplayClasses.PNG)

### Use Case 9: Creating a class by an instructor

**Goal:** An instructor can create a class by entering/uploading required information.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Primary function

**Action Sequence:**

1. An instructor clicks on "Create class" option(FR 2.11).
2. An instructor enters the unique course name, uploads the student's file and select a codeword set file to that specific class(FR 2.7, 2.12).


**Use case Diagram:**

![Instructor_CreateClass.PNG](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_CreateClass.PNG)


### Use Case 10: Creating codeword set by an instructor

**Goal:** Instructor would be able to create codeword set.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Primary function

**Action Sequence:**

1. Instructor logs in into the system and clicks on the create codeword set option(FR 2.5, 2.7).
2. The system allows the Instructor to enter the name of the codeword set(FR 2.10).
3. After entering the codeword set name the Instructor clicks on the upload codeword set file and system will show a prompt message on successful(FR 2.7).

**Use case Diagram:**

![Create codeword set](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_Create%20codeword%20set.PNG)


### Use Case 11: Upload codeword set file by an instructor

**Goal:** Instructor would be able to upload code words.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Secondary function
 
**Action Sequence:**

1. Instructor clicks on the choose file option after the codeword set file creates(FR 2.9).
2. The system allows the Instructor to choose a file to upload(FR 2.21).
3. After choosing a file the Instructor clicks on the open button or cancel button to upload a file or to cancel respectively.
4. The system shows a prompt message upload successful after the file uploaded.

**Use case Diagram:**

![Upload codeword set file ](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_upload%20codeword%20set%20file.PNG)


### Use Case 12: Upload students file by an instructor

**Goal:** Instructor would be able to upload student file.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. Instructor clicks on the choose file option after the student file creates(FR 2.12).
2. The system allows the Instructor to choose a file to upload(FR 2.9).
3. After choosing a file the Instructor clicks on the open button or cancel button to upload a file or to cancel respectively.
4. The system shows a prompt message upload successful after the file uploaded.

**Use case Diagram:**

![Instructor Upload student file](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_upload%20student%20file.PNG)

### Use Case 13: Editing a class by an instructor

**Goal:** An instructor can Modify a class.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. Instructor clicks on "Edit class" option(FR 2.12, 2.13, 2.14, 2.15).
2. The system shows a course name, course start/end survey links, and dates(FR 2.14).
3. The system will allow the instructor to add or delete the students, edit the course start/end survey links, and dates with a confirmation message from the system after changes are saved(FR 2.13, 2.15).

**Use case Diagram:**

![Instructor edit](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_Edit%20Class.PNG)



### Use Case 14: System randomly distributes a codeword to the students

**Goal:** Student will get a codeword randomly from a codeword set by the system.

**Primary Actor:** System, Student

**Scope:** System

**Level:** Primary function

**Action Sequence:**

1. The student login into the system and clicks on the "Get codeword" option(FR 1.3, 1.12).
2. Then the system will distribute a unique codeword randomly to the students(FR 2.20). 

**Use case Diagram:**

![Random Codeword distribution](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_Randomly%20distribute%20codeword.PNG)

### Use Case 15: Display codeword sets for an instructor

**Goal:** Instructor can able to see the codeword set.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. The instructor will clicks on the codeword set after logging into the system(FR 2.19).
2. Then the system will display the codeword setlists along with the codeword set name, a number of codewords in the set, Display, Edit and Freeze options(FR 2.19). 
3. The system will show all the codewords in the codeword set when the instructor clicks on display option.
4. It will not allow editing the codewords when the instructor clicks on freeze option. 

**Use case Diagram:**

![Display codeword set ](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_display%20codeword%20set.PNG)

### Use Case 16: Editing  codeword set by an instructor

**Goal:** Instructor can able to edit the codeword set.

**Primary Actor:** Instructor

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. The instructor will clicks on the edit codeword set after logging into the system(FR 2.5, 2.8).
2. Then the system will allow the instructor to add, edit and delete codeword set based on the codeword policy(FR 2.8). 

**Use case Diagram:**

![Instructor edit codeword set](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_Edit%20Codeword.PNG)

### Use Case 17: Student view for an instructor

**Goal:** Student view for an instructor

**Primary Actor:** Instructor

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. The instructor logs in into the system and clicks on the student dashboard option(FR 2.5, 2.17). 
2. The system shows a student view of the instructor(FR 2.17).

**Use case Diagram:**

![Student dashboard](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Instructor_Student%20Dashboard.PNG)

### Use Case 18: Instructor requests approval by an admin
 
**Goal:** Admin can approve individual to signup to the system with the role of Instructor.

**Primary Actor:** Admin

**Scope:** System

**Level:** Primary function

**Action Sequence:**

1. The instructor will signup into an application with details and by enabling the checkbox (Do you want to signup as an instructor)(FR 2.1).
2. Initially, all default registrations are considered as student registrations.
3. Only by enabling checkbox, Instructor registrations will fall into the approval pool of admin, with proper background check admin will approve the request of the instructor(FR 2.2, 3.3). 

**Use case Diagram:**

![AdminApproval.PNG](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/AdminApproval.PNG)

### Use Case 19: Admin deletes inactive users

**Goal:** Admin can able to modify classes/users(Instructor and Students).

**Primary Actor:** Admin

**Scope:** System

**Level:** Secondary function

**Action Sequence:**

1. Admin clicks on the "Manage profile" option after logging into the system(FR 3.4).
2. The system allows the admin to remove/delete the profiles which are inactive for a long time(FR 3.4, 3.8).

**Use case Diagram:**

![Admin_manageProfile.PNG](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Admin_manageProfile.PNG)

### Use Case 20: Admin Permissions

**Goal:** Admin cannot create/modify/delete classes/codewordsets/students

**Primary Actor:** Admin

**Scope:** System

**Level:** Secondary function

**Action Sequence:**
1.  Admin login to the system(FR 3.1, 3.5).
2.  The system will not allow the admin to create/modify/delete a class(FR 3.7).
3.  The system will not allow the admin to create/modify/delete a codeword sets/codewords(FR 3.6).

**Use case Diagram:**

![Admin_permission.PNG](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Usecases/Modified%20Usecases/Admin_permission.PNG)