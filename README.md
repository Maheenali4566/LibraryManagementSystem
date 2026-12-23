# Library Management System

A desktop-based **Library Management System** developed using **C#, Windows Forms (WinForms), and Microsoft SQL Server**. The application provides a centralized interface for managing books, students, book issuance, returns, and transaction reports.

The system is designed to simplify everyday library operations through an interactive dashboard and database-backed record management.

## 📌 Project Overview

The Library Management System allows library administrators to manage book records, maintain student information, issue books, process returns, and view issue and return reports.

## 🛠️ Technologies & Tools Used

| Component | Technology / Tool |
|---|---|
| Frontend / User Interface | Windows Forms (WinForms) |
| Development Environment | Visual Studio |
| Backend Programming | C# |
| Database | Microsoft SQL Server |
| Database Management | SQL Server Management Studio 20 (SSMS 20) |
| ERD Design | draw.io |

## ✨ Features & Functionalities

### User Authentication
- User login interface.
- Dashboard access after login.

### Dashboard
The dashboard provides navigation to the main library operations:

- Add Book
- View Book
- Add Student
- View Student
- Issue Book
- Issue Book Reports
- Return Book
- Return Book Reports

### Book Management
- **Add Book:** Add new book records to the database.
- **View Book:** Search and view books by their names.

### Student Management
- **Add Student:** Register student information.
- **View Student:** Search and view student records using their enrollment numbers.

### Book Issuance
- **Issue Book:** Issue a book by searching for its name.
- **Issue Book Reports:** View records of issued books.

### Book Returns
- **Return Book:** Process a book return using its Book ID.
- **Return Book Reports:** View records of returned books.

## 🗄️ Database Design

The database is designed using relational tables to organize library information and reduce unnecessary data duplication.

### Database Tables

| Table | Attributes |
|---|---|
| Books | ISBN, Title, PublisherID, GenreID, LocationID, SupplierID |
| Authors | AuthorID, FirstName, LastName, Biography, Nationality |
| BookAuthors | ISBN, AuthorID |
| Publishers | PublisherID, CompanyName, Address, Contact |
| Genres | GenreID, GenreName, Description |
| Locations | LocationID, ShelfNo, Section, Floor |
| Suppliers | SupplierID, CompanyName, Address, Contact |
| Notifications | NotificationID, PatronID, ReservationID, NotificationDate, Status, Message |

### Database Normalization

**First Normal Form (1NF)**

The database design organizes information into separate tables, with attributes represented as individual fields. The BookAuthors table supports the relationship between books and authors.

The listed tables separate book details, author information, publishers, genres, locations, suppliers, and notifications into distinct entities.

## 🔗 Entity Relationship Diagram (ERD)

The ERD was designed using **draw.io** to represent the database entities and their relationships.

The following diagram illustrates relationships supported by the supplied table structure. The exact primary keys, foreign keys, and cardinalities should be verified against the actual SQL Server database.

```mermaid
erDiagram
    BOOKS {
        string ISBN PK
        string Title
        int PublisherID FK
        int GenreID FK
        int LocationID FK
        int SupplierID FK
    }

    AUTHORS {
        int AuthorID PK
        string FirstName
        string LastName
        string Biography
        string Nationality
    }

    BOOK_AUTHORS {
        string ISBN FK
        int AuthorID FK
    }

    PUBLISHERS {
        int PublisherID PK
        string CompanyName
        string Address
        string Contact
    }

    GENRES {
        int GenreID PK
        string GenreName
        string Description
    }

    LOCATIONS {
        int LocationID PK
        string ShelfNo
        string Section
        int Floor
    }

    SUPPLIERS {
        int SupplierID PK
        string CompanyName
        string Address
        string Contact
    }

    NOTIFICATIONS {
        int NotificationID PK
        int PatronID FK
        int ReservationID FK
        date NotificationDate
        string Status
        string Message
    }

    PUBLISHERS ||--o{ BOOKS : publishes
    GENRES ||--o{ BOOKS : categorizes
    LOCATIONS ||--o{ BOOKS : stores
    SUPPLIERS ||--o{ BOOKS : supplies
    BOOKS ||--o{ BOOK_AUTHORS : has
    AUTHORS ||--o{ BOOK_AUTHORS : writes
```

**Note:** The supplied Notifications table references PatronID and ReservationID, but the corresponding Patron and Reservation table structures were not provided. Student, login, issue, and return table attributes were also not supplied, so they are not invented in this ERD.

## 🖥️ Application Modules

The application is organized around the following workflow:

1. User Login
2. Dashboard
3. Add Book / View Book
4. Add Student / View Student
5. Issue Book / Issue Book Reports
6. Return Book / Return Book Reports

## ⚙️ Installation & Setup

### Prerequisites
- Visual Studio
- .NET Framework compatible with the project
- Microsoft SQL Server
- SQL Server Management Studio 20

### Setup Instructions

1. Clone or download this repository.
2. Open the solution (`.sln`) file in Visual Studio.
3. Open SQL Server Management Studio.
4. Connect to your SQL Server instance.
5. Create or restore the project database.
6. Configure the database connection string in the application.
7. Build and run the project using Visual Studio.

> **Note:** Update the database connection string according to your SQL Server instance and database name.

## 🎯 Project Objectives

- Digitize routine library operations.
- Maintain organized book and student records.
- Simplify book issuance and return processes.
- Provide access to issue and return reports.
- Use a relational database for structured data storage.

## 🎥 Project Demo

Watch the Library Management System demonstration:

[▶️ View Project Demo Video](https://drive.google.com/file/d/1fSGRnTE1VBrrwrtXYqwrfoF6qr0T_0ym/view?usp=drive_link)

## 📚 Project Presentation

View the project presentation for an overview of the Library Management System, including its interface, database design, and project details.

[📊 View Library Management System Presentation Slides](https://docs.google.com/presentation/d/e/2PACX-1vR5Qk1JSdPwU4Hh_XDY_7f--IY-TIvjcOc98OK-pvDTF77-42PuRK4CiK-IJEM70w/pub?start=false&loop=false&delayms=3000)

---

**Library Management System** — A C# Windows Forms desktop application backed by Microsoft SQL Server.
