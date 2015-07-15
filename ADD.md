# Objective
Class Master is an application that aims to help students more accurately communicate to teachers in what specific subjects they need assistance, making use of school-provided iPads to fulfill the task.

# Audience
This application will be tailored specifically for teachers and students alike. The education level of the students should be from the sixth grade to the twelfth. The application will be used during normal school days, and only the teacher will be able to use it after-hours. 

# Experience
The user will enter the application, and be presented with a login screen. This will allow them to login, and proceed to a list of classes. The teacher can select to administer a class, enroll students, and more. The student can sign in to classes, and interact with any assignments the teacher has posted.

# Technical

## External Services
This application will make use of the Parse API.

## Screens
This application will be tab bar based, and on both teacher and student side have a login screen. The teacher's view will display a list of classes and perhaps a schedule. The student's view will display their classes.

## View/View Controllers/Classes

## Data Models
User:
- Teacher
- Student
- Administrator

Class:
- Students
- Current Assignments
- Teacher
- Period
- Subject
- Room Number

Examination:
- Subject
- Choices

Question:
- Subject
- Answer
- Pointer to Next Question

# MVP Milestones
Week Three:
- Complete framework of user interface in a storyboard.
- Add placeholder methods and functions to the source code files.
- Integrate Parse.

Week Four
- Integrate Parse login.
- Complete teacher class in Parse and in the application.
- Polish the user interface and write documentation.

Week Five
- Complete student class in Parse and in the application.
- Integrate basic peer-to-peer client-side networking into the application.
- Continue to write documentation.

Week Six
- Finish networking and communication, including teachers, students, and their roles on the network.
- Polish the user interface.
- Clean code.

Week Seven
- Finish the user interface.
- Be fully aware of compatibility constraints.
- Create icons.

Week Eight
- Submit to iTunes Connect.
- Contact schools.
- Figure out a business plan.