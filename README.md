# Hotel Management System

A complete hotel management system built with Java backend and XAML frontend with a relational database.

## 📋 Project Overview

This system helps manage:
- **Guests** - Store guest information
- **Rooms** - Manage hotel rooms and their status
- **Bookings** - Handle room reservations
- **Staff** - Manage hotel employees
- **Check-in/Check-out** - Track guest arrivals and departures

## 🏗️ Project Structure

```
Hotel-Management-System/
├── database/              # Database files
├── HotelManagementJava/   # Java backend code
└── HotelManagementUI/     # XAML C# frontend
```

## 🛠️ Technologies Used

- **Backend:** Java with JDBC
- **Frontend:** C# with XAML (WPF)
- **Database:** MySQL or SQL Server
- **Tools:** Maven for dependency management

## 📚 Beginner Guide

### What is JDBC?
JDBC (Java Database Connectivity) allows Java programs to connect to and communicate with databases.

### What is XAML?
XAML (Extensible Application Markup Language) is used to create beautiful desktop UIs in C# with WPF (Windows Presentation Foundation).

### Database Concepts
- **Tables** - Store data in rows and columns
- **Primary Key** - Unique identifier for each record
- **Foreign Key** - Links records between tables

## 🚀 Getting Started

### Prerequisites
1. Java Development Kit (JDK 11 or higher)
2. MySQL Server or SQL Server
3. Visual Studio (for XAML development)
4. Maven

### Setup Steps

1. **Create the Database:**
   - Run `database/schema.sql` in your MySQL/SQL Server client
   - Run `database/sample_data.sql` for test data

2. **Configure Java Project:**
   - Update `src/utils/DatabaseConnection.java` with your database credentials
   - Run Maven: `mvn clean install`

3. **Run the Application:**
   - Start the Java backend services
   - Open the XAML UI in Visual Studio

## 📖 File Descriptions

### Database Files
- `schema.sql` - Creates all tables and relationships
- `sample_data.sql` - Inserts test data

### Java Backend
- `Guest.java` - Guest information model
- `Room.java` - Room details model
- `Booking.java` - Booking information model
- `GuestDAO.java` - Database operations for guests
- `GuestService.java` - Business logic for guests
- `DatabaseConnection.java` - Database connection setup

### XAML Frontend
- `MainWindow.xaml` - Main application window
- `GuestForm.xaml` - Guest management interface
- `RoomForm.xaml` - Room management interface
- `BookingForm.xaml` - Booking management interface

## 💡 How It Works

1. **User interacts with XAML UI** (frontend)
2. **UI sends request to Java Service** (business logic)
3. **Service calls DAO** (database access layer)
4. **DAO executes SQL queries** (database)
5. **Results returned back to UI** for display

## 🤝 Contributing

Feel free to extend this project with additional features!

## 📝 License

This project is open source and available for educational purposes.
