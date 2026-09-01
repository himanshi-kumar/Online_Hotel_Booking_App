# 🏨 Fable — Online Hotel Booking Application

A modern, full-stack online hotel and property reservation platform built with **Python**, **Flask**, **SQLite**, and **Bootstrap 5**.

---

## ✨ Key Features

- **Traveler Experience**: Browse curated stays (*Beachfront*, *Luxury*, *Amazing*), explore multi-image galleries, filter properties, and read/submit real guest reviews.
- **Interactive Reservation Engine**: Real-time stay duration calculation, check-in/out date validation, and user reservation tracking.
- **Multi-Method Payment Gateway**: Simulated checkout supporting **Credit/Debit Card**, **UPI / QR Code**, and **Net Banking** with automated card detection and unique transaction reference generation.
- **Digital Tax Invoice & Receipts**: Print-to-PDF ready tax invoices with itemized billing breakdowns and "PAID IN FULL" verification badges.
- **Instant Cancellations & Refunds**: Self-service booking cancellation with automated 100% refund status updates.
- **Admin Management Console (`/admin`)**: Analytics dashboard tracking Total Revenue, Bookings, Active Rooms, and Registered Users with full CRUD controls for hotel listings.

---

## 🛠️ Tech Stack

- **Backend**: Python 3.10+, Flask 3.1+, Flask-SQLAlchemy (SQLite ORM)
- **Security & Authentication**: Flask-Login, Flask-Bcrypt
- **Frontend**: HTML5, CSS3, Jinja2, Bootstrap 5.3, Font Awesome 6.4

---

## ⚡ Quickstart Guide

1. **Activate the Virtual Environment**:
   ```bash
   cd Online_Hotel_Booking_App
   source venv/bin/activate
   ```

2. **Run the Application**:
   ```bash
   python app.py
   ```

3. **Launch in Browser**:
   Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

---

## 🔑 Default Admin Credentials

- **Email**: `admin@gmail.com`
- **Password**: `admin123`
- **Admin Dashboard**: [http://127.0.0.1:5000/admin](http://127.0.0.1:5000/admin)

---

## 📁 Project Structure

```text
Online_Hotel_Booking_App/
├── app.py              # Core Flask App (Models, Routes, Auth, Booking Engine, Admin)
├── seed_database.py    # Database schema creator & seed script
├── requirements.txt    # Python dependencies
├── website.db          # SQLite Database
├── static/             # Stylesheets & image assets
└── templates/          # Jinja2 templates (Checkout, Receipt, Admin, Search, etc.)
```
