================================================================================
                    FABLE - ONLINE HOTEL BOOKING APPLICATION
================================================================================

TABLE OF CONTENTS
-----------------
1. Project Overview & Architecture
2. Key Features & Enterprise Capabilities
3. Payment Gateway & Invoicing System
4. Tech Stack & Prerequisites
5. Project Structure
6. Database Models & Schema
7. Installation & Quickstart Guide
8. Default Accounts & Credentials
9. Database Seeding
10. Application Routes & HTTP Endpoints Reference
11. Security, Configuration & Deployment Notes

================================================================================
1. PROJECT OVERVIEW & ARCHITECTURE
================================================================================
Fable is a full-featured, database-backed online hotel and property booking
application built with Python, Flask, and SQLite. It provides travelers with an
intuitive, luxury-inspired interface to browse hotels, explore multi-image
galleries, filter stays dynamically, process secure simulated payments,
calculate stay pricing in real time, and download formal tax invoices.

Administrators have access to a dedicated management dashboard to monitor
key performance metrics (KPIs), perform full CRUD on hotel catalogs, manage
user accounts, track customer booking statuses, and review transaction receipts.

================================================================================
2. KEY FEATURES & ENTERPRISE CAPABILITIES
================================================================================
* Simulated Multi-Method Payment Gateway:
  - Multi-tab payment options: Credit/Debit Card, UPI / QR Code, and Net Banking.
  - Card detection (Visa, Mastercard, RuPay, Amex) and simulated bank authorization.
  - Unique transaction reference generator (`TXN-FBL-YYYYMMDDHHMMSS-XXXX`).
  - Automated 100% instant refund on reservation cancellation.

* Digital Tax Invoice & Printable Receipt:
  - Formal digital invoice ([receipt.html](file:///Users/himanshi/Hotel_booking_app_Fable/Online_Hotel_Booking_App/templates/receipt.html)) with "PAID IN FULL" verification stamp.
  - Itemized billing statement with rates, nights, waived resort fees, and tax breakdown.
  - Print-to-PDF ready layout (`window.print()`).

* Real Booking & Reservation Engine:
  - Real database-backed reservations linked between User and Room.
  - Automatic stay duration calculation (nights) and total pricing computation.
  - Date validation (prevents check-outs before check-in or past dates).
  - Dedicated "My Bookings" dashboard with booking history, payment badges, and
    one-click cancellation.

* Reviews & Ratings System:
  - Genuine user ratings (1 to 5 stars) and review comments.
  - Real-time average rating calculation per property.

* Live Search & Multi-Filter Engine:
  - Multi-parameter search by Destination/Hotel Name, Max Price, Guest Capacity,
    and Category (Beachfront, Luxury, Amazing).
  - Real database queries dynamically populating category collections.

* Comprehensive Admin Dashboard (/admin, /data):
  - KPI Analytics: Total Revenue, Total Bookings, Active Rooms, and Registered Users.
  - Hotel Catalog CRUD: Add new hotels with amenities, edit existing listings,
    and remove properties directly from the web interface.
  - Bookings & Payment Auditing: Monitor all reservations, check transaction IDs,
    and update statuses (Confirmed, Cancelled, Completed).
  - User Directory: View, update, or remove customer accounts securely.

================================================================================
3. PAYMENT GATEWAY & INVOICING WORKFLOW
================================================================================
1. Selection: Traveler selects room and chooses check-in/out dates on `/confirm`.
2. Payment Method: Traveler selects Card, UPI, or Net Banking.
3. Authorization: On submit, animated banking overlay simulates gateway processing.
4. Completion: A unique transaction ID is generated, stored in DB, and the traveler
   is redirected to `/booking-receipt/<id>`.
5. Cancellation & Refund: When cancelled, `payment_status` flips to `Refunded`
   with an instant refund alert.

================================================================================
4. TECH STACK & PREREQUISITES
================================================================================
* Backend: Python 3.10+ / Flask >= 3.1.0
* ORM & Database: SQLite / Flask-SQLAlchemy >= 3.1.1 (SQLAlchemy >= 2.0.38)
* Security & Auth: Flask-Login >= 0.6.3, Flask-Bcrypt >= 1.0.1 (bcrypt >= 4.2.1)
* Templating: Jinja2 >= 3.1.5
* Frontend: HTML5, CSS3, Font Awesome 6.4, Bootstrap 5.3

================================================================================
5. PROJECT STRUCTURE
================================================================================
Online_Hotel_Booking_App/
│
├── app.py                   # Main Flask app (Models, Routes, RBAC, Payment & Booking)
├── seed_database.py         # Seed script with default and interactive modes
├── requirements.txt         # Python dependencies
├── website.db               # SQLite database
├── README.txt               # Complete technical guide & documentation
├── README.md                # Project markdown description
│
├── static/                  # Static assets & stylesheets
│   ├── styles.css           # Global application stylesheet
│   ├── logo.png             # Application branding
│   ├── logo_leaf.png        # Secondary icon
│   ├── img1.jpg - img4.jpg  # Showcase photography
│   └── type1.jpeg - type12.jpeg # Thumbnail categories
│
└── templates/               # Jinja2 HTML Templates
    ├── index.html           # Landing & login
    ├── register.html        # User registration
    ├── homepage.html        # Explore dashboard with search bar
    ├── amazing.html         # Featured stay catalog
    ├── beach.html           # Dynamic beachfront stays
    ├── luxury.html          # Dynamic luxury stays
    ├── rooms.html           # Room details, amenities, reviews, booking widget
    ├── confirm.html         # Payment Gateway checkout with Card/UPI/NetBanking
    ├── receipt.html         # Formal digital invoice with print/PDF capability
    ├── my_bookings.html     # User reservation history, payments & cancellation
    ├── data.html            # Admin management console (KPIs, Rooms, Bookings, Users)
    ├── search.html          # Dynamic multi-filter search interface
    ├── profile.html         # User profile & account controls
    ├── update.html          # Profile / User edit view
    ├── base2.html           # Base layout with responsive navigation & footer
    ├── contact.html         # Contact support
    ├── feedback.html        # Feedback submission
    ├── help.html            # Help & FAQ
    ├── terms.html           # Terms and privacy policy
    ├── about.html           # About Fable
    └── learn.html           # Informational guide

================================================================================
6. DATABASE MODELS & SCHEMA
================================================================================
1. User (`user` table):
   - id            : Integer, Primary Key, Autoincrement
   - name          : String(150), Required
   - email         : String(150), Unique, Required
   - password_hash : String(256), Required (Bcrypt encrypted)
   - mobile        : String(15), Required
   - age           : Integer, Optional
   - gender        : String(150), Optional
   - role          : String(50), Default 'user' ('admin' for administrators)
   - created_at    : DateTime

2. Room (`room` table):
   - id            : Integer, Primary Key, Autoincrement
   - hotel_name    : String(150), Required
   - price         : Float, Required (nightly rate in INR)
   - location      : String(150), Required
   - guests        : Integer, Default 2
   - category      : String(50), Default 'Amazing' (Beach, Luxury, Amazing)
   - amenities     : String(300), Comma-separated tags
   - description   : Text
   - image1 - 5    : String(500), Image URLs or static paths
   - created_at    : DateTime

3. Booking (`booking` table):
   - id            : Integer, Primary Key, Autoincrement
   - user_id       : Integer, Foreign Key -> user.id
   - room_id       : Integer, Foreign Key -> room.id
   - check_in      : String(50), Required (YYYY-MM-DD)
   - check_out     : String(50), Required (YYYY-MM-DD)
   - guests        : Integer, Default 1
   - nights        : Integer, Default 1
   - total_price   : Float, Required (calculated: nights * price)
   - status        : String(50), Default 'Confirmed' (Confirmed, Cancelled, Completed)
   - payment_method: String(50), Default 'Credit/Debit Card' (Card, UPI, NetBanking)
   - payment_status: String(50), Default 'Paid' (Paid, Refunded, Pending)
   - transaction_id: String(100), Unique transaction code
   - card_last4    : String(10), Last 4 digits of card
   - upi_id        : String(100), UPI ID (if paid via UPI)
   - created_at    : DateTime

4. Review (`review` table):
   - id            : Integer, Primary Key, Autoincrement
   - user_id       : Integer, Foreign Key -> user.id
   - room_id       : Integer, Foreign Key -> room.id
   - rating        : Integer, Default 5 (1 to 5)
   - comment       : Text, Required
   - created_at    : DateTime

================================================================================
7. INSTALLATION & QUICKSTART GUIDE
================================================================================
Step 1: Navigate to project directory
  cd /Users/himanshi/Hotel_booking_app_Fable/Online_Hotel_Booking_App

Step 2: Activate virtual environment
  source venv/bin/activate

Step 3: Run the application
  python app.py

Step 4: Open in browser
  http://127.0.0.1:5000/

================================================================================
8. DEFAULT CREDENTIALS
================================================================================
* Administrator:
  - Email   : admin@gmail.com
  - Password: admin123
  - Role    : admin
  - Console : http://127.0.0.1:5000/admin

================================================================================
9. APPLICATION ROUTES & HTTP ENDPOINTS REFERENCE
================================================================================
Route                     Method(s)    Auth Req.    Role Req.    Description
--------------------------------------------------------------------------------
/                         GET          No           -            Landing / Login
/register                 GET, POST    No           -            Registration
/login                    GET, POST    No           -            Authentication
/logout                   GET          Yes          -            Logout
/amazing                  GET          Yes          -            Featured Stays
/beach                    GET          Yes          -            Beachfront Stays
/luxury                   GET          Yes          -            Luxury Chalets
/search                   GET          Yes          -            Multi-filter Search
/rooms/<id>               GET          No           -            Room details & reviews
/rooms/<id>/review        POST         Yes          -            Submit room review
/confirm                  GET          Yes          -            Payment Gateway Checkout
/book                     POST         Yes          -            Authorize Payment & Book
/booking-receipt/<id>     GET          Yes          -            Digital Tax Invoice/Receipt
/my-bookings              GET          Yes          -            Reservation & Payment History
/cancel-booking/<id>      POST         Yes          -            Cancel & Refund Booking
/profile                  GET          Yes          -            User profile
/admin (or /data)         GET          Yes          Admin        Admin Management Console
/admin/rooms/add          POST         Yes          Admin        Add new room
/admin/rooms/edit/<id>    POST         Yes          Admin        Edit room details
/admin/rooms/delete/<id>  POST, GET    Yes          Admin        Delete room
/admin/bookings/status/<id> POST       Yes          Admin        Update booking status
================================================================================
