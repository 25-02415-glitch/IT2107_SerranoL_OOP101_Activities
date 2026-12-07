IT2107 OOP101 Project
# ELIF U KNOW
 
**Java Python-Quiz System | OOP 101**
 
A quiz system that checks the Python knowledge of IT students. Students take timed quizzes by topic and difficulty, see their score right away, and collect a badge for every perfect score. Instructors make their own quizzes and see how each student and the whole class is doing. Built using Java classes, inheritance, polymorphism, and file handling.
 
---
 
## 1. Overview
 
Many IT students find it hard to know how good they are in programming, so they do not know which topics to study. Instructors also find it hard to watch the progress of every student. Elif U Know brings quizzes, scores, attempt history, and class performance into one Java application. It is designed for students who want to test their Python skills, and for instructors who want to see where the class needs help.
 
The program opens as a pastel Swing window. The original text (console) version is still included.
 
---
 
## 2. Objectives and main features
 
- **Students:** sign up or log in, choose a quiz (All, Basic, Average, or Advanced), answer the questions against a timer, see right away if each answer is correct, and get a score with feedback. Students can also view their latest result, attempt history, and study tips, and they collect badges in their Profile.
- **Instructors:** log in, view the scores of every student, see the average of each quiz, see the topics where the class average is below 60%, create quizzes with an answer key, and view the problem sets.
- **Rules:**
  - Separate roles for Student and Instructor, with a role check at login.
  - Three login attempts, with a message showing the tries left.
  - Each quiz has a time limit, and the quiz ends by itself when the time is up.
  - A perfect score on a quiz gives the student that quiz's badge.
  - A score below 60% is suggested as a topic to review.
  - Scores and accounts are saved in text files, so they are still there after the program is closed.
 
---
 
## 3. OOP concepts demonstrated
 
| Concept | Application in Elif U Know |
|---|---|
| Classes and objects | `Student`, `Instructor`, `Quiz`, `Question`, `Result`, `DataSave`, and `TimeQuiz` are the blueprints. Objects are created for every account, quiz, question, and every quiz attempt (`Result`). |
| Methods | Tasks are written once and reused, such as `login()`, `takeQuiz()`, `computeScore()`, `getPercentage()`, `viewAttemptHistory()`, and `createQuiz()`. |
| Encapsulation | Fields such as `password`, `score`, and `attemptHistory` are `private` (many are also `final`). Other classes use getters like `getName()` and `getScore()`. |
| Abstraction | `User` is an abstract class with the abstract method `displayMenu()`. `TimeQuiz` hides how the timer works, and `DataSave` hides how files are read and written. |
| Inheritance | `Student` and `Instructor` extend `User`, reusing the user ID, name, username, password, `login()`, and `logout()`. |
| Polymorphism | `Student` and `Instructor` each override `displayMenu()`. After login, the program calls `displayMenu()` on the logged-in `User`, and the right menu opens for the role. |
| Exception handling | `try` and `catch` is used for wrong number input (`NumberFormatException` in `readNumber()`) and for file problems (`IOException` in `DataSave`). The login and Sign Up screens show messages for wrong or empty input. |
| Arrays and data handling | Each `Question` keeps its four choices in a `String[]`. The student's answers are kept in an `int[]`. `ArrayList` is used for users, quizzes, questions, and results. Scores and accounts are saved in `results.txt` and `users.txt`. |
 
---
 
# PROJECT SETUP
 
Folder structure, requirements, and run instructions
 
## 4. Project structure
 
```
Syntax_Error/
|-- Main.java            # Entry point: loads data, starts the GUI (or console with --console)
|-- QuizApp.java         # Swing GUI: login, Sign Up, student and instructor screens
|-- User.java            # Abstract base class (login, logout, displayMenu)
|-- Student.java         # Student behavior and attempt history
|-- Instructor.java      # Instructor behavior and quiz creation (console)
|-- Quiz.java            # A quiz: topic, difficulty, time limit, questions
|-- Question.java        # One multiple-choice question
|-- Result.java          # Score of one quiz attempt
|-- DataSave.java        # Saves and loads results.txt and users.txt
|-- TimeQuiz.java        # Time limit of a quiz
|-- results.txt          # Saved quiz attempts (created by the program)
|-- users.txt            # Saved accounts (created by the program)
|-- docs/                # UML diagram
|-- screenshots/         # Program output images
`-- README.md
```
 
**Data file formats**
 
`results.txt` (one line per attempt):
 
```
resultId|studentId|quizId|topic|difficulty|score|totalItems|attemptNumber|dateTaken
```
 
`users.txt` (one line per account):
 
```
Student|userId|name|username|password|studentId|section
Instructor|userId|name|username|password|instructorId|department
```
 
## 5. Requirements and technologies
 
- Java Development Kit: JDK 14 or later (the code uses the arrow form of `switch`). JDK 17 or 21 is recommended.
- A terminal or a Java IDE such as VS Code. No external libraries are required.
- Java standard APIs: Swing and AWT for the window, `java.io` for files, `java.time.LocalDate` for the date, and `javax.imageio` for images.
- No database or online service is required.
 
## 6. How to run the program
 
Open a terminal in the project folder, then compile and run:
 
```
javac *.java
java Main
```
 
To use the original text version instead:
 
```
java Main --console
```
 
In an IDE, run `Main.java` as the entry point. Run the program from the project folder, so that `results.txt` and `users.txt` are created and read in the same place.
 
When the program starts for the first time, it creates `users.txt` with these demo accounts:
 
| Demo role | Username / password |
|---|---|
| Instructor | Ms.agdon / admin123 |
| Student | cueto / pass123 |
| Student | noche / pass123 |
| Student | serrano / pass123 |
 
To try it: choose **I am a Student**, log in as `cueto`, open **Take a Quiz**, answer a quiz, and check **Latest Result**, **Attempt History**, **Study Tips**, and **Profile** (badges). Log out, choose **I am an Instructor**, and log in as `Ms.agdon` to see the scores, class performance, and common difficulties, and to create a quiz. New users can also use **Sign Up / Register** on the first screen.
 
---
 
# SYSTEM DESIGN
 
UML class diagram
 
## 7. UML class diagram
 
Final class diagram, based on the code:
 
```mermaid
classDiagram
    class User {
        <<abstract>>
        -String userId
        -String name
        -String username
        -String password
        -String role
        +login(String, String) boolean
        +logout() void
        +getRole() String
        +displayMenu() void
        +readNumber() int
    }
    class Student {
        -String studentId
        -String section
        -ArrayList~Result~ attemptHistory
        +selectDifficulty() Quiz
        +takeQuiz() void
        +recordAttempt() Result
        +viewResults() void
        +viewAttemptHistory() void
        +getStudyRecommendation() void
        +getPerfectResult(int) Result
    }
    class Instructor {
        -String department
        -ArrayList~Student~ students
        +viewStudentResults() void
        +viewClassPerformance() void
        +identifyCommonDifficulties() void
        +createQuiz() void
    }
    class Quiz {
        -int quizId
        -String topic
        -String difficultyLevel
        -int timeLimit
        -ArrayList~Question~ questions
        +addQuestion(Question) void
        +checkAnswer(int, int) boolean
        +computeScore(int[]) int
    }
    class Question {
        -String questionText
        -String[] choices
        -int correctAnswer
        +isCorrect(int) boolean
        +getCorrectAnswerText() String
    }
    class Result {
        -int resultId
        -String studentId
        -int quizId
        -int score
        -int totalItems
        -int attemptNumber
        -String dateTaken
        +getPercentage() double
        +getWeakTopics() String
        +compareAttempts(Result) String
        +toFileLine() String
    }
    class DataSave {
        -String fileName
        -ArrayList~Result~ results
        +saveData() void
        +loadData() void
        +saveUser(String, User) void
        +loadUsers(String) ArrayList
    }
    class TimeQuiz {
        -int timeLimit
        -int remainingTime
        -boolean timeUp
        +startTimer() void
        +stopTimer() void
        +getRemainingTime() int
        +checkTimeLimit() boolean
    }
    class QuizApp {
        Swing GUI
    }
 
    User <|-- Student
    User <|-- Instructor
    Instructor "1" --> "*" Student : monitors
    Student "1" --> "*" Result : attemptHistory
    Quiz "1" *-- "*" Question : contains
    Student ..> Quiz : takes
    Student ..> TimeQuiz : uses
    Result ..> Quiz : refers by quizId
    DataSave "1" o-- "*" Result : saves and loads
    DataSave ..> User : saves and loads accounts
    QuizApp ..> User : shows menus
    QuizApp ..> DataSave : uses
```
 
Student and Instructor inherit from User. DataSave saves and loads the results and the accounts. A Quiz contains many Questions, and a Result refers to a Student and a Quiz by their IDs. QuizApp is the Swing window that uses these classes, and Main starts it.
 
The planned design from the project proposal is in `docs/uml-elif-u-know.png`. Some names changed while the code was written.
 
![UML class diagram from the proposal](docs/uml-elif-u-know.png)
 
---
 
# PROJECT NOTES
 
Output example, limitations, and team information
 
## 8. Sample program output
 
**Window version**
 
First screen: choose Student, Instructor, or Sign Up.
 
![First screen](screenshots/first-screen.png)
 
Sign Up screen: create a new Student or Instructor account.
 
![Sign Up screen](screenshots/register.png)
 
Student home: the student's attempts, best score, and badges.
 
![Student home](screenshots/student-home.png)
 
Instructor dashboard: student scores, class performance, common difficulties, create a quiz, and problem sets.
 
![Instructor dashboard](screenshots/instructor-scores.png)
 
**Console version** (`java Main --console`)
 
```
=====================================
   ELIF U KNOW - Python Quiz System
=====================================
 
1. Login
2. Exit
Enter choice: 1
 
Username: cueto
Password: pass123
 
Welcome, Cueto, Kathleen Alexa A. (Student)!
 
===== STUDENT MENU =====
Name: Cueto, Kathleen Alexa A. | Section: 2107
1. Take a quiz
2. View latest result
3. View attempt history
4. Study recommendation
5. Logout
Enter choice:
```
 
## 9. Known limitations
 
- Scores and accounts are saved in plain text files. Passwords in `users.txt` are plain text and are not hashed.
- Quizzes created by the instructor are kept only while the program is running. They are not saved to a file. Only the scores of the students are saved.
- The sample quizzes are written in `Main.java` (`createSampleQuizzes()`).
- After the program restarts, all students are linked to one instructor only (the last instructor in `users.txt`).
- Questions are multiple choice with four choices, and a quiz can have 1 to 10 questions.
- The system covers Python quizzes only. It does not run or write code, has no online or mobile access, and is not connected to a school grading system.
- There are no messages or notifications.
 
## 10. Future improvements
 
- Save the quizzes created by instructors to a file.
- Hash the passwords and make the access checks stronger.
- Link students to instructors by class and section.
- Let instructors edit and delete quizzes.
- Add true or false and identification questions.
- Add points (XP) and more kinds of badges.
- Add a search for quizzes and topics.
- Make an online or mobile version.
 
## 11. Team members and contributors
 
**Team Syntax Error** | Team 13 | Section 2107 | OOP 101 | College of Informatics and Computing Sciences, Batangas State University, Alangilan Campus
 
| Name / username | Role and contribution |
|---|---|
| Cueto, Kathleen Alexa A. (@Kaialien) | Documentation (feature designer) and co-programmer (system feature planning). |
| Noche, Daniella D. (@ella465) | Co-programmer (code testing and debugging) and documentation (system description). |
| Serrano, Lovely P. (@25-02415-glitch) | Main programmer (code integration and testing) and documentation (program flow). |
 
**Instructor:** Ms. Fatima Marie P. Agdon
