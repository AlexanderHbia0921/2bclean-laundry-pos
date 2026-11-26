# 2BClean: An Integrated Laundry Point of Sales System

![VB.NET](https://img.shields.io/badge/Language-VB.NET-512BD4?style=flat-square&logo=dotnet)
![Platform](https://img.shields.io/badge/Platform-Windows%20Forms-0078D6?style=flat-square&logo=windows)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

A Windows Forms-based Laundry Point of Sales (POS) and information management system built with **VB.NET** and **MySQL**, designed to streamline customer order processing, receipt generation, and daily transaction record-keeping.

---

## Overview

**2BCleanInfoSys** replaces manual logbooks with an integrated desktop interface tailored for laundry shop operations. It connects a Windows Forms front end directly to a relational MySQL database (`db_2bcleanlaundry.sql`), enabling staff to record transactions accurately and maintain structured customer and order histories.

---

## Key Features

- **Laundry Transaction Management:** Create, update, and track customer laundry orders and service transactions.
- **Receipt Generation:** Automatically generate and organize customer transaction receipts (`Receipt/`).
- **Relational Database Integration:** Persistent storage for orders, pricing, and transaction logs powered by MySQL (`db_2bcleanlaundry.sql`).
- **Desktop Windows Forms UI:** Clean, responsive desktop interface built for fast day-to-day POS workflows.

---

## Tech Stack

- **Language & UI Framework:** VB.NET (Windows Forms)
- **Database:** MySQL (`db_2bcleanlaundry.sql`)
- **Build & Runtime:** .NET / Windows Desktop Runtime

---

## Project Structure

2bclean-laundry-pos/
├── 2BCleanInfoSys/          # VB.NET Windows Forms source code, forms, and modules
├── Receipt/                 # Receipt templates and generated receipt files
├── 2BCleanInfoSys.sln       # Solution file
├── db_2bcleanlaundry.sql    # MySQL database schema and initial data script
└── README.md                # Project documentation

---

## Getting Started

### Prerequisites
- Windows OS
- MySQL Server (e.g., XAMPP, WAMP, or MySQL Workbench)
- .NET SDK / Runtime (or compiled release binary)

### Installation & Setup

1. **Clone the Repository**
   git clone https://github.com/AlexanderHbia0921/2bclean-laundry-pos.git
   cd 2bclean-laundry-pos

2. **Set Up the MySQL Database**
   - Start your local MySQL service.
   - Open your database manager (such as phpMyAdmin or MySQL Workbench) and create a new database.
   - Import `db_2bcleanlaundry.sql` into the database.

3. **Configure Connection & Run**
   - Update the MySQL connection string inside the project configuration files to match your local MySQL host, username, and password.
   - Run the project via the .NET CLI (`dotnet run --project 2BCleanInfoSys`) or launch the compiled `.exe`.

---

## Author

**Alexander Hoybia**  
