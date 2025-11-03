Mini Enterprise E-Commerce Application
Overview
A full-featured e-commerce web application built with Flask and SQLite that supports multiple user roles (Customer, Seller, Admin) with comprehensive e-commerce functionality.

Features
🛍️ Core E-Commerce Features
User registration and authentication with secure password hashing

Product catalog with categories and stock management

Shopping cart with add/remove functionality

Order processing and order history

Responsive web design with professional UI

👥 Multi-Role System
Customers: Browse products, add to cart, place orders, view order history

Sellers: Manage their own products, view sales reports, track orders

Admins: Full system access, manage all products and users, view overall sales reports

📊 Administrative Features
Inventory management system

Sales reporting and analytics

User management capabilities

Product management (add, edit, delete)

Technology Stack
Backend: Python, Flask

Database: SQLite

Frontend: HTML5, CSS3, Jinja2 templating

Security: Password hashing with SHA-256

Styling: Custom CSS with professional design

Installation & Setup
Prerequisites
Python 3.7 or higher

pip (Python package manager)

Step-by-Step Installation
Create project directory

bash
mkdir ecommerce-app
cd ecommerce-app
Set up virtual environment

bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
Install required dependencies

bash
pip install flask
Create project structure

text
ecommerce-app/
├── app.py
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── products.html
│   ├── cart.html
│   ├── orders.html
│   ├── admin_dashboard.html
│   ├── admin_products.html
│   ├── admin_add_product.html
│   ├── admin_edit_product.html
│   ├── seller_dashboard.html
│   ├── seller_products.html
│   ├── seller_add_product.html
│   ├── seller_edit_product.html
│   └── seller_orders.html
├── static/
│   └── style.css
└── requirements.txt
Download and place all provided files in the appropriate directories

Run the application

bash
python app.py
Access the application
Open your web browser and go to http://localhost:5000

Default Login Credentials
Admin Account:

Username: admin

Password: admin123

Customer Accounts: Register through the application

Seller Accounts: Register through the application (select "Seller" during registration)

Usage Guide
For Customers
Register a new account or login with existing credentials

Browse products in the catalog

Add products to your shopping cart

Proceed to checkout to place orders

View your order history

For Sellers
Register a seller account (select "Seller" during registration)

Add products to your inventory

Manage product listings (edit, delete)

View sales reports and order history

For Admins
Login with admin credentials

Manage all products in the system

View comprehensive sales reports

Monitor overall system performance

Project Structure
text
ecommerce-app/
├── app.py                 # Main Flask application
├── ecommerce.db           # SQLite database (auto-generated)
├── requirements.txt       # Python dependencies
├── static/
│   └── style.css         # CSS stylesheet
└── templates/
    ├── base.html         # Base template with navigation
    ├── index.html        # Home page
    ├── login.html        # Login form
    ├── register.html     # Registration form
    ├── products.html     # Product catalog
    ├── cart.html         # Shopping cart
    ├── orders.html       # Order history
    ├── admin_dashboard.html      # Admin dashboard
    ├── admin_products.html       # Admin product management
    ├── admin_add_product.html    # Add product form (admin)
    ├── admin_edit_product.html   # Edit product form (admin)
    ├── seller_dashboard.html     # Seller dashboard
    ├── seller_products.html      # Seller product management
    ├── seller_add_product.html   # Add product form (seller)
    ├── seller_edit_product.html  # Edit product form (seller)
    └── seller_orders.html        # Seller order view

Common Issues
TemplateNotFound error: Ensure all template files are in the templates/ directory

Database errors: Delete the ecommerce.db file and restart the application

Port already in use: Change the port in app.py or stop other applications using port 5000

Debug Mode
For development, enable debug mode by setting debug=True in the app.run() call at the end of app.py.

Future Enhancements
Payment gateway integration

Email notifications

Product reviews and ratings

Advanced search and filtering

Image upload for products

Order tracking system

License
This project is licensed under the MIT License.