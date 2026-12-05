# 🏍️ Bike Rental Application

A web-based **Bike Rental Application** developed using Java EE technologies that allows users to browse available bikes, make rental bookings, and manage their rental activities. The application also provides an administrative interface to manage vehicles, bookings, and payments.

## 🚀 Project Overview

The Bike Rental Application is designed to simplify the process of renting bikes through an online platform.

Users can register, log in, explore available bikes, and book vehicles based on their requirements. Administrators can manage vehicle listings, monitor bookings, and update booking statuses through an admin dashboard.

The application is built using **Java Servlets, JSP, JDBC, and MySQL**, following a structured backend architecture with session-based authentication.

## ✨ Key Features

### 👤 User Module
- User registration and login.
- Session-based user authentication.
- Browse available bikes.
- View vehicle details and images.
- Book bikes for rental.
- Manage rental bookings.
- View booking and payment information.

### 🛠️ Admin Module
- Admin login and dashboard.
- Add and manage vehicles.
- Manage vehicle information and images.
- View customer bookings.
- Monitor booking details.
- Update booking statuses.
- Manage rental operations.

### 💳 Booking & Payment
- Bike booking management.
- Booking information stored in MySQL.
- Payment record management.
- Booking status tracking.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java |
| Backend | Java Servlets |
| Frontend | JSP, HTML5, CSS3 |
| Styling | Tailwind CSS |
| Database | MySQL |
| Database Connectivity | JDBC |
| Authentication | Java HttpSession |
| Server | Apache Tomcat 10.1.54 |
| Architecture | DAO Pattern |
| IDE | Eclipse IDE |

## 🏗️ Application Architecture

The application follows a layered Java web application architecture.

1. **Presentation Layer:** JSP pages provide dynamic user interfaces.
2. **Controller Layer:** Servlets handle HTTP requests and application workflows.
3. **DAO Layer:** JDBC manages database operations.
4. **Database Layer:** MySQL stores user, vehicle, booking, and payment information.

## 🗄️ Database Design

The application uses MySQL to maintain the following major entities:

| Table | Description |
|---|---|
| `users` | Stores user registration and account information. |
| `admin` | Stores administrator account information. |
| `vehicle` | Maintains bike and vehicle details. |
| `vehicle_images` | Stores vehicle image references. |
| `booking` | Maintains rental booking information. |
| `payment` | Stores payment-related records. |

## ⚙️ Installation & Setup

### Prerequisites

Install the following software:

- Java JDK
- Eclipse IDE
- Apache Tomcat 10.1.54
- MySQL Server
- MySQL Workbench (optional)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/elitevarun/Bike_Rental_App.git
```

### 2. Import the Project

1. Open Eclipse IDE.
2. Navigate to **File → Import**.
3. Select the appropriate existing project import option.
4. Select the cloned project directory.
5. Configure the project with Apache Tomcat 10.1.54.

### 3. Configure MySQL Database

1. Start your MySQL server.
2. Create the required database.
3. Execute the SQL database script available in the project, if provided.
4. Configure the JDBC connection details in the database connection class.

Update the database configuration with your credentials:

```java
String url = "jdbc:mysql://localhost:3306/your_database";
String username = "your_username";
String password = "your_password";
```

### 4. Configure Apache Tomcat

1. Add Apache Tomcat 10.1.54 in Eclipse.
2. Configure the project build path.
3. Add the project to the Tomcat server.
4. Start the server.

### 5. Run the Application

Open your browser and navigate to:

```text
http://localhost:8080/Bike_Rental_App/
```

*The URL may vary depending on your configured Tomcat context path.*

## 📚 Concepts Implemented

This project demonstrates practical implementation of:

- Java Servlets and JSP.
- JDBC database connectivity.
- CRUD operations.
- DAO design pattern.
- Session management using HttpSession.
- User and admin authentication.
- Relational database design.
- HTTP request and response handling.
- Dynamic web page rendering.
- Java web application deployment using Apache Tomcat.

## 🔮 Future Enhancements

- Integrate an online payment gateway.
- Implement advanced bike search and filtering.
- Add booking cancellation functionality.
- Introduce email and SMS booking notifications.
- Add customer reviews and ratings.
- Implement enhanced role-based access control.

## 👨‍💻 Author

**Varun V**

Java Full Stack Developer

- GitHub: [@elitevarun](https://github.com/elitevarun)

---

⭐ If you find this project interesting, don't forget to give it a star!
