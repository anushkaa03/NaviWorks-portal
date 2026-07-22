*NaviWorks*- The name NaviWorks combines "Navi" from Navikenz with "Works", representing the organization's internal products, AI solutions, dashboards, and digital tools. It reflects the portal's purpose as a centralized platform where employees can easily discover and access all internal solutions in one place.


## Overview

**Naviworks – Internal Solutions Portal** is a web-based application designed for internal use within **Navikenz**. It serves as a centralized platform where employees can discover, explore, and access company-built data products, AI solutions, dashboards, and business accelerators.

The portal also provides an administrative interface for managing users, reviewing access requests, and maintaining the solution catalog.

> **Note:** This project is currently a frontend prototype built with HTML, CSS, and JavaScript. All data is stored in the browser using `localStorage`, making it easy to demonstrate functionality without requiring a backend.

---

# Features

## User Features

* Secure login interface (prototype authentication)
* Access request workflow for new users
* Browse all available internal solutions
* Featured solutions section
* Search solutions by keyword
* Filter solutions by status
* Sort solutions by:

  * Featured
  * Name (A–Z)
  * Name (Z–A)
  * Newest
* Detailed solution information modal
* Contact solution owner via email
* Open solution directly from the portal

---

## Admin Features

Administrators have access to an additional dashboard that allows them to manage the portal.

### Access Request Management

* View pending access requests
* Approve requests
* Reject requests

### User Management

* Add authorized users
* Grant or remove admin privileges
* Revoke user access
* Reapprove revoked users
* Remove users

### Solution Management

* Add new solutions
* Edit existing solutions
* Delete solutions
* Mark solutions as Featured
* Configure:

  * Status
  * Description
  * Technologies
  * Contact details
  * Solution URL

---

# Technology Stack

* HTML5
* CSS3
* Vanilla JavaScript (ES6)
* Browser LocalStorage

No external frameworks or libraries are required.

---

# Project Structure

```
project/
│
├── index.html
│
├── CSS
│   └── Embedded inside index.html
│
├── JavaScript
│   └── Embedded inside index.html
│
└── LocalStorage
    ├── Users
    ├── Access Requests
    ├── Solutions
    └── Current Session
```

---

# Authentication

The current implementation provides a prototype authentication mechanism.

* User login is based on approved email addresses.
* Password validation is not implemented.
* User roles are determined automatically.
* Admin access is controlled through predefined admin accounts.

### Production Recommendation

Replace the prototype authentication with:

* Microsoft Entra ID (Azure AD)
* MSAL.js
* Backend token validation
* Secure role-based authorization

---

# Data Storage

The application stores data in the browser using LocalStorage.

Stored collections include:

* Users
* Access Requests
* Solutions
* Logged-in User
* Application Version

No database is required for the prototype.

---

# Solution Information

Each solution contains:

* Name
* Status
* Short Description
* Detailed Description
* Problem Statement
* Key Features
* Business Value
* Target Users
* Technology Stack
* Contact Person
* Contact Email
* Solution URL
* Featured Flag

---

# Current Sample Solution

The project includes one preconfigured solution:

**HR Analytics Dashboard**

Features include:

* Workforce analytics
* Attrition analysis
* Recruitment insights
* Learning & Development metrics
* Workforce planning
* Talent Management
* Microsoft Copilot powered HR Bot
* Power BI dashboards

---

# User Workflow

1. Open the portal.
2. Login using an approved account.
3. Browse available solutions.
4. Search or filter solutions.
5. View solution details.
6. Open the solution.
7. Contact the product owner if required.

If the user is not authorized:

1. Submit an Access Request.
2. Wait for administrator approval.
3. Login after approval.

---

# Admin Workflow

1. Login using an administrator account.
2. Open the Admin Dashboard.
3. Review pending requests.
4. Approve or reject users.
5. Manage authorized users.
6. Add or edit solutions.
7. Update solution information.
8. Publish changes.

---

# Running the Project

Since this is a static web application:

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Navigate to the project folder.

```bash
cd project-folder
```

3. Open the HTML file in any modern browser.

or use VS Code Live Server:

```bash
Right Click → Open with Live Server
```

No installation or build process is required.

---

# Future Enhancements

* Backend integration
* Microsoft Entra ID authentication
* Database support (SQL Server/MySQL/PostgreSQL)
* REST API
* Role-based access control
* Audit logging
* Analytics dashboard
* Email notifications
* File uploads
* Solution categories
* Favorites
* User activity tracking
* Dark mode
* Responsive mobile support
* Azure deployment

---

# Browser Support

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

---

# License

This project is intended for **internal organizational use** within **Navikenz**.

---

# Author

Developed as part of the **Naviworks – Internal Solutions Portal** project for Navikenz.
