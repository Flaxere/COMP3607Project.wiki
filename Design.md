***
# This page includes the design patterns, class diagram and the SOLID inheritance of the project.
*** 

# Design 

### Design Patterns

* Facade was used in this design so as to delegate the file processing and grading functionality without showing to the client too much of the internal functionality being shown to the user. Creating a single point of entry for the application's major functionality (accepting and extracting zip files, grading files based on predetermined criteria, and producing feedback for the grades in the form of a pdf) was also a major aspect of why we chose this design pattern.

* Factory Pattern provided a means for the us to generate different test criteria for use by the grading functionality. The tests would all implement the "Test.java" interface for the sake of making the creation of future test types easier. This pattern helped with improving the scalability and extensibility of the project because of its nature in allowing future developers the option to extend components with new grading criteria.

### Class Diagram
![TempestClassDiagram](https://github.com/user-attachments/assets/c2e24af5-8697-46d6-ac19-5e22459c8cd1)
### SOLID Adherence

### Java Docs API documentation
https://mark1lessey.github.io/apidocs/

