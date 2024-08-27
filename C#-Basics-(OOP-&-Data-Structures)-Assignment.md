### 1.2 C# Basics (OOP & Data Structures)

#### Assignments

##### 1. OOP Assignment

**Objective:** Develop a small application that demonstrates the principles of Object-Oriented Programming (OOP) in C#.

**Instructions:**

1. **Create a Console Application:**
   - Develop a `Library Management System` where you can manage books and users.

2. **Classes to Implement:**
   - `Book`: Properties include `Title`, `Author`, `ISBN`, `Genre`, and `IsAvailable`.
   - `User`: Properties include `Name`, `UserID`, `Email`, and `BorrowedBooks`.
   - `Library`: Contains a list of `Book` objects and methods to `AddBook`, `RemoveBook`, `BorrowBook`, and `ReturnBook`.

3. **OOP Principles to Demonstrate:**
   - **Encapsulation:** Use private fields and public properties to control access.
   - **Inheritance:** Create a `PremiumUser` class that inherits from `User` and has additional properties like `MembershipLevel`.
   - **Polymorphism:** Override methods in `PremiumUser` to allow borrowing more books than a regular user.
   - **Abstraction:** Create an `IUser` interface with methods like `BorrowBook` and `ReturnBook`.

4. **Additional Features:**
   - Implement a method to search books by title or author.
   - Ensure that books cannot be borrowed if they are not available.

5. **Submission Requirements:**
   - Submit the entire solution with well-commented code and a README file explaining how to run the application.

##### 2. Data Structure Assignment

**Objective:** Create a small application that uses different data structures to manage a collection of student records.

**Instructions:**

1. **Create a Console Application:**
   - Develop a `Student Record Management System`.

2. **Classes and Data Structures to Implement:**
   - `Student`: Properties include `StudentID`, `Name`, `Course`, and `Grades` (a list of integers).
   - **List:** Store a list of `Student` objects.
   - **Dictionary:** Use a dictionary to map `StudentID` to `Student` for quick lookups.
   - **Queue:** Implement a queue for a `HelpDesk` system where students wait in line for assistance.

3. **Functionality to Implement:**
   - Add, remove, and update student records using the list.
   - Search for a student by `StudentID` using the dictionary.
   - Simulate a help desk using the queue, where students can enter and leave the queue in a FIFO manner.
   - Calculate the average grade for each student and the overall class average.

4. **Additional Features:**
   - Implement a method to display the top 3 students based on their grades.
   - Handle scenarios where the queue is empty or full.

5. **Submission Requirements:**
   - Submit the solution with well-commented code and test cases for each method.

##### 3. File Management Assignment for JSON and XML

**Objective:** Develop a program that reads and writes student records in both JSON and XML formats.

**Instructions:**

1. **Create a Console Application:**
   - Develop a `Student File Management System`.

2. **Classes to Implement:**
   - `Student`: Properties include `StudentID`, `Name`, `Course`, and `Grades` (a list of integers).

3. **File Operations:**
   - **JSON Handling:**
     - Write a method to serialize a list of `Student` objects to a JSON file.
     - Write a method to deserialize the JSON file back into a list of `Student` objects.
   - **XML Handling:**
     - Write a method to serialize the list of `Student` objects to an XML file.
     - Write a method to deserialize the XML file back into a list of `Student` objects.

4. **Functionality to Implement:**
   - Add and remove student records.
   - Save and load records from both JSON and XML files.
   - Implement error handling for file read/write operations, ensuring that the application gracefully handles missing or corrupted files.

5. **Additional Features:**
   - Implement a menu system to choose between JSON and XML operations.
   - Allow the user to choose the file name for saving and loading.

6. **Submission Requirements:**
   - Submit the solution with well-commented code, sample JSON and XML files, and a README file explaining how to run the application and how to switch between JSON and XML operations.
