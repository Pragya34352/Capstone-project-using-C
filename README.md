# Capstone-project-using-C
Capstone project using c programming
Student Result and Grade Analysis System

Team Details

- Team Name: Code Crew
- Batch Number: 15
- Team Members:
  1. Pragya
  2. Priyadarsna
  3. Araina

1. Problem Statement

Managing student results manually can be time-consuming and may lead to calculation errors. This project aims to develop a C-based Student Result and Grade Analysis System that stores student details, calculates total marks and percentages, assigns grades, searches student records, and identifies the topper.

2. Objectives

- To simplify student result management.
- To calculate total marks and percentages automatically.
- To assign grades based on percentages.
- To search student records using roll numbers.
- To identify the student with the highest percentage.
- To implement fundamental C programming concepts.

3. Features of the Program

- Add student details.
- Store marks of five subjects.
- Calculate total marks out of 500.
- Calculate percentage and grade.
- Display all student records.
- Search students by roll number.
- Display the class topper.
- Menu-driven user interface.
- Array storage for up to 50 students.

4. Grading System

Percentage| Grade
90 and above| A
80 to below 90| B
70 to below 80| C
60 to below 70| D
50 to below 60| E
Below 50| F

5. Algorithm

1. Start the program.
2. Initialize the student count to zero.
3. Display the main menu.
4. Accept the user's choice.
5. If the choice is 1:
   - Enter the student's name and roll number.
   - Enter marks for five subjects.
   - Calculate total marks and percentage.
   - Assign a grade.
   - Store the student record.
6. If the choice is 2, display all student records.
7. If the choice is 3, search for a student using the roll number.
8. If the choice is 4, find and display the student with the highest percentage.
9. If the choice is 5, terminate the program.
10. Otherwise, repeat the menu.
11. Stop.

6. Pseudocode

START
Initialize student count = 0

DO
    Display Menu
    Input Choice

    IF Choice = 1
        Input Name and Roll Number
        Input Marks of 5 Subjects
        Calculate Total Marks
        Percentage = Total / 5.0
        Assign Grade
        Store Student Record
        Increase Student Count

    ELSE IF Choice = 2
        Display All Student Records

    ELSE IF Choice = 3
        Input Roll Number
        Search Student Record
        Display Result if Found

    ELSE IF Choice = 4
        Find Highest Percentage
        Display Topper if Records Exist

    END IF

WHILE Choice is not equal to 5

STOP

7. C Programming Concepts Used

- Structures
- Arrays
- Strings
- Variables and data types
- If-else statements
- For loops
- Do-while loop
- Arithmetic and relational operators
- Standard input and output functions
- Preprocessor directives
- Linear searching

8. Instructions to Compile and Execute

1. Install a C compiler such as GCC.

2. Save the source code as "main.c".

3. Open the terminal in the source code directory.

4. Compile the program using:
   
   gcc main.c -o result

5. Execute the program using:
   
   Windows:
   
   result.exe
   
   Linux/macOS:
   
   ./result

6. Select an option from the displayed menu.

9. Sample Test Cases

Test Case 1: Add Student

Input:

- Name: Student A
- Roll Number: 101
- Marks: 90, 85, 95, 80, 100

Expected Output:

- Total Marks: 450/500
- Percentage: 90.00
- Grade: A

Actual Output (as derived from the code):

Student Added!

When Display All is selected:

Name: Student A
Roll: 101
Total: 450/500
Percentage: 90.00
Grade: A

Test Case 2: Search Student

Input:

Enter Roll: 101

Expected Output: Student details are displayed.

Actual Output (as derived from the code):

Name: Student A
Percentage: 90.00
Grade: A

Test Case 3: Invalid Roll Number

Input:

Enter Roll: 999

Expected Output: Student not found.

Actual Output (as derived from the code):

Student Not Found!

Test Case 4: Display Topper

Input: Select option 4 after adding Student A.

Expected Output: Student A is displayed as the topper.

Actual Output (as derived from the code):

Topper: Student A
Percentage: 90.00

Test Case 5: Empty Student Records

Input: Select option 4 before adding any student.

Expected Output: No student records available.

Actual Output (as derived from the code):

No Students!

10. Limitations

- Student records are stored temporarily during program execution.
- Records are not saved permanently in a file.
- Input marks and storage capacity are not validated.

11. Future Scope

- Permanent storage using file handling.
- Update and delete student records.
- Input validation.
- Subject-wise performance analysis.
- Graphical user interface.

12. Conclusion

The Student Result and Grade Analysis System provides a simple and efficient way to manage student results. It automates marks calculation, grade assignment, student searching, and topper identification. This project demonstrates the practical application of fundamental C programming concepts in solving real-world problems.

Developed by Team Code Crew | Batch 15
