================================================================================
                    FABLE - ONLINE HOTEL BOOKING APP
================================================================================

A modern, full-stack online hotel & property reservation platform built with 
Python, Flask, SQLite, and Bootstrap 5.

--------------------------------------------------------------------------------
1. KEY FEATURES
--------------------------------------------------------------------------------
• Traveler Experience: Browse curated stays (Beachfront, Luxury, Amazing), view 
  multi-image galleries, filter properties, and read real guest reviews.
• Interactive Booking Engine: Real-time night & cost calculation, check-in/out 
  validation, and automated reservation management.
• Multi-Method Payment Gateway: Simulated checkout supporting Credit/Debit Card, 
  UPI / QR Code, and Net Banking with unique transaction ID generation.
• Digital Tax Invoice & Receipts: PDF/Print-ready tax invoices with itemized 
  breakdowns and "PAID IN FULL" verification stamps.
• Cancellations & Refunds: One-click booking cancellation with automated 100% 
  instant refund processing.
• Admin Management Console (/admin): KPI dashboard (Revenue, Bookings, Active 
  Rooms, Users), full Hotel Catalog CRUD, and transaction auditing.

--------------------------------------------------------------------------------
2. TECH STACK
--------------------------------------------------------------------------------
• Backend  : Python 3.10+, Flask 3.1+, Flask-SQLAlchemy (SQLite ORM)
• Security : Flask-Login, Flask-Bcrypt (Password Hashing)
• Frontend : HTML5, CSS3, Jinja2, Bootstrap 5.3, Font Awesome 6.4

--------------------------------------------------------------------------------
3. QUICKSTART GUIDE
--------------------------------------------------------------------------------
1. Navigate to directory & activate virtual environment:
   cd Online_Hotel_Booking_App
   source venv/bin/activate

2. Start the application:
   python app.py

3. Open in browser:
   http://127.0.0.1:5000/

--------------------------------------------------------------------------------
4. DEFAULT CREDENTIALS
--------------------------------------------------------------------------------
• Admin Account : Email: admin@gmail.com   | Password: admin123
• Console URL   : http://127.0.0.1:5000/admin

--------------------------------------------------------------------------------
5. PROJECT STRUCTURE
--------------------------------------------------------------------------------
Online_Hotel_Booking_App/
├── app.py              # Main Flask application (Routes, Models, Auth & Admin)
├── seed_database.py    # Database initialization & sample data seeder
├── website.db          # SQLite database
├── requirements.txt    # Dependencies
├── static/             # CSS stylesheets, branding, and showcase photography
└── templates/          # Jinja2 HTML templates (Booking, Receipt, Admin, etc.)
================================================================================
