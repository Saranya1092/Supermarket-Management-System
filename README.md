# 🛒 Supermarket Management System

A **desktop-based Supermarket Management System** built with **Java (NetBeans)** and **MySQL**, designed to streamline day-to-day supermarket operations including product management, sales tracking, billing, and staff management.

---

## 📌 Features

- 🔐 **Secure Login System** — Role-based access for admin and staff
- 📦 **Product Management** — Add, update, and remove products with categories and brands
- 🧾 **Point of Sale (POS)** — Fast and efficient billing at the counter
- 👥 **Staff Management** — Manage employee records and user accounts
- 📊 **Sales Reports** — View and print sales summaries by item, product, and user
- 🏷️ **Item Categories & Brands** — Organize inventory by category and brand

---

## 🛠️ Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Language    | Java (JDK 8+)                       |
| IDE         | Apache NetBeans                     |
| GUI         | Java Swing (Netbeans Form Designer) |
| Database    | MySQL 5.x                           |
| DB Driver   | MySQL Connector/J 5.1.48            |
| DB Server   | XAMPP (Apache + MySQL)              |

---

## 🗂️ Project Structure

```
Super Market Project/
├── SQL File/
│   └── sana.sql                  # Database schema & seed data
├── Super Market 3.0/
│   └── Instruction.txt           # Setup instructions
└── Super Market Code/
    └── SanaSuperMarke/
        ├── src/Sanashopping/     # Java source files (.java & .form)
        │   ├── Login.java / Login.form
        │   ├── Home.java / Home.form
        │   ├── Product.java / Product.form
        │   ├── Sales.java / Sales.form
        │   ├── Staff.java / Staff.form
        │   ├── User.java / User.form
        │   ├── pos.java / pos.form
        │   ├── print.java / print.form
        │   └── ... (more modules)
        ├── nbproject/            # NetBeans project config
        ├── build.xml             # Ant build script
        └── manifest.mf
```

---

## ⚙️ Setup Instructions

### Prerequisites
- **Java JDK 8+** installed
- **Apache NetBeans IDE** (recommended: NetBeans 12+)
- **XAMPP** installed and running (Apache + MySQL)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Saranya1092/Supermarket-Management-System.git
   ```

2. **Import the Database**
   - Open **phpMyAdmin** (`http://localhost/phpmyadmin`)
   - Create a new database named `sana` (or as specified in the source)
   - Import `SQL File/sana.sql`

3. **Open the Project in NetBeans**
   - Open NetBeans → `File > Open Project`
   - Navigate to `Super Market Code/SanaSuperMarke/`
   - The MySQL Connector JAR is included in `dist/lib/`

4. **Configure Database Connection**
   - Check the DB connection settings in the Java source files
   - Ensure host is `localhost`, and credentials match your XAMPP MySQL setup

5. **Run the Project**
   - Click **Run** in NetBeans or press `F6`
   - Login using your configured admin credentials

---

## 📸 Screenshots

> *Screenshots of the Login Screen, POS Module, and Reports Panel are embedded in the source as image assets.*

---

## 📋 Database

The SQL file (`SQL File/sana.sql`) contains:
- All table definitions (products, users, staff, sales, categories, brands)
- Sample/seed data for quick testing

---

## 👩‍💻 Author

**Saranya** — [GitHub: Saranya1092](https://github.com/Saranya1092)

---

## 📄 License

This project is for educational and portfolio purposes.
