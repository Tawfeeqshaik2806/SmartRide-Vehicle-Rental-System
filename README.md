SmartRide Vehicle Rental System

Project Overview

**SmartRide Vehicle Rental System** is a Python-based application designed to simplify and manage vehicle rental operations. It provides separate portals for customers and management, allowing users to register, explore available vehicles, get budget-based recommendations, book vehicles, and view rental history.

The system also helps management maintain vehicle records, process returns, calculate bills, manage fines, and monitor rental revenue.

Objectives

- Simplify vehicle rental and booking operations.
- Maintain customer and vehicle information.
- Provide hourly and daily rental options.
- Recommend vehicles based on customer budgets.
- Automate billing, late fines, and damage fines.
- Maintain rental records using CSV files.

Features

Customer Portal
- Customer registration with input validation.
- Customer login using mobile number and password.
- Driving licence number validation.
- View available vehicles.
- Smart vehicle recommendations based on hourly or daily budget.
- Book vehicles.
- View rental history.
- Upgrade to Premium Membership.
- Earn loyalty points after completing rentals.

Management Portal
- Add new vehicles.
- Display all vehicle details.
- Search vehicles by brand, model, or type.
- Update vehicle information and rental rates.
- Delete available vehicles.
- Process vehicle returns.
- Inspect vehicle damage and apply damage fines.
- Calculate late return penalties.
- Generate final bills.
- View management reports and total revenue.

Billing System
- Automatic rental amount calculation.
- Hourly and daily rental charges.
- Late return fines.
- Vehicle damage fines.
- 10% discount for Premium Members.
- Loyalty point calculation.
- Final payment summary.

Vehicle Management
- Manage cars, bikes, and SUVs.
- Store fuel type and transmission details.
- Maintain hourly and daily rental rates.
- Track vehicle availability.
- Mark damaged vehicles for maintenance.

Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data management and processing |
| OOP | Classes and object-oriented programming |
| CSV | Permanent data storage |
| Jupyter Notebook | Development environment |

Project Structure

```text
SmartRide-Vehicle-Rental-System/
│
├── DATA/
│   ├── vehicles.csv
│   ├── customers.csv
│   └── rentals.csv
│
├── SmartRide_Vehicle_Rental_System.ipynb
│
└── README.md
```

**Note:** The `DATA` folder and CSV files are automatically created when the application runs. Starter vehicle records are added when the vehicle file is first created.

Installation and Setup

Step 1: Install Python

Download and install Python from:

https://www.python.org/

Step 2: Install Pandas

Open your terminal or command prompt and run:

```bash
pip install pandas
```

Step 3: Clone the Repository

```bash
git clone https://github.com/your-username/SmartRide-Vehicle-Rental-System.git
```

Step 4: Open the Project

Open the Jupyter Notebook file:

```text
SmartRide_Vehicle_Rental_System.ipynb
```

Step 5: Run the Application

Run the notebook cell containing the complete Python program.

The main menu will appear, allowing you to select Customer Registration, Customer Login, or Management Portal.

Data Storage

SmartRide uses CSV files with Pandas to store information permanently.

- `vehicles.csv` – Stores vehicle details and availability.
- `customers.csv` – Stores customer registration and membership details.
- `rentals.csv` – Stores booking, rental, billing, and return details.

The application saves changes to CSV files, so records remain available when the notebook is closed and reopened.

Application Workflow

1. Customer registers with personal and driving licence details.
2. Customer logs in using mobile number and password.
3. Customer views available vehicles or receives budget-based recommendations.
4. Customer selects hourly or daily rental and books a vehicle.
5. The system calculates the rental amount and expected return time.
6. Management processes the vehicle return.
7. The system calculates late fines and checks for vehicle damage.
8. The final bill is generated with applicable discounts and fines.
9. Vehicle availability and rental records are updated.

Python Concepts Implemented

- Variables and Data Types
- Conditional Statements
- Loops
- Functions
- Classes and Objects
- Constructors
- Object-Oriented Programming (OOP)
- Inheritance concepts
- Pandas DataFrames
- CSV File Handling
- Exception Handling
- Input Validation

Future Enhancements

- Secure password hashing and management authentication.
- Online payment integration.
- Driving licence verification through an authorized service.
- Vehicle repair completion and maintenance tracking.
- Booking cancellation.
- Email and SMS notifications.
- Graphical user interface (GUI).
- Advanced analytics and reports.

Important Note

This project is developed for learning and demonstration purposes. Customer passwords are currently stored as plain text, and the management portal does not have an administrator login. Additional security controls are required before real-world deployment.

Project

**Project Name:** SmartRide Vehicle Rental System  
**Language:** Python  
**Storage:** CSV using Pandas  
**Development Environment:** Jupyter Notebook

---

If you find this project useful, feel free to star the repository!
