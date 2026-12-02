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

