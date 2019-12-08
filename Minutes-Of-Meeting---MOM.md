**Navigation Links**

[MOM 01](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---01)

[MOM 02](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---02)

[MOM 03](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---03)

[MOM 04](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---04)

[MOM 05](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---05)

[MOM 06](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---06)

[MOM 07](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---07)

[MOM 08](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---08)

[MOM 09](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#minutes-of-meeting---09)

[Pre-Thanksgiving MOM](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#pre-thanksgiving-client-meeting)

[Post-Thanksgiving MOM 01](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#post-thanksgiving-client-meeting-01)

[Post-Thanksgiving MOM 02](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#post-thanksgiving-client-meeting-02)

[Post-Thanksgiving MOM 03](https://github.com/gopi1506/GDP_Team05/wiki/Minutes-Of-Meeting---MOM#post-thanksgiving-client-meeting-03)


### Minutes Of Meeting - 01

**Date:** 6/13/2019   

**Time:** 10:15 am

**Attendees:**
*	Charles Hoot 
*	Nathan Eloe
*	Gopi Amara
*	Vinay Linginedi
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:**
*	Recommend design strategy to the board
*	Security policy and limitations of a code word, password 
*	Discuss the client’s unsatisfactory things in the previous project
*	User roles and their responsibilities in this application

**Points to be noted:**

Index|Question|Answer |Discussed content |
--|--|--|--|
1|What are the limitations of Codeword?| <ul><li> Minimum length of 5</li><li>Can be in any case</li><li>Whole code word should be in same case</li></ul>|Code word limitations|
2| What is the security policy for login password?| <ul><li>Minimum length of 8 characters</li><li>Can use special characters and number for additional security</li><li>For testing the application small passwords are fine but for actual usage strong are necessary</li></ul>|Required password policy|
3| What is your requirement for login functionality?| <ul><li>Not supposed to use SID for user identification. Can use any professional email Id.</li><li>First page of the application should be login page user should do any action in application only after successful login</li></ul>| Client negotiation in login functionality|
4| Which all roles can approve students?| One can register as a student as default access. If he/she wants teachers role access the approval process will be taken care of by the administrator. Also, admin should have access to kill accounts/kill approvals| Approvals for user roles|
5| Should code words needs to be dictionary words?| Not necessarily it can any recognizable English words| Standards of code word|

Index|Assigned tasks| Action items| Due dates|
--|--|--|--|
1| Collection of code words| Team needs to collect around 200 codewords without repeating and without having similarities among the collection| 06/17/2019|
2| Collection of registered students and teacher emails Id’s| Team needs to collect all the registered email Id’s of a student to maintain that as reference data.|NA|
3| Test cases| Team will create test cases for all where there is a scope that application can go wrong|NA|

**Meeting end time:** 12:00 pm

--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 02

**Date:** 6/20/2019   

**Meeting start Time:** 10:30 am

**Attendees:**
*	Charles Hoot 
*	Nathan Eloe
*	Gopi Amara
*	Vinay Linginedi
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:** To discuss the proposed prototypes and note client views

**Meeting Notes/Discussion:**
**Points discussed with the whole class**

* More clarification on instructor activities
   * The instructor should have student privileges.
   * The Instructor can edit the codeword set until the certain point of time and then freeze it.
   * The instructor can delete a codeword set but should not delete built-in codeword set.
* Client clarified admin roles.
   * Only one admin for a system.
   * The admin can create optional codeword set if viewable.
   * The admin can delete instructor from the list.
   * The admin can delete courses.
   * The admin should not delete students.
   * The admin should not create classes.
* Survey link in the dashboard codeword should be copyable.
* Codeword should not be editable only allow to copy.
* Students and the instructor can able to view the completed and current courses.
* Don't make the student click for the codeword for the second time for the same course.
* Database should not be complicated but fast and scalable.
* Codewords don't have an expiration date.
* Recommended type of file upload should be a CSV file which can be created and maintained easily.
* Try testing the application on a large scale group of people rather than small scale group.

**Our group discussion with the client**

* The prototypes of the projects.
* All important contents on the web page should be on the left side of the screen.
* Client has a concern about the responsive design in the iPhone 7s.
* Instructor can be a student and instructor as well.
* Admin should verify instructor.
* Admin does not need to check and verify a student.


**Questions to client**

* How instructor should register? \
**Ans:** There should be a checkbox in the registration page for an instructor.

* How the instructor should be verified? \
**Ans:** The admin must have a list of the instructor so he/she can approve. 

* How an admin will delete an inactive instructor? \
**Ans:** If an instructor does not log in for a long time like more than 5 years. The admin can delete his/her accounts. This can be done by using the login timestamp log. 

* Do admin has to register? \
**Ans:** No. There is no need for an admin to register but admin can log in using his/her credentials.
 
* What data model should be used? \
**Ans:** Client said, "I am not database guy, I don't care." :D 

* Codeword set can be reusable? \
**Ans:** Yes, other instructors can use these codeword sets. Where these code words can be used for another course also. 

**Meeting end time:** 12:45 pm

--------------------------------------------------------------------------------------------------------------------------


### Minutes Of Meeting - 03

**Date:** 6/27/2019   

**Time:** 10:15 am

**Attendees:**
*	Charles Hoot 
*	Nathan Eloe
*	Gopi Amara
*	Vinay Linginedi
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:** To discuss the proposed prototypes and note client views

**Client's feedback on UI sketches:**

* No need to add about us on the main page instead could be a link.
* Student/Instructor must verify the email Id sent to their registered email address.
* Reset password using verifying link via email.
* Client does not want to use security questions to reset the password.
* Client wants to use an app on mobile to view the existing classes.
* Clients wants to use mobile mainly to edit a class/codeword. Also, for adding a student.
* He wants to check statistics whether the class has picked codewords or not.
* He doesn't want to create a codeword set or a class in mobile. He thinks this will be a stupid idea. 
* A user should be able to request for instructor access when he has already registered as a student.
* Instructor shall assign the codeword set while creating a class. 
* Instructor cannot change the codeword set once it got assigned to a course.
* Instructor should be given appropriate warnings while creating a class.
* Statistics about the codewords picked up by the students should display on the instructor's home page.
* Displaying course start/end survey link status on the instructor home page is recommended.
* Create a class/codeword set pages should be deleted. Instead can add a create class/codeword set button in displaying classes/codeword sets pages.
* Client wants to check how a course can be edited which was not available during UI sketches presentation. Later, it has been updated right after the client meeting.
* Client also wants to see how codewords will be displayed and edited which was not available during UI sketches presentation. 

     

**Questions asked by the client:** 

**Q1.** What are the things you got to know when you did Usability testing on the existing prototype?\
**Ans:** We answered that the existing prototypes don't have an admin role and also they never mentioned any hints on how to create a student/codeword set file in an excel.

**Q2.** Can an instructor send codeword set to another instructor using an email?\
**Ans:** We said to the client that we never think about it. So, our team will discuss this requirement and try to add if possible.

**Q3.** Can a user request for instructor access when he already registered as a student?\
**Ans:** The existing UI Sketches don't have this functionality but we will add this functionality in our UI sketches.


**Questions asked by the group:**

**Q1.** Can admin delete and create classes?\
**Ans:** No, Admin role should be simple like accepting and rejecting instructor requests.

**Q2.** How student email will be verified?\
**Ans:** Student/Instructor must verify the email Id sent to their registered email address.

**Q3.** How to show the Instructor navigation bar on the mobile?\
**Ans:** Client said, "Don't worry about that, I only want to do few things when operating on mobile such as edit a class/codeword and add a student".

**Q4.** Both Course start/end survey links cannot be available at a time because students try to take two surveys at a time. So, How to display course survey links in this situation?\
**Ans:** Make one appropriate link available and another one as 'Not available Yet'.


**Hard and soft rules by the client for a codeword:**

**Hard rules:**
* Can I have a duplicate of a codeword? No
* Should we allow spaces in the codeword? No
* Min length 
  *  3 characters in a codeword may be acceptable.
  *  4 characters will be fine.
  *  5 is good
* Max length - never mind - longer is probably okay. 
  * The client is not against adding a special symbol and number if the developer is able to convince the client then it's fine.

**Soft Rules:**
* They should not have a minimum of 3 characters in common. 
* Prefix should not be the same. But sometimes it may be considered.
* Snake and Snail is a bad combination but okay for Dr.Hoot.
* Snail and email sounds similar and not recommended. 
* Brake and break is a dangerous combination. 

**Meeting end time:** 12:45 pm

--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 04

**Date:** 8/22/2019   

**Time:** 2:00 pm

**Attendees:** 

*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:** To get the client's feedback on UI sketches.


* Add user name on the registration page.
* Add more than one student at a time.
* Let the user know why is the codeword set not valid.
* No option for an instructor on the Registration page.
* Delete more than one student at a time.
* Instructor should get a warning sign when the number of codewords is too close to the number of students.
* No need for excel file on create codeword set page.
* Add button for a reset password link.


**Meeting end time:** 02:30 pm

--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 05

**Date:** 08/27/2019   

**Time:** 2:00 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Krishna Amara
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:**
*	To get the client acceptance.

Client reviewed the functional requirements hard copy and provided suggestions:

1. Need to group the functional requirements according to the module.
2. Need to add a functional requirement of all the 3 dashboards(Admin, Instructor, and Students) must be good the 6S display.
3. Need to present a correct definition for similar words.
4. Need to add a functional requirement as the course name must be unique.
5. Need to add a functional requirement as the start date must be before the end date.
6. Codeword sets created by the admin must be visible to every instructor.
7. Codeword set created by the instructor must be visible to that particular instructor.
8. Dashboard UI for Student, Admin, and Instructor should be good.
9. Single student mail ID should be accepted per student.
10. Each codeword must contain a minimum of three characters and should be meaningful.
11. The application must allow a student to get/view his/her codeword.
12. All the codewords must be either be uppercase or lowercase.

**Meeting end time:** 2:35 PM
--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 06

**Date:** 8/30/2019   

**Time:** 12:00 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:** get the client view on changes

**Notes:** 

1. Student dashboard must look good.
2. Be specific about the text format.
3. Codewords set name must be unique.
4. set the codewords limit.
5. Admin will have the capability to create a codeword set.
6. Be specific about the dictionary.
7. Tell whether u can change the course title.
8. The system should allow the student to navigate to the course start and end survey link after being clicked.


**Meeting end time:** 12:45 PM
--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 07

**Date:** 09/05/2019   

**Time:** 02:35 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harshitha Ragava
*	Harika Naidu
*	Zaiba Ali 

**Agenda:** To get the client view on changes specified by client in the previous meeting.

**Notes:** 

1. Need to provide the complete details(like Name, Email, Password) that the user need to provide for the system while registering.
2. The client requested to combine the reset password upon request functional requirement in the registration functional requirement.
3. Need to remove the reset password link to user registered email functional requirement which is same as the reset password link upon request.
4. Need to change the functional requirement of the start and end survey links navigation only if they are available.
5. While instructor creating a class the system shall allow providing mandatory details as the unique course name, uploading students roster file and the frozen codeword set file.
6. The system SHALL allow the instructor to create a class in which he may provide optional details such as course start and end default dates, course start, and end survey link functional requirement must be after the 3.1 functional requirement.
7. Need to be specific about the user editing the codeword set until a certain point(until the codeword set is frozen).
8. While grouping the functional requirement the hard and soft rules functional requirements need to be after the codeword set functional requirements.
9. The client requested not to use any API for the list of the codewords that need to be allowed for the instructor and admin while creating the codeword sets.
10. The system shall allow all the codewords to lower case.
11. The system SHALL automatically delete the inactive users in the background who are for a longer period of time (Need to provide for what time period).

**Meeting end time:** 3:25 PM
--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 08

**Date:** 09/18/2019   

**Time:** 12:05 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harika Naidu

**Agenda:** To get the client view on instructor dashboard.

**Notes:**
Client reviewed the instructor dashboard and asked to change the following changes:
1.  Need to change the CSS styling for all dashboards(background color).
2. No signifiers on text boxes.
3. The error messages in a login page to be better when logging into the site fails.
4. Should display frequently used functions first.
5. Date picker must go away once the selection of start and end dates of the course are done.
6. After the student's file is selected the system should display the count of the students in that file.
7. The start and end dates of the courses should be displayed in a particular course tab for the user.
8. Hover on the course tabs needs to inform the instructor that he/she can edit or delete a course.

**Meeting end time:** 12:25 PM
--------------------------------------------------------------------------------------------------------------------------

### Minutes Of Meeting - 09

**Date:** 10/01/2019   

**Time:** 02:45 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harika Naidu

**Agenda:** To get the client's view on Signup, instructor all kinds of dashboards.

**Notes:**
Client reviewed signup, login, and  instructor dashboards of all kind and asked to change the following changes:
1. The signup button on the bottom of the login page must be visible to the user and the user shall not scroll to see it.
2. After any invalid field filling on the signup page, the system should validate the invalid fields at the same time.
3. The course name should be unique and meaningful and contain a section number, semester.
4. The codewordset name should be unique from the other.
5. Individual student records should be edited/deleted on the course detailed view.
6. Need better popup windows for Login, Signup, course/codewordset added, and deletion of course/codeworset.
7. Need to show how students have acknowledged the course out of total number of students on the course dashboard.
8. The client was happy with the bootstrap-4 and the colors used for the styling also liked the mini card view to display important information on every dashboard in the application.


**Meeting end time:** 03:00 PM
--------------------------------------------------------------------------------------------------------------------------

### Pre-Thanksgiving Client Meeting

**Date:** 11/19/2019   

**Time:** 02:55 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harika Naidu

**Agenda:** To get the client's review on overall instructor and basic admin functionalities.

**Notes:**
Client has verified basic functionalities of instructor dashboard thru deployed link submitted and suggested the below changes:
1. Course name and section name of these both course name should be unique and section is not a mandatory field.
2. File format that used for assigning students to course should be mentioned for the user.
3. Display number of hard rules and soft rules violations happened after uploading the codeword sets.
4. Word corrections while displaying minimum length violations.
5. Individual student records should be edited/deleted on the course detailed view.
6. Make some separation on clickable(action) buttons from information tabs.

Suggested to work on critical action flows for making more user friendly:

1) Creation of course by instructor.
2) Add students to the course.
3) Add codeword set to course.
4) Assign codewords to students.

**Meeting end time:** 03:45 PM
--------------------------------------------------------------------------------------------------------------------------

### Post-Thanksgiving Client Meeting 01

**Date:** 12/04/2019   

**Time:** 02:11 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harika Naidu

**Agenda:** To get the client's feedback on core functionality.

**Notes:**
Client has verified core functionality of our application and suggested the below changes:
1. Signup page should retain the values in the fileds if the sign up gets failed because of any field invalid value.
2. Username should be appeared as email in login page.
3. Sign up and login window should be fit to the screen size.
4. File format should be specified before while uploading the file/ hints.
5. Passwords should be encrypted in database.
6. Soft rules page should be persistat untill the user wants to stay.
7. Add student/codewords to course/codewords.
8. Email verification for signup and forgot password.

**Meeting end time:** 03:00 PM

--------------------------------------------------------------------------------------------------------------------------

### Post-Thanksgiving Client Meeting 02

**Date:** 12/05/2019   

**Time:** 12:15 PM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harika Naidu

**Agenda:** To get the client's feedback on core functionality an UI changes.

**Notes:**
Client has verified core functionality of our application and suggested the below changes in UI and layout design:
1. Not to remove data in signup page if there is a problem in password.
2. Username should be appeared as email in login page.
3. Password should be encrypted in database (critical).
4. Acknowledge in course grid should be on top right after course name.
5. Button to delete codewords individually.
6. Make the prompt with in no.of students and codewords before choosing files.

**Meeting end time:** 12:50 PM
--------------------------------------------------------------------------------------------------------------------------

### Post-Thanksgiving Client Meeting 03

**Date:** 12/06/2019   

**Time:** 11:15 AM

**Attendees:**
*	Charles Hoot 
*	Gopi Amara
*	Vinay Linginedi
*	Harika Naidu

**Agenda:** To get the client's feedback on core functionality an UI changes.

**Notes:**
Client has satisfied with core functionality of our application and suggested the below changes in UI design:
1. Change logout UI.
2. Add student navigation to the previous page.
3. Warning for the codeword when the file format is wrong(mention one word per line) .
4. Provide hints for the next steps.
5. Soft rules report in tabular form.

**Meeting end time:** 11:25 AM