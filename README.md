# 1. Project Title
Study Planner – Task Management System

## 2. Project Description

A Java-based console application designed to help students organize academic tasks, manage deadlines, prioritize schoolwork, and monitor their progress. It provides a centralized platform for managing assignments, examinations, projects, and class schedules through a simple command-line interface (CLI).

The application features a dashboard, task management, task filtering, calendar and schedule management, and local file storage. It also demonstrates the practical application of Object-Oriented Programming (OOP) concepts in developing an academic productivity tool.

## 3. Problem Being Addressed

Students often struggle to manage multiple academic responsibilities, overlapping deadlines, and different task priorities. Without an organized planning system, they may overlook important activities or have difficulty tracking their progress.

Study Planner – Task Management System addresses these challenges by providing a lightweight, offline application that allows users to organize academic tasks, monitor deadlines, and manage their schedules in one place. It aims to promote better time management, organization, and productivity.

## 4. Project Objectives

General Objective
To develop a Java-based application that helps students organize academic tasks, manage deadlines, and track their progress.

Specific Objective
- Add and manage academic tasks.
- Set task deadlines and priority levels.
- View and filter pending and completed tasks.
- Mark tasks as completed or delete them.
- Display task statistics and completion progress through a dashboard.
- Manage class schedules and upcoming academic deadlines.
- Save and load task and schedule data using local files.
- Apply appropriate Java and Object-Oriented Programming concepts.


## 5. Target Users

| Target Users | Purpose |
| --- | --- |
| College Students | Manage assignments, examinations, projects, class schedules, and deadlines. |
| Senior High School Students | Organize schoolwork, set priorities, and track academic progress. |
| Teachers and Professors | Organize teaching-related tasks, deadlines, and academic responsibilities. |


## 6. Main Features

| Feature | Description |
| --- | --- |
| Dashboard | Displays pending, overdue, and completed tasks, a progress bar, priority tasks, today's schedule, and navigation options. |
| To-Do List and Task Management | Allows users to add, view, complete, and delete tasks with a course code, task type, deadline, and priority. |
| Dynamic Deadline Tagging | Identifies task urgency using tags such as `[OVERDUE]`, `[TODAY]`, `[SOON]`, and `[UPCOMING]`. |
| Task Filtering | Filters tasks by priority (High, Medium, or Low) or status (Pending or Done). |
| Calendar and Schedule Management | Allows users to manage class schedules by day, time, and subject, and view today's classes and upcoming deadlines. |
| Data Saving and Loading | Stores tasks in `tasks.txt` and schedules in `calendar.txt` for retrieval when the application is reopened. |
| Input Validation and Error Handling | Handles invalid menu selections, task IDs, and file-related errors to help prevent unexpected program termination. |

## 7. Technologies Used

| Technology | Purpose |
| --- | --- |
| Java (JDK 8 or higher) | Primary programming language. |
| Object-Oriented Programming (OOP) | Organizes the application into reusable and maintainable classes. |
| Java Collections (List) | Stores and manages task records dynamically. |
| Java Date and Time API | Processes deadlines and determines task urgency. |
| Java I/O (BufferedReader and PrintWriter) | Handles local file saving and loading. |
| Command-Line Interface (CLI) | Provides a text-based interface with formatted menus and progress indicators. |
| Git and GitHub | Supports version control, collaboration, and project documentation. |

## 8. Team Members and Roles

**Team Name:** Quadraplets  
**Team Number:** Group 8  
**Section:** BSIT-2108

| Team Member | Role | Responsibilities |
| --- | --- | --- |
| Aurelio, Anika Ava K. | Project Leader | Coordinates tasks, monitors deadlines, communicates with the instructor, and facilitates team meetings. |
| Catral, Ian Dave G. | System Designer | Develops system requirements, class designs, UML diagrams, and the overall application structure. |
| Hernandez, Denise Charelle D. | Documentation and Testing | Maintains the README, testing documentation, and screenshots, and assists in checking application functionality. |
| Villegas, Nemesio P. | Programming Lead | Coordinates the implementation of Java classes, methods, and OOP features. |


## 9. OOP Concepts Demonstrated

| Concept | Application in the System |
| --- | --- |
| Classes and Objects | Separate classes represent tasks, schedules, menus, dashboards, and file management. Objects represent individual records and system components. |
| Methods | Methods perform operations such as adding tasks, calculating days remaining, marking tasks as completed, deleting tasks, and saving or loading data. |
| Encapsulation | Private attributes in classes such as `Task` and `CalendarItem` are accessed through controlled methods, including getters and status setters. |
| Inheritance | The abstract `Task` class serves as a parent class for specialized task types such as `Exam`, `Assignment`, and `Project`. |
| Polymorphism | Task subclasses override `getTaskType()` to provide their respective task types while being managed through the common `Task` type. |
| Abstraction | The abstract `Task` class and management classes such as `ManageTask` and `ManageCalendar` separate internal implementation details from the user interface. |
| Exception Handling | Uses `try-catch` blocks to handle invalid input and file-related errors. |
| Arrays and Data Handling | Uses dynamic lists to store, retrieve, filter, and update task and schedule records. |

## 10. Instructions for Running the Program

### Prerequisites

- Java Development Kit (JDK 8 or higher)
- Command Prompt, PowerShell, or another terminal
- Git (optional, for cloning the repository)

### Step 1: Clone the Repository

```bash
git clone https://github.com/nemooov/2108_Group8_Final_Project.git
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 2: Navigate to the Source Folder

```bash
cd 2108_Group8_Final_Project/src
```

### Step 3: Compile the Java Files

```bash
javac studyplanner/*.java
```

### Step 4: Run the Application

```bash
java studyplanner.Main
```

### Step 5: Use the Application

- View task statistics and today's schedule on the dashboard.
- Open the To-Do List to add, view, complete, or delete tasks.
- Filter tasks according to priority or completion status.
- Open the calendar to manage class schedules and view deadlines.
- Exit the application using the available menu option.

## 11. Sample Screenshots

<!-- Insert the actual application screenshots below before final submission. -->

### Dashboard View

*Main menu showing task stats.*

<img width="617" height="303" alt="00d61a06-cc2f-438b-a53a-77bc5a186347" src="https://github.com/user-attachments/assets/48c19566-69cc-4552-826d-9c4e28f984f8" />


### To-Do List and Task Management

*Add a Task*

<img width="583" height="328" alt="ed4299c8-4efd-45ff-a674-059b68d77209" src="https://github.com/user-attachments/assets/6fdcd931-af8e-4b91-9d00-a62904fdab31" />

*Mark as Done*

<img width="592" height="606" alt="16ada063-1828-4731-a1f0-3e3c77891d38" src="https://github.com/user-attachments/assets/ffc6fbee-62c2-4aea-9642-f32e1bdf5ea3" />

*Delete a Task*

<img width="536" height="673" alt="09692029-1131-429d-899f-9564a35f9232" src="https://github.com/user-attachments/assets/a0b96660-b48c-49d1-8b8e-64ba142cc735" />


### Task Filtering

<img width="542" height="582" alt="cd3c2204-292e-4bca-9fb5-bed887ca2e47" src="https://github.com/user-attachments/assets/71241cb4-6151-45d4-ae14-4e947a6c67d2" />
<img width="542" height="582" alt="cd3c2204-292e-4bca-9fb5-bed887ca2e47" src="https://github.com/user-attachments/assets/7ab25481-2749-4763-a3a5-1946b22e8924" />


### Calendar and Schedule Management

*Empty Schedule View*

<img width="611" height="346" alt="0e532ad5-6c1e-4c40-b753-f5b691c61812" src="https://github.com/user-attachments/assets/1141583c-6203-4e32-aa08-af769a20a1ee" />

*Add a Schedule*

<img width="486" height="657" alt="7ced26d4-eacf-4419-9de7-45c051bc8975" src="https://github.com/user-attachments/assets/d77479ed-c901-4c03-92a5-56dd3447a75f" />

*Delete a Schedule*

<img width="477" height="636" alt="0c6e56fe-0c1b-488c-bbf7-e7a5c50a916c" src="https://github.com/user-attachments/assets/076b5732-44ec-4ce1-be61-a114a0a9aad5" />



## 12. Known Limitations

- **Console-Based Interface:** The application does not provide a graphical user interface (GUI) or web-based frontend.
- **Local Data Persistence:** Data is stored in local text files instead of an external database or cloud server.
- **Single-User Environment:** The application supports one local user session at a time and does not provide user authentication, role management, or cloud synchronization.
- **No Automated Notifications:** The application does not send push notifications, SMS, or email reminders. Task urgency is displayed within the console.


## 13. Future Improvements

- Develop a graphical user interface using Java Swing or JavaFX.
- Integrate a database such as SQLite or MySQL for structured data storage.
- Implement user authentication and separate personal task lists.
- Add automated deadline reminders and notifications.
- Introduce cloud synchronization for accessing tasks across multiple devices.


## 14. Project Contributors

| Name | GitHub Profile |
| --- | --- |
| Aurelio, Anika Ava K. | [anikaavaa](https://github.com/anikaavaa) |
| Catral, Ian Dave G. | [yanyaaannnn](https://github.com/yanyaaannnn) |
| Hernandez, Denise Charelle D. | [denise012](https://github.com/denise012) |
| Villegas, Nemesio P. | [nemooov](https://github.com/nemooov) |

---

Developed by **Group 8 – Quadraplets** in partial fulfillment of the requirements for **OOP 101 – Object-Oriented Programming**.

