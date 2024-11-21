
***
# This page includes the section on analysis of the project code base including requirements, Use cases and Target users.
***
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


## Target Students *
