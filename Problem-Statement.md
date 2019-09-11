### Problem Statement

This system or project is about generating a code word for the student for a particular course in which the student register. Initially, code words are given to the students in a paper and asked to enter the code word at the initial survey and also asked them to email themselves. So, the student can retrieve the code word by finding an email at the end survey. Where there are some issues for the client with this approach such as

* There is a chance of duplication in codewords as we are generating codewords randomly
* There is no guarantee for the client that every student had received the code word
* The client doesn't have an idea that the code word is distributing randomly
* Will the students able to retrieve email at the end survey
* If there are 80 codewords and those are distributed to the students. If there are more than the 80 students the client faced a problem with insufficient code words

**Main problems with the existing system**
 
* It does not an admin role who determines who is an instructor and who is a student
* There are problems with the file formatting for reading. There are some of the code words which are similar to each other and the codewords must be vague
* The client wants the good User Interface which was not tested completely in the current system
* The current system is not verifying the mail and cannot be able to send the notification to the mail to reset the password
* It does not maintain the password policy which is the main issue for the security. Depending on the roles the security of the password should be high(i.e., Admin > Teacher > Student)