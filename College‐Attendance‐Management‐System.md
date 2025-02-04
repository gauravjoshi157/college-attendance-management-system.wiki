# TrackTally: Attendance Tracker & Management System

**TrackTally** is a comprehensive attendance management system designed to track the attendance of both faculty and students in a college. This system helps in managing attendance records, ensuring faculty and students meet the required attendance thresholds. The system also facilitates important decisions like salary deductions for faculty based on their attendance and determining students' eligibility to sit for exams.

### **Key Features:**

- **Registration & Login**: New users can register, and the system checks whether a user is new or existing.
- **Role-based Login**: Users can choose their role as a student or faculty, allowing customized functions based on their profile.
- **Attendance Tracking**: Efficiently track and store attendance data for both students and faculty.
- **Salary Deduction Calculation**: For faculty members, the system calculates salary deductions if the attendance is below a certain percentage.
- **Exam Eligibility**: For students, the system checks their attendance percentage and determines eligibility for exams.
- **Data Persistence**: User details and attendance records are stored in JSON files, making the system data-driven and easy to maintain.

### **Outcome**:

- **Efficient Attendance Management** – Automates attendance tracking, reducing manual effort and errors.
- **Data-Driven Decision Making** – Provides insights into attendance trends for faculty and students.
- **Improved Transparency** – Ensures clear and fair policies for faculty salary deductions and student exam eligibility.
- **Scalability** – Designed to accommodate future enhancements like reporting, notifications, or integration with a web interface.
- **User-Friendly System** – Simple role-based login and intuitive functionality for students and faculty.
- **Reliable Data Storage** – Uses JSON for structured, persistent storage of attendance and user records.
- **Accountability Enforcement** – Encourages better attendance habits by enforcing eligibility and deduction policies.
- **Concepts Learned** – Gained hands-on experience with variables, constants, data types, functions, conditional statements, file handling, and input validation.

### ***Note: This is not final outlet. It can be change in future, if the corrections needed.***

**Feel Free to check the progress of the project on my Github**:https://github.com/gauravjoshi157/college-attendance-management-system

## **TrackTally: Attendance Tracker & Management System - Detailed Task Breakdown**

### **Phase 1: Setup & Introduction (Basic Structure)**

- [ ]  1. **Define Constants for Roles and Labels**
- **Concepts**: Variables, Constants
- **Why**: Use constants to define roles like `STUDENT` and `FACULTY`. Avoid hardcoding labels for better readability and flexibility.
- **Alternatives**:
    - **Using variables** instead of constants for flexibility if you need the labels to change dynamically. However, constants are preferable for fixed labels like `STUDENT` and `FACULTY`.
- **Best Practices**:
    - Use **UPPERCASE_NAMES** for constants.
    - Store constants in a **separate module** if they are used in multiple files.
- [ ]  2. **Create a Basic Menu for Role Selection (Student/Faculty)**
- **Concepts**: Input/Output, Conditional Statements
- **Why**: Gather input from the user and use conditional statements to control which part of the system to execute based on the user’s role.
- **Alternatives**:
    - You could use **dictionaries** or **lists** to represent options and then get the corresponding action. However, the use of simple conditional statements (`if-else`) is more readable and intuitive for beginners.
- **Best Practices**:
    - Validate user input to prevent crashes.
    - Display a **clear menu** and guide users on available options.
    - Use functions to keep the menu logic separate.
- [ ]  3. **Create a JSON File to Store User Data**
- **Concepts**: File Handling, Data Types
- **Why**: Use JSON to store persistent data. This allows the system to remember user details (like student/faculty and attendance) across multiple uses.
- **Alternatives**:
    - **SQLite Database**: If the project grows, consider using a small database like SQLite to manage data more efficiently.
    - **Text Files**: You could use simple text files instead of JSON, but JSON is more structured and easier to handle for more complex data.
- **Best Practices**:
    - Handle **file read/write errors** using `try-except`.
    - Store JSON files in a dedicated **data folder**.
    - Use indentation (`indent=4`) for readability.

### **Phase 2: Registration & User Management**

- [ ]  4. **Allow User Registration if Not Already Registered**
- **Concepts**: Conditional Statements, Input/Output
- **Why**: Check if the user exists in the JSON file. If not, ask for their details (name, role) and register them.
- **Alternatives**:
    - **Dictionary**: Instead of checking in JSON, you could keep a dictionary in memory to handle user registration during the session. However, this would not persist data across multiple runs of the program.
- **Best Practices**:
    - Use **case-insensitive comparisons** for usernames.
    - Provide **feedback** if the user is already registered.
- [ ]  5. **Store User Information in JSON**
- **Concepts**: Dictionaries, File Handling
- **Why**: Use dictionaries to store each user’s details (e.g., name, role) and save it into the JSON file for later use.
- **Alternatives**:
    - **Pickle**: You could use the **pickle module** to store data, but JSON is more human-readable and easier to debug.
- **Best Practices**:
    - Open files in **append mode** to prevent overwriting data.
    - Store **timestamps** for user registration.
- [ ]  6. **Display User Information on First Login**
- **Concepts**: Input/Output, File Handling
- **Why**: After successful registration, show the user their details and let them know they are successfully registered.
- **Alternatives**:
    - You could also save this information in a **session variable** if building a web app, but for a console-based app, storing in JSON is the best option.
- **Best Practices**:
    - Format output for clarity using `print(f"...")`.
    - Allow users to confirm details before proceeding.

---

### **Phase 3: Attendance Management (Core System)**

- [ ]  7. **Create a Function to Mark Attendance**
- **Concepts**: Functions, Lists, Input/Output
- **Why**: Modularize your code by using functions to mark attendance. Collect the data (e.g., date, status) from the user and store it.
- **Alternatives**:
    - Instead of a function, you could mark attendance inline. However, functions allow for reusability, which is especially important when the project expands.
- **Best Practices**:
    - Use **default values** for date (`today’s date`).
    - Ensure users can **correct mistakes** before final submission.
- [ ]  8. **Track and Display Attendance for a User**
- **Concepts**: Functions, Loops, Lists
- **Why**: Loop through the attendance data (stored in a list or dictionary) to display a summary of past attendance.
- **Alternatives**:
    - Use a **dictionary** or **pandas DataFrame** instead of lists if you plan on handling more complex data later on. Lists are fine for simpler data but may become cumbersome as data grows.
- **Best Practices**:
    - Allow **filtering by date range**.
    - Use **color coding** (`✔️ / ❌`) for better visualization.
- [ ]  9. **Calculate Attendance Percentage for Students**
- **Concepts**: Operators, Functions
- **Why**: Use basic arithmetic operators to calculate the attendance percentage based on the total days and days attended.
- **Alternatives**:
    - Use **pandas** for more complex data manipulation, but for simplicity and learning purposes, basic operators will work well.
- **Best Practices**:
    - Prevent **division by zero**.
    - Store percentages with **two decimal places** for clarity.
- [ ]  10. **Create a Function to Update Attendance in JSON**
- **Concepts**: File Handling, Functions
- **Why**: After each attendance marking, update the JSON file so that the attendance data is saved.
- **Alternatives**:
    - If you use a **database** like SQLite, you would store attendance in a table and update it there instead of updating a JSON file. For a smaller project, JSON suffices.
- **Best Practices**:
    - Maintain **backup copies** of JSON data.
    - Optimize **file read/write operations** to prevent data loss.

---

### **Phase 4: Conditional Logic for Eligibility & Salary Management**

- [ ]  11. **Check if Student is Eligible to Sit for Exam**
- **Concepts**: Conditional Statements, Functions
- **Why**: Implement conditions to check if the student’s attendance meets the required threshold (e.g., 75% or more).
- **Alternatives**:
    - You could use **multiple thresholds** for different departments or types of exams, in which case you'd use a **configuration file** for managing these rules.
- **Best Practices**:
    - Use **configurable thresholds** instead of hardcoded values.
- [ ]  12. **Check Faculty’s Salary Deduction Based on Attendance**
- **Concepts**: Functions, Conditional Statements
- **Why**: Similarly, check the faculty's attendance and deduct salary if their attendance is below a certain threshold.
- **Alternatives**:
    - Instead of using percentages, you could work with **time-based deductions**, where each absence leads to a specific monetary deduction.
- **Best Practices**:
    - Allow **adjustable deduction rules**.
- [ ]  13. **Handle Role-Specific Logic (Faculty vs Student)**
- **Concepts**: Conditional Statements
- **Why**: Use conditional statements to execute different logic based on the user’s role (either student or faculty). Students will have exam eligibility, while faculty will have salary deductions.
- **Alternatives**:
    - If the roles expand, consider using **classes** to represent students and faculty objects, which would make this logic cleaner and more extensible.
- **Best Practices**:
    - Use **OOP (Classes)** to separate logic for roles.

---

### **Phase 5: Reporting and Data Visualization**

- [ ]  14. **Generate Report for Students with Low Attendance**
- **Concepts**: Loops, Conditional Statements
- **Why**: Loop through students' attendance data and generate a report listing students with low attendance.
- **Alternatives**:
    - Use **pandas** for data manipulation if the data becomes large and complex. For small data, looping through the list is sufficient.
- **Best Practices**:
    - Save reports as **CSV files** for analysis.
- [ ]  15. **Generate Salary Deduction Report for Faculty**
- **Concepts**: Loops, Conditional Statements
- **Why**: Generate a similar report for faculty, listing those who need salary deductions due to poor attendance.
- **Alternatives**:
    - If faculty details grow, use **pandas DataFrames** to handle and sort faculty data efficiently.
- **Best Practices**:
    - Allow users to **export reports**.
- [ ]  16. **Create a Comprehensive Report for All Users**
- **Concepts**: Loops, Dictionaries
- **Why**: Display a detailed report that includes each user's name, attendance percentage, and whether they are eligible for exams or salary deductions.
- **Alternatives**:
    - You could output the report to a **CSV file** or **Excel file** if you need further analysis.
- **Best Practices**:
    - Use **tabular formatting** for readability.

---

### **Phase 6: Enhancing User Experience (Additional Features)**

- [ ]  17. **Allow Users to Select Multiple Actions (View/Update Attendance)**
- **Concepts**: Input/Output, Loops, Conditional Statements
- **Why**: After login, give the user a menu of options to choose from (mark attendance, view report, exit, etc.). Loop through actions until the user chooses to exit.
- **Alternatives**:
    - You could implement a **graphical user interface (GUI)** using a library like **Tkinter** if you want a more interactive approach.
- **Best Practices**:
    - Implement a **back option** in menus.
- [ ]  18. **Handle Invalid Inputs (Error Handling)**
- **Concepts**: Error Handling (`try-except`), Input/Output
- **Why**: Ensure that your program doesn’t crash due to invalid inputs. Handle errors like non-numeric attendance input.
- **Alternatives**:
    - You could implement more **complex validation** using regular expressions (regex) if you need stricter input formats.
- **Best Practices**:
    - Validate inputs using **regular expressions**.
- [ ]  19. **Allow Users to Exit or Continue After Operations**
- **Concepts**: Loops, Input/Output
- **Why**: After each operation, allow the user to continue with another task or exit the program.
- **Alternatives**:
    - Implementing a **graphical interface** with buttons for tasks could also allow users to choose actions, but a text-based menu is simpler for a beginner.
- **Best Practices**:
    - Implement a **confirmation step** before exit.

---

### **Phase 7: Code Optimization & Final Touches**

- [ ]  20. **Refactor Code for Reusability and Readability**
- **Concepts**: Functions, Best Practices
- **Why**: Refactor repetitive code into functions for better code organization, reusability, and readability.
- **Alternatives**:
    - You could use **object-oriented programming (OOP)** to refactor the code into classes and objects, which is a more advanced approach.
- **Best Practices**:
    - Use **modular functions** for repetitive code.
- [ ]  21. **Add Comments and Documentation for Clarity**
- **Concepts**: Best Practices
- **Why**: Proper commenting and documentation make your code easier to understand, maintain, and collaborate on.
- **Alternatives**:
    - **Docstrings** can be used in place of comments for documenting functions, especially when they are complex.
- **Best Practices**:
    - Use **docstrings** for function documentation.
- [ ]  22. **Test the System with Edge Cases**
- **Concepts**: Testing, Edge Cases
- **Why**: Test with edge cases like very low attendance, invalid data, or empty fields to ensure the program handles them gracefully.
- **Alternatives**:
    - You could use a **unit testing framework** like **unittest** or **pytest** for more automated testing.
- **Best Practices**:
    - Write **unit tests** using `unittest` or `pytest`.