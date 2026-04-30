PropManager: Boarding House Management System

A comprehensive web-based property management system built with Django. 
It is designed to help property owners manage tenants, rooms, payments, 
and maintenance requests efficiently using an automated and user-friendly platform.

Table of Contents
Overview
Features
System Requirements
Installation
Running the Application
User Roles
Application Modules
Project Structure
Configuration


https://github.com/your-repo/propmanager 2/8


Overview

PropManager is a full-stack Django web application developed to simplify 
the management of boarding houses, apartments, and rental properties.

It allows property owners to manage listings, monitor tenants, automate billing, 
and track maintenance requests, while tenants can easily view their information 
and interact with the system.


Features

Core Features

Role-based authentication (Owner & Tenant)
Modern glassmorphism UI design
Secure login system

Property Management
Property listings with room details
Room availability tracking
Public storefront for browsing

Tenant Management
Tenant profile storage
Room assignment system
Tenant monitoring

Payment System
Automated monthly billing
Payment tracking
Status monitoring (paid, unpaid, overdue)

Maintenance System
Request submission with photo upload
Issue tracking
Resolution updates

Admin Dashboard
Financial tracking
Charts and analytics
Due date alerts


https://github.com/your-repo/propmanager 3/8


Additional Features

Inquiry system for potential tenants
Advanced search and filtering
Responsive design (mobile-friendly)


System Requirements

Requirement        Version
Python             3.10 or higher
Django             4.x or higher
Database           SQLite (default)
Browser            Chrome, Edge, Firefox

Recommended:
4GB RAM minimum
1GB free disk space


Installation

1. Clone or download the project

git clone <repository-url>
cd propmanager

2. Create a virtual environment

python -m venv venv

3. Activate the virtual environment

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

4. Install dependencies

pip install -r requirements.txt


https://github.com/your-repo/propmanager 4/8


5. Run database migrations

python manage.py migrate

6. Create an admin account

python manage.py createsuperuser


Running the Application

Development Server

1. Activate your virtual environment
2. Run the server:

python manage.py runserver

3. Open your browser:

http://127.0.0.1:8000/

Admin Panel

http://127.0.0.1:8000/admin/


User Roles

Role        Permissions

Owner
Full system access
Manage properties, tenants, payments, and maintenance

Tenant
View room details
Track payments
Submit maintenance requests


https://github.com/your-repo/propmanager 5/8


Application Modules

Properties (/properties/)
Handles property listings and room management
Controls availability and display of units

Tenants (/tenants/)
Stores tenant information
Manages room assignments

Payments (/payments/)
Handles billing system
Tracks monthly dues and payment status

Maintenance (/maintenance/)
Manages repair requests
Tracks issues and updates status

Core (/core/)
Authentication system
Role-based access control
Security and session handling


https://github.com/your-repo/propmanager 6/8


Project Structure

propmanager/
├── backend/              # Main Django settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── properties/           # Property module
├── tenants/              # Tenant module
├── payments/             # Payment module
├── maintenance/          # Maintenance module
├── core/                 # Authentication & system core
├── templates/            # HTML templates
├── static/               # CSS, JS, images
├── media/                # Uploaded files
├── manage.py
└── db.sqlite3            # Database


Configuration

Key Settings (backend/settings.py)

Setting               Description

DEBUG                 Set to False in production
ALLOWED_HOSTS         Configure domain access
DATABASE              SQLite (default)
SESSION_COOKIE_AGE    Session timeout duration


https://github.com/your-repo/propmanager 7/8


Support

Documentation Files

File                     Description

SETUP_GUIDE.md           Installation guide
SYSTEM_OVERVIEW.md       System explanation
ARCHITECTURE.md         System structure
USER_GUIDE.md           User instructions


Version History

Version 1.0 - Initial Release

Property management system
Tenant management
Automated billing system
Maintenance tracking
Dashboard analytics


License

This system is developed for academic purposes.
All rights reserved.


https://github.com/your-repo/propmanager

Contributors
1 contributor
Hudson Davie Gacer


Languages

HTML   60%
Python 30%
JavaScript 7%
CSS    3%
