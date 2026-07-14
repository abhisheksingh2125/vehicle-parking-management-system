# Vehicle Parking Management System

## Project Overview

This project is a Vehicle Parking Management System designed to facilitate efficient parking slot management, vehicle entry/exit logging, reservations, and billing operations. The system is built to handle both visitor and subscriber parking in real-time. This repository contains the backend implementation, which supports both Java (Spring Boot) and .NET (ASP.NET Core) frameworks, depending on the chosen branch.

## Low-Level Design (LLD)

### 1. Module Overview

* **User Management:** Handles user authentication, registration, and role-based access for admins, staff, and customers.
* **Parking Slot Management:** Manages slot types (2W/4W), occupancy status, and real-time availability.
* **Vehicle Entry & Exit Logging:** Tracks vehicle movement, updates slot occupancy, and calculates parking duration.
* **Reservation System:** Allows users to view slot availability and book, modify, or cancel reservations in advance.
* **Billing and Payments:** Generates invoices based on parking duration and vehicle type, and supports various payment methods.

### 2. Architectural Style

* **Frontend:** The frontend is developed using modern frameworks like Angular or React, communicating with the backend via a REST API.
* **Backend:** A REST API-based backend built with either Spring Boot (Java) or ASP.NET Core (.NET).
* **Database:** A relational database (MySQL or SQL Server) is used to store persistent data.

### 3. Database Schema

The core database design includes the following tables:

| Table Name | Primary Key | Foreign Keys | Description |
| :--- | :--- | :--- | :--- |
| `User` | `UserID` | - | Stores user information, roles, and credentials. |
| `ParkingSlot` | `SlotID` | - | Defines parking slots, their type, and current status. |
| `VehicleLog`| `LogID`| `UserID`, `SlotID` | Records vehicle entry and exit times for billing. |
| `Reservation` | `ReservationID` | `UserID`, `SlotID`| Manages advanced slot bookings. |
| `Invoice` | `InvoiceID` | `UserID` | Stores billing details and payment status. |

### 4. Getting Started

#### Prerequisites

* Java Development Kit (JDK) 17+ (for Spring Boot)
* A relational database (MySQL)
* Git
* Maven for Java

#### Installation and Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/vehicle-parking-system.git](https://github.com/your-username/vehicle-parking-system.git)
    cd vehicle-parking-system
    ```

2.  **Choose your backend framework:**
    * **For Spring Boot:** Navigate to the `branch-name` branch.
        ```bash
        git checkout branch-name
        ```
3.  **Database Configuration:**
    * Set up your chosen relational database (MySQL).
    * Update the database connection string in the `application.properties` (Spring Boot) file.

4.  **Run the application:**
    * **For Spring Boot:**
        ```bash
        ./mvnw spring-boot:run
        ```

### 5. API Endpoints


### 6. Development and Contribution

Feel free to fork the repository, make changes, and submit a pull request. Please adhere to the established coding standards and project structure.

### 7. License

This project is not licensed.