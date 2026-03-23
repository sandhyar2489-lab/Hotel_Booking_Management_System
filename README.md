# 🏨 Hotel Booking Management System

A **web-based Hotel Booking Management System** developed using **PHP and MySQL** that allows users to book hotel rooms online and enables administrators to manage bookings, rooms, and customers efficiently.

---

## 📌 Project Overview

This system provides an easy and efficient way to manage hotel operations. Users can browse available rooms, make bookings, and view details, while the admin panel allows full control over room management, bookings, and customer records.

---

## 🚀 Features

### 👤 User Side

* View available hotel rooms
* Check room details (price, availability)
* Book rooms online
* Simple and user-friendly interface

### 🛠️ Admin Panel

* Admin dashboard
* Manage room categories
* Add/Edit/Delete rooms
* Manage bookings (Check-in / Check-out)
* View all booked rooms
* Manage system files and data

---

## 💻 Technologies Used

* **Frontend:** HTML, CSS, Bootstrap
* **Backend:** PHP
* **Database:** MySQL
* **Libraries:** jQuery, DataTables

---

## 📂 Project Structure

```bash
Hotel_Booking_Management_System/
│
├── admin/                # Admin panel files
├── assets/               # CSS, JS, images
├── about.php
├── home.php
├── index.php             # Main entry point
├── list.php              # Room listing
├── db.php                # Database connection
├── header.php / footer.php
└── sourcecodester_hoteldb.sql   # Database file
```

---

## ⚙️ Installation & Setup

### 1️⃣ Move project to server folder

* Copy project folder to:

  * `htdocs` (for XAMPP)
  * `www` (for WAMP)

---

### 2️⃣ Start server

* Open **XAMPP/WAMP**
* Start:

  * Apache
  * MySQL

---

### 3️⃣ Import Database

1. Open **phpMyAdmin**
2. Create a new database (e.g., `hotel_db`)
3. Import file:

```
sourcecodester_hoteldb.sql
```

---

### 4️⃣ Configure Database

Open `db.php` and update:

```php
$host = "localhost";
$user = "root";
$password = "";
$db = "hotel_db";
```

---

### 5️⃣ Run the Project

Open browser and go to:

```
http://localhost/Hotel_Booking_Management_System
```

---

## 🔐 Admin Login

(Admin credentials may be inside database or admin files)

👉 Default (if applicable):

* Username: admin
* Password: admin123

---



## 🎯 Future Enhancements

* Online payment integration
* Email notifications
* User authentication system
* Mobile responsive design improvements

---

## 🤝 Contributing

Feel free to fork this project and contribute improvements.

---

## 📄 License

This project is for educational purposes only.

---

## 👩‍💻 Author

**Sandhya**
GitHub: https://github.com/sandhyar2489-lab

---
