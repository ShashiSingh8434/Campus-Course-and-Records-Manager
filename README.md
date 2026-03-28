# Campus Course & Records Manager (CCRM)

## 1. Project Overview 📖
The Campus Course & Records Manager (CCRM) is a console-based Java application designed for an educational institute to manage its core academic records. It provides functionalities for student management, course administration, enrollment, grading, and data persistence through file operations.

This project is built using Java SE and demonstrates a wide range of core Java principles, including Object-Oriented Programming (OOP), modern file I/O with NIO.2, the Streams and Date/Time APIs, and fundamental design patterns.

How to Run
Prerequisites:

Java Development Kit (JDK) 17 or later.
An IDE like Eclipse or IntelliJ IDEA (optional, for development).
Git for cloning the repository.
Clone the Repository:

Bash
git clone https://github.com/ShashiSingh8434/Campus-Course-and-Records-Manager

Compile and Run from Command Line:

Navigate to the src directory.

Compile all .java files:

Bash

javac -d ../bin module-info.java edu/ccrm1/Main.java edu/ccrm/cli/*.java edu/ccrm/config/*.java edu/ccrm/domain/*.java edu/ccrm/io/*.java edu/ccrm/service/*.java

Run the application:

Bash
java -p ../bin -m ccrm/edu.ccrm1.Main

## 2. Installation & Setup (Windows) 🛠️
#### 2.1. JDK Installation
Download the JDK installer for Windows from the official Oracle website or an alternative like Adoptium.

Run the installer and follow the on-screen instructions.

Set the JAVA_HOME environment variable to point to your JDK installation directory (e.g., C:\Program Files\Java\jdk-17).

Add the JDK's bin directory to the system's Path variable (e.g., %JAVA_HOME%\bin).

Verify the installation by opening a Command Prompt and running java -version.

### 2.2. Eclipse IDE Setup
Download and run the Eclipse Installer.
Choose "Eclipse IDE for Java Developers".
Launch Eclipse and choose a workspace directory.
Create a new Java Project via File -> New -> Java Project.
Name your project (e.g., CCRM_Project) and ensure the correct JRE is selected.
Create packages by right-clicking the src folder and selecting New -> Package.
Create classes within those packages.
To run the application, right-click the Main.java file and select Run As -> Java Application.

Of course. Here is the "Project Features to Code Mapping" section presented as a descriptive list with headings instead of a table.

## 3. Project Features to Code Mapping 🗺️
This section maps the required technical concepts to their implementation in the source code.

###Code Organization
Packages: The entire project is organized into a clear package structure as required. This includes 

edu.ccrm.domain for data models, edu.ccrm.service for business logic, and edu.ccrm.cli for the user interface, demonstrating modular design.

### Object-Oriented Programming (OOP)

Inheritance: The Student.java and Instructor.java classes demonstrate inheritance by extending the abstract Person.java class.

Abstraction: The concept is shown through the abstract class Person, which defines a common structure and abstract methods that subclasses must implement.

Encapsulation: All domain classes (like Student and Course) use private fields with public getters and setters to protect the data.

Polymorphism: This is demonstrated when a common Person reference can point to either a Student or Instructor object, and calling a method like getProfileDetails() invokes the correct version from the subclass.

### Design Patterns

Singleton Pattern: The AppConfig.java class is implemented as a Singleton to ensure only one instance exists for managing application-wide settings.

Builder Pattern: The Course.java class uses a static nested Builder for constructing complex course objects in a readable, step-by-step manner.

### Exception Handling

Custom Exceptions: The project includes custom checked exceptions like MaxCreditLimitExceededException.java to handle specific business rule violations.

Standard Handling: try-catch-finally blocks are used in the MainMenu.java class for robust input handling, and throws clauses are used in service methods to propagate checked exceptions.

### Modern Java APIs

Lambdas & Streams API: The CourseService.java class heavily uses lambda expressions and the Stream API for searching and filtering course data efficiently.

NIO.2 (File I/O): All file operations in ImportExportService.java and BackupService.java use the modern java.nio.file package, including Path and Files for robust I/O.

Date/Time API: The new java.time API is used for handling timestamps, such as the registrationDate in Student.java and for creating timestamped backup folders in BackupService.java.

### Core Language Features

Enums with Fields: Grade.java and Semester.java are implemented as enums with private fields and constructors to represent a fixed set of constants with associated data.

Recursion: The BackupService.java class contains a recursive method, calculateDirectorySize(Path path), to demonstrate a recursive algorithm for traversing a directory tree.

Interfaces: The project demonstrates the use of an interface, such as Searchable<T>, which can be implemented by service classes to define a contract for search functionality.