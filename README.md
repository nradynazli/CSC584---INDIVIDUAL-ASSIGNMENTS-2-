# CSC584 - Individual Assignment 2: Student Profile Management System

A web-based Student Profile Management System built using **Java Servlets**, **JSP**, **JDBC**, and **Apache Derby (Java DB)** following the **Model-View-Controller (MVC)** architectural pattern.

## Student Information
* **Name:** Nur Adrianna Binti Azli Sham
* **Student ID:** 2026117341
* **Group / Class:** CS230-4C
* **Course:** CSC584 - Enterprise Programming

## Features (CRUD Operations)
* **Create:** Register a new student profile via a responsive HTML form (`index.html`) and store it in Java DB.
* **Read (View & Search):** View all registered student profiles in a structured directory (`viewProfiles.jsp`) and filter records dynamically by **Student ID** or **Name**.
* **Update:** Edit existing student details (`editProfile.jsp`) with pre-populated fields.
* **Delete:** Remove student records from the database with confirmation.

## Technologies Used
* **IDE:** NetBeans IDE 8.2
* **JDK:** Java SE 8 (JDK 1.8)
* **Application Server:** GlassFish Server 4.1.1
* **Database:** Apache Derby (Java DB)
* **Frontend:** HTML5, CSS3, JSP (JSTL / EL)

## Application Screenshots / Output
### 1. Student Profile Registration Form (`index.html`)
<img width="278" height="322" alt="Screenshot 2026-12-03 051657" src="https://github.com/user-attachments/assets/f6d809ee-3109-4192-81d9-17c0cb97c3d0" />

### 2. Profile Submission Confirmation (`profile.jsp`)
<img width="280" height="248" alt="Screenshot 2026-12-03 051713" src="https://github.com/user-attachments/assets/51ed7c1a-7b9b-4838-bc4c-de6145d9eafd" />

### 3. Student Profiles Directory & Search (`viewProfiles.jsp`)
<img width="428" height="215" alt="Screenshot 2026-12-03 054022" src="https://github.com/user-attachments/assets/5347df97-ed7a-42f2-a075-10e24e7f14cd" />
<img width="434" height="157" alt="Screenshot 2026-12-03 054312" src="https://github.com/user-attachments/assets/edd763a7-4d54-47cb-bd09-7ed04f7afbb7" />

### 4. Edit Student Profile (`editProfile.jsp`)
<img width="267" height="317" alt="Screenshot 2026-12-03 054411" src="https://github.com/user-attachments/assets/62f4bc77-1216-4c35-83ae-a2923b52b9bb" />
<img width="437" height="289" alt="Screenshot 2026-12-03 054427" src="https://github.com/user-attachments/assets/c8bf4cbf-f185-42ca-8565-8c3e62b0bbe1" />

### 5. Delete Student Profile (`viewProfiles.jsp`)
<img width="440" height="317" alt="Screenshot 2026-12-03 054545" src="https://github.com/user-attachments/assets/ee1ca588-60b6-4844-9ffd-47c689043a54" />
<img width="440" height="296" alt="Screenshot 2026-12-03 054600" src="https://github.com/user-attachments/assets/8225ac88-329e-4502-8011-29cc01fe6492" />

## Project Architecture (MVC)
```text
CSC584_IndividualAssignment_2/
├── src/java/com/profile/
│   ├── controller/
│   │   └── ProfileServlet.java      # Handles HTTP GET & POST requests (CRUD logic)
│   ├── model/
│   │   └── ProfileBean.java         # JavaBean representing the Profile entity
│   └── util/
│       └── DBConnection.java        # Manages JDBC connection to StudentProfilesDB
├── web/
│   ├── index.html                   # Student registration form
│   ├── profile.jsp                  # Confirmation view after profile creation
│   ├── viewProfiles.jsp             # Directory listing all profiles + Search bar
│   ├── editProfile.jsp              # Form for updating an existing profile
│   └── style.css                    # Custom stylesheet
├── database.sql                     # SQL script to create the Profile table
└── README.md                        # Project documentation
