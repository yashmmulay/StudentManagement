# Student Management System

A full-stack Student Management System built using **Spring Boot, JPA, MySQL, and HTML/CSS/JavaScript**.

This project allows users to:
- Add students
- View all students
- Update student details
- Delete students

---

## Tech Stack

- **Backend:** Spring Boot, Spring Data JPA
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Tools:** IntelliJ IDEA, Apidog

---

## Features

- RESTful APIs
- Full CRUD operations
- UI based interaction
- JSON-based communication

---

## 📂 Project Structure
```
StudentManagement
┣ src/main/java
┃ ┣ controller
┃ ┣ entity
┃ ┣ repository
┣ src/main/resources
┃ ┣ static (Frontend)
┃ ┣ application.properties
┣ README.md
```
---

## API Endpoints

| Method | Endpoint                 | Description            |
|--------|--------------------------|------------------------|
| GET    | /students                | Get all students       |
| GET    | /students/{rollNo}       | Get student by roll no |
| POST   | /student/add             | Add new student        |
| PUT    | /student/update/{rollNo} | Update student         |
| DELETE | /student/delete/{rollNo} | Delete student         |

---

## API Testing (Apidog)

Screenshots below show working APIs tested using Postman.

---

## Screenshots

### Front-end
![Front-end](screenshots/front_end.png)

### Add Student API
![Add Student](screenshots/add_student.png)

### Get All Students API
![Get Students](screenshots/get_students.png)

### Update Student API
![Update Student](screenshots/update_student.png)

### Delete Student API
![Delete Student](screenshots/delete_student.png)

---

## How to Run the Project

1. Clone the repository  
   git clone https://github.com/yashmmulay/StudentManagement.git

2. Configure MySQL in `application.properties`
3. Run Spring Boot application
4. Open browser: `http://localhost:8080`

---

## Author

**Yash Mulay**  
Second Year Engineering Student  
