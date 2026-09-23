# BashaShareBD

## Overview

**BashaShareBD** is a web-based accommodation-sharing system developed to help users find and share accommodation in Bangladesh.

The system provides a centralized platform where users can register, log in, add accommodation listings, view available accommodations, and search for listings by location. An admin can manage listings by approving or rejecting them.

The project also includes automated system testing using **Selenium WebDriver and pytest**.

---

## Problem Statement

Finding suitable accommodation in Bangladesh can be difficult because accommodation information is often scattered across different sources. Users may also find it difficult to search for accommodation according to their preferred location and rent.

BashaShareBD aims to provide a simple and organized platform for sharing and searching accommodation information.

---

## Objectives

The main objectives of BashaShareBD are to:

* Provide a centralized accommodation-sharing platform.
* Allow users to register and securely log in.
* Allow users to add accommodation listings.
* Allow users to view and search available accommodations.
* Provide administrators with listing management functionality.
* Implement basic authentication and access control.
* Test major system functionalities using automated Selenium testing.

---

## Key Features

### User Features

* User registration
* Duplicate email validation
* Password validation
* Secure password hashing
* User login
* Session-based authentication
* User dashboard
* Add accommodation listing
* View approved accommodations
* Search accommodations by location
* Logout

### Admin Features

* Admin authentication
* Admin panel
* View pending listings
* Approve listings
* Reject listings
* Access control for admin functionality

---

## Technologies Used

| Technology             | Purpose                           |
| ---------------------- | --------------------------------- |
| **Python**             | Main programming language         |
| **Flask**              | Backend web framework             |
| **HTML**               | Webpage structure and forms       |
| **SQLite**             | Database                          |
| **SQLAlchemy**         | Database ORM                      |
| **Werkzeug**           | Password hashing and security     |
| **Selenium WebDriver** | Browser automation and testing    |
| **pytest**             | Automated test execution          |
| **Google Chrome**      | Browser used for Selenium testing |

---

## System Architecture

The project follows a simple web application architecture:

```text
User
  |
  v
HTML Web Pages
  |
  v
Flask Application
  |
  v
SQLAlchemy ORM
  |
  v
SQLite Database
```

For automated testing:

```text
pytest
   |
   v
Selenium WebDriver
   |
   v
Google Chrome
   |
   v
BashaShareBD Web Application
```

---

## Database

The application uses SQLite with two main models.

### User Model

The `User` model stores:

* `id`
* `name`
* `email`
* `phone`
* `password`
* `role`
* `trust_score`

### Listing Model

The `Listing` model stores:

* `id`
* `title`
* `location`
* `rent`
* `description`
* `status`
* `owner_id`

The `owner_id` connects a listing with the user who created it.

---

## Main Application Routes

| Route                 | Function             |
| --------------------- | -------------------- |
| `/`                   | Homepage             |
| `/register`           | User registration    |
| `/login`              | User login           |
| `/dashboard`          | User dashboard       |
| `/add-listing`        | Add accommodation    |
| `/listings`           | View/search listings |
| `/admin`              | Admin panel          |
| `/admin/approve/<id>` | Approve listing      |
| `/admin/reject/<id>`  | Reject listing       |
| `/logout`             | Logout               |

---

## Listing Workflow

```text
User Login
    |
    v
Add Listing
    |
    v
Enter Title, Location, Rent & Description
    |
    v
Validation
    |
    v
Save to Database
    |
    v
Redirect to Listings
```

The current implementation saves newly created listings with an **approved** status so that they can immediately appear on the listings page.

---

## Testing

The project uses **pytest and Selenium WebDriver** for automated system testing.

### Test Cases

The test suite covers:

* Homepage loading
* Valid login
* Invalid password login
* User registration
* Add listing
* View listings
* Search listing
* Logout
* Dashboard access without login
* Add listing access without login
* Admin access

### Testing Approach

The main testing approach is **system testing** through browser automation.

The tests simulate real user actions such as:

```text
Open Website
     ↓
Login
     ↓
Navigate to Feature
     ↓
Enter Data
     ↓
Submit
     ↓
Verify Result
```

Screenshots are also captured during selected Selenium tests as evidence of test execution.

---

## Functional Requirements

The system provides the following functional requirements:

* Users can register.
* Users can log in and log out.
* Users can access the dashboard after authentication.
* Users can add accommodation listings.
* Users can view approved listings.
* Users can search listings by location.
* Admins can approve listings.
* Admins can reject listings.
* Unauthorized users are redirected to the login page.
* Invalid login credentials are rejected.

---

## Non-Functional Requirements

The project also considers:

* **Security:** Password hashing and session-based authentication.
* **Usability:** Simple forms and navigation.
* **Reliability:** Input validation and database operations.
* **Maintainability:** Separate application routes, templates and test files.
* **Testability:** Automated Selenium and pytest testing.
* **Data Integrity:** Required fields and unique user email addresses.

---

## Project Structure

```text
BashaShareBD/
│
├── instance/
│   └── bashashare.db
│
├── screenshots/
│   └── # Test screenshots generated during Selenium testing
│
├── static/
│   └── # CSS, images, and other static files
│
├── templates/
│   ├── add_listing.html
│   ├── admin.html
│   ├── base.html
│   ├── dashboard.html
│   ├── index.html
│   ├── listings.html
│   ├── login.html
│   └── register.html
│
├── tests/
│   ├── __pycache__/
│   ├── __init__.py
│   ├── test_admin.py
│   ├── test_home.py
│   ├── test_listing.py
│   ├── test_login.py
│   ├── test_register.py
│   └── test_security.py
│
├── app.py
├── requirements.txt
└── README.md
```

### Folder and File Description

| Folder/File              | Description                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `app.py`                 | Main Flask application containing routes, database models, authentication, listing management, and admin functions |
| `instance/bashashare.db` | SQLite database storing users and accommodation listings                                                           |
| `templates/`             | HTML templates used to create the application's web pages                                                          |
| `static/`                | Static resources such as CSS, images, and other frontend files                                                     |
| `tests/`                 | Automated Selenium and pytest test cases                                                                           |
| `test_admin.py`          | Tests for admin-related functionality and access control                                                           |
| `test_home.py`           | Tests for the homepage                                                                                             |
| `test_listing.py`        | Tests for adding, viewing, and searching listings                                                                  |
| `test_login.py`          | Tests for valid and invalid login functionality                                                                    |
| `test_register.py`       | Tests for user registration                                                                                        |
| `test_security.py`       | Tests for authentication and unauthorized access                                                                   |
| `screenshots/`           | Stores screenshots captured during automated Selenium testing                                                      |
| `requirements.txt`       | Contains the Python dependencies required to run the project                                                       |
| `README.md`              | Project documentation                                                                                              |

```

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd BashaShareBD
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

For Git Bash on Windows:

```bash
source .venv/Scripts/activate
```

### 4. Install dependencies

```bash
pip install flask flask-sqlalchemy werkzeug selenium pytest
```

### 5. Run the application

```bash
python app.py
```

The application will run at:

```text
http://127.0.0.1:5000
```

---

## Running Tests

Make sure the Flask application is running first.

Run all tests:

```bash
pytest tests -v -s
```

Run the listing test specifically:

```bash
pytest tests/test_listing.py::test_add_listing -v -s
```

---

## Example Test Output

A successful test run displays results similar to:

```text
PASSED
```

The test suite checks both normal user functionality and restricted-access scenarios.

---

## Security

The project implements basic security mechanisms including:

* Password hashing using Werkzeug.
* Session-based authentication.
* Login checks for protected routes.
* Role-based admin access.
* Unauthorized access redirection.
* Unique email validation during registration.

---

## Limitations

The current academic version has some limitations:

* SQLite is used as the database, which is suitable for a small project but not intended for large-scale deployment.
* The application has basic authentication rather than advanced authentication mechanisms.
* Search functionality currently focuses on accommodation location.
* The system does not include online payment or booking functionality.
* Automated testing focuses mainly on functional and access-control scenarios.

---

## Future Improvements

Possible future improvements include:

* Advanced search and filtering.
* Accommodation image upload.
* User reviews and ratings.
* Online booking functionality.
* Real-time availability.
* Email notifications.
* More advanced security mechanisms.
* Deployment using a production database and web server.

---

## Project Team

**BashaShareBD** was developed as a Software Quality and Testing project with contributions in:

* Web application development
* Automated testing
* Debugging
* Documentation
* Test verification

---

## Conclusion

BashaShareBD provides a simple web-based solution for sharing and searching accommodation information. The application combines Flask, SQLite and SQLAlchemy for development and uses Selenium with pytest to verify important system functionalities and access-control scenarios.
