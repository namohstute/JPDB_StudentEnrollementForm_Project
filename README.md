# Student Enrollment Form using JsonPowerDB

## Table of Contents
- [Description](#description)
- [Benefits of using JsonPowerDB](#benefits-of-using-jsonpowerdb)
- [Scope of Functionalities](#scope-of-functionalities)
- [Examples of Use](#examples-of-use)
- [Project Status](#project-status)
- [Release History](#release-history)
- [Sources](#sources)

---

## Description

A web-based **Student Enrollment Form** built with **HTML, Bootstrap, jQuery**, and **JsonPowerDB (JPDB)** as the backend database. This form allows users to enroll new students and update existing student records in real time using JsonPowerDB's REST API.

The form captures the following student details:
- Roll No (Primary Key)
- Full Name
- Class
- Birth Date
- Address
- Enrollment Date

When a Roll No is entered, the form automatically checks the database:
- If the student **does not exist** → the Save button is enabled to add a new record.
- If the student **already exists** → all fields are auto-filled and the Update button is enabled to modify the record.

---

## Benefits of using JsonPowerDB

JsonPowerDB is a real-time, high-performance, lightweight, and simple-to-use database that offers several advantages:

| Feature | Benefit |
|---|---|
| **Schema-free** | No need to define tables or columns in advance — just store JSON |
| **REST API based** | Works directly from frontend (HTML/JS) without any backend server |
| **Real-time data** | Instant read/write with no delays |
| **Multi-mode database** | Supports key-value, document, time-series, and more in one DB |
| **Minimal setup** | No installation required — just use a connection token and start querying |
| **Low learning curve** | Simple API functions like `createPUTRequest`, `createGET_BY_KEYRequest` make it beginner-friendly |
| **Free to use** | JsonPowerDB offers a free tier perfect for student and small-scale projects |
| **Inbuilt security** | Token-based authentication keeps data secure |

---

## Scope of Functionalities

- **Auto-check on Roll No** — As soon as the user tabs out of the Roll No field, the system checks the database automatically
- **Save** — Adds a new student record to JPDB if Roll No doesn't exist
- **Update** — Updates an existing student record identified by Roll No
- **Reset** — Clears all form fields and resets button states for a fresh entry
- **Validation** — Ensures no field is left empty before saving or updating
- **Smart button control** — Save/Update/Reset buttons are enabled/disabled contextually to prevent user errors

---

## Examples of Use

### Enrolling a New Student
1. Open `student.html` with Live Server
2. Enter a new Roll No (e.g., `101`) and press **Tab**
3. Since the Roll No doesn't exist, fields unlock and **Save** button activates
4. Fill in all details and click **Save**
5. A confirmation message appears: *"Student Saved Successfully!"*

### Updating an Existing Student
1. Enter an existing Roll No (e.g., `101`) and press **Tab**
2. All fields auto-fill with stored data and **Update** button activates
3. Modify any field and click **Update**
4. A confirmation message appears: *"Student Updated Successfully!"*

### Resetting the Form
- Click the **Reset** button at any time to clear all fields and return to the initial state

---

## Project Status

✅ **Completed** — Core functionalities (Save, Update, Reset, Auto-fill) are working.

Possible future enhancements:
- Add a **Delete** button to remove student records
- Add a **Search/View All** feature to list all enrolled students
- Add **pagination** for large datasets
- Improve UI with a more modern design framework (e.g., Bootstrap 5)

---

## Release History

| Version | Date | Description |
|---|---|---|
| v1.0 | 2026-04-26 | Initial release — Student Enrollment Form with Save, Update, Reset, and Auto-fill using JsonPowerDB |

---

## Sources

- [JsonPowerDB Documentation](https://login2explore.com/jpdb/docs.html)
- [JsonPowerDB Commons JS](https://login2explore.com/jpdb/resources/js/0.0.3/jpdb-commons.js)
- [Bootstrap 3.4.1](https://getbootstrap.com/docs/3.4/)
- [jQuery 3.6.0](https://jquery.com/)

---

## Other Information

- **Database:** JsonPowerDB — `SCHOOL-DB` / `STUDENT-TABLE`
- **Primary Key:** Roll No
- **Frontend:** HTML5, Bootstrap 3, jQuery
- **No backend server required** — JPDB REST API is called directly from the browser
- **Token-based auth:** Connection token must be valid and active from your [Login2Explore](https://login2explore.com) account
