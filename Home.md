# Introduction 
Welcome to the Jura Tempest Foundation's Github Wiki!

### Team Members
* Mark Lessey 
* Ché Salazar
* Jared DeFour
* Kenwyn Simon
* Alindo Goberdhan
* Jonathon Williams

### Scope 
The scope of the Tempest Foundation’s project is to satisfy the criterion of accepting a zip file which contains all received submissions, and perform tests on the acquired files. The application will begin by reading all Java files contained within a student submission simultaneously, with the use of multi-threading. The program will continue by performing Compilation tasks which determine whether or not the assignment files can compile. After which, our application will analyze the classes, including all methods and variables and associate each with a given mark based on the assignment criteria. Upon program completion, several PDF reports will be generated in the Submissions folder, under the student’s ID number. Finally, a separate report will be generated to view System Overhead for each Test Evaluation of our project.

### Purpose
This project brings a solution to making the process of grading multiple assignment submissions more streamlined, reducing the amount of manual grading which can harbor human error or cause delays in students' feedback all while using minimal processing power by the device.

# Analysis

## Requirements

### Functional Requirements

* Users are allowed to upload zipped files containing java files that are extracted and processed for type validation.

* Users are granted an automatically generated feedback form with graded methods, accessors, constructors, etc.


### Non-Functional Requirements

* Boost program performance by maximizing CPU performance.

* The application would ensure reliability in that no loss of data would occur during generation of feedback.

## Use Cases 

* **Success**

> A student or teacher first adds all of the java files needed into a zipped folder. They then upload this folder into the grader where it is checked to see if there are files inside of it. If there are java files, they are traversed and ran against the criteria listed for the content inside each class file. The grader checks to see how many of these criterion are met and assigns grades for each one. The grader then creates a PDF file containing all the feedback gained and displays it to the user.

* **Failure**

> A student or teacher first adds all of the java files needed into a zipped folder and uploads to the grader. If the grader does not receive the correct file types, it would not continue any further.


### Target Students *

# Design 

### Design Patterns

* Facade was used in this design so as to delegate the file processing and grading functionality without showing to the client too much of the internal functionality being shown to the user. Creating a single point of entry for the application's major functionality (accepting and extracting zip files, grading files based on predetermined criteria, and producing feedback for the grades in the form of a pdf) was also a major aspect of why we chose this design pattern.

* Factory Pattern provided a means for the us to generate different test criteria for use by the grading functionality. The tests would all implement the "Test.java" interface for the sake of making the creation of future test types easier. This pattern helped with improving the scalability and extensibility of the project because of its nature in allowing future developers the option to extend components with new grading criteria.

### Class Diagram

### SOLID Adherence

# Implementation

### Instructions

     How to run/Requirements for running

# Testing and Evaluation

### Test Cases and Suites 

### {Demo Video Link}