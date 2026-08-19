
# 🏥 Clinic Appointment Booking System

> A Java + MySQL + JDBC application for managing patients, doctors, and clinic appointments.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-Database-blue?style=for-the-badge)

## 📌 Overview

The **Clinic Appointment Booking System** is a Java-based application that digitizes clinic operations by allowing administrators to manage patients, doctors, and appointments efficiently. It reduces manual paperwork, avoids scheduling conflicts, and stores records securely using MySQL.

## ✨ Features

- 👤 Add & manage patient records
- 🩺 Add doctor profiles and specializations
- 📅 Book clinic appointments
- 📋 View all appointments
- 📂 View registered patients
- 🏥 View available doctors
- 💾 MySQL database integration using JDBC

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Java | Core Programming |
| MySQL | Database |
| JDBC | Database Connectivity |
| IntelliJ / Eclipse | Development IDE |

## 📁 Project Structure

ClinicAppointmentBookingSystem/
├── src/
│ ├── dao/
│ ├── models/
│ ├── util/
│ └── Main.java
├── sql/
│ └── clinicdb_schema.sql
├── screenshots/
└── README.md

## 📸 Application Screenshots

### Add Patient
![Add Patient](screenshots/add-patient.png)

### Add Doctor
![Add Doctor](screenshots/add-doctor.png)

### Book Appointment
![Book Appointment](screenshots/book-appointment.png)

### View Appointments
![Appointments](screenshots/appointments.png)

### View Patients
![Patients](screenshots/patients.png)

### View Doctors
![Doctors](screenshots/doctors.png)

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/sidikagupta/Clinic-Appointment-Booking-System.git
```

2. Create the MySQL database using the SQL file inside the `sql` folder.

3. Update database credentials in `DBConnection.java`.

4. Run `Main.java`.

## 🎯 Future Improvements

- Email appointment reminders
- SMS notifications
- Online patient portal
- JavaFX/Spring Boot web version

## 👩‍💻 Developer

**Sidika Gupta**

B.Tech Information Technology

Java • MySQL • JDBC
