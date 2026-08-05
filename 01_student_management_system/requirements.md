# Requirements Gathering & Analysis

## Project Title

**Student Management System Database**

---

# 1. Introduction

The Student Management System is a relational database project designed to efficiently manage student information, course details, and enrollment records. The project demonstrates the application of database design principles, including requirements analysis, conceptual modeling, logical database design, normalization, and SQL implementation.

Although the current project focuses on database design and SQL, the database architecture is intended to support future integration with web applications, mobile applications, REST APIs, and educational analytics platforms.

---

# 2. Problem Statement

While modern educational institutions have largely adopted digital Student Management Systems, many existing solutions continue to face challenges such as fragmented data, inefficient administrative workflows, limited interoperability with third-party educational platforms, and difficulties in maintaining accurate and consistent student records. These challenges can reduce operational efficiency and limit the ability to generate meaningful academic insights.

This project focuses on designing a normalized relational database for a Student Management System that provides a reliable foundation for managing students, courses, and enrollments. The database is designed to maintain data integrity, reduce redundancy, enforce relationships through constraints, and support efficient data retrieval using SQL.

Although this project currently focuses on database design and implementation, the database architecture is intended to be scalable and extensible for future integration with web and mobile applications, REST APIs, analytics platforms, and other educational technologies.

---

# 3. Project Objectives

The primary objectives of this project are to:

* Design a well-structured relational database.
* Store student, course, and enrollment information efficiently.
* Minimize data redundancy through normalization.
* Maintain data integrity using primary keys, foreign keys, and constraints.
* Support efficient SQL queries for retrieving and analyzing data.
* Build a scalable database foundation for future system development.

---

# 4. Stakeholders

The primary stakeholders of the system include:

| Stakeholder               | Responsibilities                                                       |
| ------------------------- | ---------------------------------------------------------------------- |
| System Administrator      | Manage students, courses, and enrollments                              |
| Academic Staff            | Register students, manage courses, update grades, and generate reports |
| Students (Future Version) | View enrolled courses, academic records, and grades                    |

---

# 5. Functional Requirements

The system shall provide the following functionalities:

## Student Management

* Add new student records.
* Update student information.
* Delete student records.
* View student details.

## Course Management

* Create new courses.
* Update course information.
* Remove existing courses.
* View available courses.

## Enrollment Management

* Enroll students in courses.
* Remove course enrollments.
* Record and update student grades.
* View enrollment history.

## Reporting

* Display all students.
* Display all courses.
* Display students enrolled in each course.
* Count students enrolled in each course.
* Retrieve student academic information using SQL queries.

---

# 6. Non-Functional Requirements

The system should satisfy the following quality requirements:

* Maintain data consistency and integrity.
* Ensure each record has a unique identifier.
* Reduce data redundancy through normalization.
* Support efficient query execution.
* Be scalable for future enhancements.
* Be maintainable and easy to extend.

---

# 7. Business Rules

The database shall follow these business rules:

1. Every student must have a unique Student ID.
2. Every course must have a unique Course ID.
3. A student may enroll in multiple courses.
4. A course may have multiple students.
5. Each enrollment record belongs to exactly one student and one course.
6. A student cannot be enrolled in the same course more than once.
7. A grade can only be assigned to an existing enrollment.

---

# 8. Data Requirements

The system needs to store information about:

### Student

* Student ID
* Full Name
* Email Address
* Phone Number
* Date of Birth

### Course

* Course ID
* Course Name
* Credit Value

### Enrollment

* Enrollment ID
* Student ID
* Course ID
* Enrollment Date
* Grade

---

# 9. Project Scope

## Included

* Database requirements analysis
* ER modeling
* Relational schema design
* Database normalization
* SQL table creation (DDL)
* Data manipulation (DML)
* Sample data
* SQL queries
* Database documentation

## Future Enhancements

* User authentication
* Role-based access control
* REST API integration
* Web application
* Mobile application
* Student dashboard
* Teacher dashboard
* Real-time analytics and reporting
* Third-party educational platform integration

---

# 10. Expected Outcome

The expected outcome of this project is a well-designed, normalized relational database that demonstrates fundamental database design principles while providing a scalable foundation for future software development. The project will serve as part of a database portfolio showcasing practical experience in database analysis, design, and SQL implementation.
