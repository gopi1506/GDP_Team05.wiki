#### **Summary of the data needs to be stored:**

We are going to store the data related to Admin, Admin Log, Instructor, Instructor Log, Student, Student Log, Course. The list of fields are as following:

* **Admin:** Admin EmailId, Admin Password.
* **Admin Log:** Admin Id, Admin EmailId, Admin Date of Login, Admin Time of Login.
* **Instructor:** Instructor EmailId, Instructor Password.
* **Instructor Log:** Instructor Id, Instructor EmailId, Instructor Date of Login, Instructor Time of Login.
* **Student:** Student EmailId, Student Password, Student CourseName, Acknowledged Codeword, Survey Status.
* **Student Log:** Student Id, Student EmailId, Student Date of Login, Student Time of Login. 
* **Course:** Course Id, Course Name, Codeword set, Course Start Date, Course End Date, Course Start Survey Link, Course End Survey Link, Course Status. 

#### **Database:**
We are planning to use a relational database like Mysql.

#### **ER diagram:**
![DatamanagementPlan.PNG](https://github.com/HarshithaChettyRagava/GDP1_Team1/blob/master/Documentation/Er%20Diagram/DatamanagementPlan.PNG)

#### **Initial plans to secure your data, including access restriction:**
* Admin access will be restricted using a strong username and password.
* Admin password will be encrypted.
* Student and Instructor information will be stored in database securely.
* Student and Instructor password will be encrypted and stored in the database.

#### **Information that specific roles cannot see:**
* Instructor cannot see the codewords assigned to the students.
* Instructor cannot see whether a student has seen his/her codeword or not.
* Admin cannot see the classes when an instructor creates them.
* Student cannot see a codeword set.
* Student cannot see other students who are enrolled in the same course.
* Student cannot see his/her instructor.
* Student cannot see other student codewords.
* Instructor cannot see other instructors.
