# Farmers Booking System

## 1. Introduction

The Farmers Booking System is a web-based application developed to simplify the process of renting farming equipment. It provides an online platform where equipment owners can list their farming equipment, and customers can browse available equipment and submit booking requests.

The application connects farmers and equipment owners through a centralized platform, making farming equipment more accessible and simplifying the equipment rental process.

## 2. Project Overview

The Farmers Booking System is developed using Python Flask for backend processing, HTML, CSS, and JavaScript for frontend development, and MySQL for database management.

The system provides separate interfaces for administrators, equipment owners, and customers.

Equipment owners can register, log in, upload farming equipment details, and manage customer booking requests. Customers can register, log in, browse available equipment, add equipment to their cart, submit booking requests, and view their booking information.

The application uses MySQL to store and manage user details, equipment information, cart records, and purchase details.

## 3. Objectives

- To develop an online platform for farming equipment rental.
- To connect farmers and farming equipment owners.
- To allow equipment owners to upload and manage equipment details.
- To enable customers to browse available farming equipment.
- To provide an online booking request facility.
- To maintain customer, equipment, and booking information.
- To simplify the equipment rental process through a web-based application.

## 4. Key Features

- **User Registration:** Separate registration facilities for equipment owners and customers.
- **User Login:** Login facilities for administrators, equipment owners, and customers.
- **Admin Interface:** Dedicated administrator login and dashboard.
- **Equipment Upload:** Equipment owners can upload farming equipment details, including category, name, quantity, price, availability time, address, and image.
- **Equipment Listing:** Customers can browse available farming equipment.
- **Equipment Management:** Equipment owners can view and manage their uploaded equipment.
- **Cart Management:** Customers can add selected equipment to their cart.
- **Booking Requests:** Customers can submit equipment booking requests.
- **Booking Management:** Equipment owners can view customer requests and accept bookings.
- **Booking Status:** Customers and equipment owners can view booking-related information.
- **Customer Reviews:** Customers can submit ratings and reviews for equipment.

## 5. System Architecture

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/40a69482-e9be-4601-a6bd-88cd2626563d" />

The Farmers Booking System follows a three-layer web application architecture.

### 5.1 Presentation Layer

The presentation layer provides the user interface through which administrators, equipment owners, and customers interact with the application.

Technologies used:
- HTML
- CSS
- JavaScript
- Bootstrap

### 5.2 Application Layer

The application layer handles user requests, registration, login, equipment management, cart operations, booking requests, and other application functionalities.

Technologies used:
- Python
- Flask Framework

Main files:
- `app.py`
- `database.py`

### 5.3 Database Layer

The database layer stores and manages application information, including user details, equipment listings, cart information, and purchase records.

Technology used:
- MySQL

Database name:
- `farmarbook`

### System Architecture Diagram

```mermaid
flowchart TD
    A["Users"] --> B["Admin"]
    A --> C["Equipment Owner"]
    A --> D["Customer"]

    B --> E["Presentation Layer"]
    C --> E
    D --> E

    E["HTML, CSS, JavaScript, Bootstrap"]
    E --> F["Flask Application - app.py"]
    F --> G["Database Functions - database.py"]
    G --> H[("MySQL Database - farmarbook")]

    H --> G
    G --> F
    F --> E
    E --> A
```

## 6. System Workflow

1. Users access the Farmers Booking System through a web browser.
2. Equipment owners register and log in to the application.
3. Equipment owners upload farming equipment details.
4. Customers register and log in to the application.
5. Customers browse the available farming equipment.
6. Customers select equipment and add it to their cart.
7. Customers submit booking requests.
8. Equipment owners view customer booking requests.
9. Equipment owners accept booking requests.
10. Customers can view their booking and purchase information.
11. Customers can submit ratings and reviews.

## 7. Application Modules

### 7.1 Admin Module

- Administrator login.
- Access to the administrator interface.
- Administrative dashboard.

### 7.2 Equipment Owner Module

- Owner registration.
- Owner login.
- Upload farming equipment details.
- View uploaded equipment.
- Manage equipment listings.
- View customer booking requests.
- Accept customer booking requests.
- View booking information.

### 7.3 Customer Module

- Customer registration.
- Customer login.
- Browse available farming equipment.
- View equipment details.
- Add equipment to cart.
- Submit booking requests.
- View booking and purchase information.
- Submit ratings and reviews.

## 8. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| CSS Framework | Bootstrap |
| JavaScript Libraries | jQuery |
| Backend | Python |
| Web Framework | Flask |
| Database | MySQL |
| Database Connectivity | MySQLdb (mysqlclient) |
| Data Visualization Library | Plotly |
| Development Environment | Visual Studio Code |

## 9. Project Structure

```text
Farmers-Booking-System/
│
├── app.py
├── database.py
├── new.sql
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   ├── owner.html
│   ├── ohome.html
│   ├── oreg.html
│   ├── cust.html
│   ├── chome.html
│   ├── creg.html
│   ├── ml.html
│   ├── mhome.html
│   ├── upload.html
│   ├── view.html
│   ├── vp.html
│   ├── vc.html
│   ├── acart.html
│   ├── purchase.html
│   ├── req.html
│   ├── status.html
│   ├── review.html
│   └── mo.html
│
├── static/
    ├── css/
    ├── js/
    ├── img/

```

## 10. Database Management

The project uses MySQL as its database management system.

**Database Name:** `farmarbook`

The `new.sql` file contains the database creation script and table definitions.

### Database Tables

| Table Name | Description |
|---|---|
| owner | Stores equipment owner information |
| customer | Stores customer information |
| ml | Stores administrator login information |
| upload | Stores farming equipment details |
| cart | Stores customer cart information |
| purchase | Stores booking and purchase information |

### Database Operations

- Store equipment owner and customer registration details.
- Authenticate administrator, owner, and customer login requests.
- Store farming equipment information.
- Retrieve available equipment listings.
- Maintain customer cart information.
- Store booking and purchase details.
- Update equipment quantities after purchase.
- Update booking acceptance status.
- Store customer ratings and reviews.

## 11. Installation and Setup

Follow the steps below to install and execute the project locally.

### Prerequisites

- Python 3.x
- MySQL Server
- MySQL Workbench
- Visual Studio Code
- Web Browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Farmers-Booking-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Farmers-Booking-System
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 5: Configure the Database

1. Open MySQL Workbench.
2. Connect to your local MySQL Server.
3. Open the `new.sql` file.
4. Execute the SQL script to create the database and tables.
5. Configure your local MySQL credentials in `database.py`.
6. Ensure the database connection settings match your MySQL configuration.

### Step 6: Run the Application

Execute the following command:

```bash
python app.py
```

### Step 7: Access the Application

Open your web browser and visit:

```text
http://127.0.0.1:5000/
```

The Farmers Booking System homepage will be displayed.

## 12. Screenshots

The following screenshots demonstrate the different interfaces and functionalities of the Farmers Booking System.

### 12.1 Home Page

<img width="945" height="439" alt="image" src="https://github.com/user-attachments/assets/e2cbb2c4-be81-46fd-ae11-0537ccdd46b8" />

### 12.2 Equipment Owner Registration

<img width="311" height="407" alt="image" src="https://github.com/user-attachments/assets/4c364e68-573f-472b-a571-bf5e49ce5958" />

### 12.3 Customer Registration

<img width="302" height="389" alt="image" src="https://github.com/user-attachments/assets/5257132a-f2ab-466c-b995-131a30eb7c26" />

### 12.4 Equipment Upload

<img width="237" height="410" alt="image" src="https://github.com/user-attachments/assets/184865df-c3ac-4e6b-bdbc-8336b255aef2" />

### 12.5 Equipment Listing

<img width="227" height="369" alt="image" src="https://github.com/user-attachments/assets/a468ad5d-2bab-457c-a4a4-b96561f39a87" />

### 12.6 Customer Cart

<img width="470" height="415" alt="image" src="https://github.com/user-attachments/assets/4abf291b-05e8-4f12-bb00-698dc53306a3" />

### 12.7 Booking Status

<img width="888" height="149" alt="image" src="https://github.com/user-attachments/assets/5498be23-7604-474e-80e0-0c29a187e3ae" />

### 12.8 Request Details

<img width="878" height="208" alt="image" src="https://github.com/user-attachments/assets/74299c29-3b79-4390-b4cc-b29d0753eb16" />

## 13. Functional Testing

The following test scenarios can be used to verify the application functionalities.

| Test Scenario | Expected Result |
|---|---|
| Owner Registration | Owner details should be registered |
| Customer Registration | Customer details should be registered |
| Admin Login | Administrator should access the admin interface |
| Owner Login | Owner should access the owner interface |
| Customer Login | Customer should access the customer interface |
| Equipment Upload | Equipment details should be stored |
| Equipment Listing | Available equipment should be displayed |
| Add to Cart | Selected equipment should be added to the cart |
| Booking Request | Booking information should be recorded |
| Booking Acceptance | Owner should be able to accept booking requests |
| Booking Status | Booking information should be displayed |
| Customer Review | Customer rating should be recorded |

## 14. Limitations

- The application requires a locally configured MySQL database.
- The application is designed primarily for local execution.
- The application requires further security improvements before production deployment.
- Online payment integration is not currently implemented.
- The application requires further testing of booking and database operations.

## 15. Future Enhancements

- Integrate online payment functionality.
- Implement email and SMS notifications for booking updates.
- Improve authentication and password security.
- Add advanced equipment search and filtering.
- Develop a responsive mobile-friendly interface.
- Implement advanced reporting and analytics.
- Deploy the application to a cloud hosting platform.

## 16. Project Outcome

The Farmers Booking System provides a web-based platform for connecting farming equipment owners with customers.

It simplifies equipment listing, browsing, cart management, booking requests, and booking management through a centralized application.

The project demonstrates the use of Python Flask, MySQL, HTML, CSS, and JavaScript in developing a database-driven web application.

## 17. Author

Peddanolla Layasree

B.Tech – Computer Science and Engineering

GRIET

## 18. License

This project is developed for academic and educational purposes.
