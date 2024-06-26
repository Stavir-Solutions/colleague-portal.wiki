Welcome to the colleague-portal wiki!


Contents

 **Folder Structure**
    .github
    backend
    frontend

    -**infrastructure**
**Key Files**
    .gitignore
    README.md
    SECURITY.md
    package.json
    stavir API.postman_collection.json

This wiki serves as a guide to help you navigate through the repository and understand the purpose of each folder and file.

Folder Structure

**.github**

This folder contains GitHub-specific configurations and workflows. It includes:

 **dependabot.yml**: Configuration file for Dependabot, a tool that helps keep your dependencies up to date.

** backend**

This folder contains the backend code for the Colleague Portal. It handles the server-side logic, APIs, and database interactions.
 Code related to the login functionality
absences.js
Handles the logic for managing employee absences.

app.js
Main application file, setting up the server and routing.

db.js
Database configuration and connection management.

docker-compose.yml
Defines services, networks, and volumes for Docker containers.

employee.js
Manages employee data and related operations.

hashGenerator.js
Generates hashed passwords for secure storage.

login.js
Manages user login functionality and authentication.

logout.js
Handles user logout functionality.

package-lock.json
Keeps track of the exact versions of dependencies installed, ensuring consistent installs across different environments.

parent.js
Contains logic for parent-related operations within the application.

timesheet.js
Manages timesheet data and operations.

tmsummary.js
Provides a summary of timesheet data.

tokenValidation.js
Validates tokens for secure API access.

 **frontend**

This folder contains the frontend code for the Colleague Portal. It includes the user interface components and client-side logic.

App.js is the routing file 

frontend/src/component

AbsenceData.css
CSS file for styling absence data components.

AbsenceData.js
JavaScript file for handling absence data logic and rendering  in managerview.

AddEmployee.css
CSS file for styling the add employee form.

AddEmployee.js
JavaScript file for handling the logic of adding a new employee in managerview.

AddTimesheet.css
CSS file for styling the add timesheet form.

AddTimesheet.js
JavaScript file for handling the logic of adding a new timesheet entry for employee and manager.

Constants.js
Contains constant values used throughout the frontend application contains url.

EditEmployee.css
CSS file for styling the edit employee form.

EditEmployee.js
JavaScript file for handling the logic of editing employee details in employeeview.

EditReportee.css
CSS file for styling the edit reportee form.

EditReportee.js
JavaScript file for handling the logic of editing reportee details in managerview.

EmployeeList.css
CSS file for styling the employee list view.

EmployeeList.js
JavaScript file for rendering and managing the employee list in managerview.

EmployeeView.css
CSS file for styling the detailed employee view.

EmployeeView.js
Component that displays detailed information about an employee, including their profile, leaves timesheet entries.

Login.js
Component that handles user authentication, providing a form for users to enter their credentials and log in.

Login.css
Stylesheet that defines the layout and appearance of the login form and its elements.

ManagerView.js
Component that presents management functionalities, including employee data,leave.

ManagerView.css
Stylesheet that defines the visual design and layout for the ManagerView component.

MyData.js
Component that displays and manages personal user data, allowing users to view and update their information.

MyData.css
Stylesheet that defines the layout and appearance of the MyData component and its elements.

MyTimesheet.js
Component that manages and displays the timesheet entries for a user, allowing them to log and view their work hours

MyTimesheet.css
Stylesheet that defines the layout and appearance of the MyTimesheet component.

ReporteeAbsence.js: 
Component that displays  absence information of reportees, allowing managers to view and manage their team's leaves.

ReporteeAbsence.css: 
Stylesheet defining the visual design and layout for the ReporteeAbsence component.

ReporteeData.js:
 Component that presents detailed data and information about reportees
.
ReporteeTimesheet.js: 
Component that displays timesheet entries of reportees, enabling managers to monitor their team's work hours and productivity.

ReporteeTimesheet.css: S
tylesheet defining the visual appearance and layout for the ReporteeTimesheet component.

** infrastructure**

This folder contains infrastructure-related code, including scripts for setting up and managing cloud resources.

- **EC2 & RDS**: Lambda code for managing EC2 instances and RDS databases.

Key Files

**.gitignore**

This file specifies which files and directories should be ignored by Git. It helps keep the repository clean by excluding unnecessary files from version control.

**README.md**

This file provides an overview of the project, including how to set it up and use it. It is the first point of contact for anyone visiting the repository.

**SECURITY.md**

This file outlines the security policies and guidelines for the project. It includes information on how to report vulnerabilities and security best practices.

** package.json**

This file contains metadata about the project and its dependencies. It is used by npm (Node Package Manager) to install and manage packages.

**stavir API.postman_collection.json**

This file is a Postman collection that includes pre-configured API requests for testing and interacting with the backend API.



