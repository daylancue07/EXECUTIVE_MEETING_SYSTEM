# Executive Meeting System

A role-based app that helps an organization request, coordinate and approve meetings with its executives. Requesters submit meeting requests, secretaries review and schedule them, and executives give the final decision. Status tracking, a shared calendar, messaging and push notifications keep everyone up to date.

Built with **Flutter**, **Flask** and **MySQL**, with **Firebase Cloud Messaging** for notifications.

---

## Features

| Role | What they can do |
|---|---|
| **Requester** | Submit meeting requests, track their status, and message other participants |
| **Secretary** | Review incoming requests, approve or decline them, propose new times for rejected meetings, and forward meetings to the executive |
| **Boss / Executive** | Confirm or reject secretary-approved meetings, view the meeting calendar, and track completed meetings |
| **Admin** | Create and manage users, change roles, deactivate or reactivate accounts, and view all appointments |

**Also included:** in-app chat, push notifications on status changes, and hashed passwords.

## How a meeting moves through the system

```
Requester submits ─▶ Secretary reviews ─▶ Executive confirms
                          │                      │
                          ▼                      ▼
                     Declined /             Rejected ─▶ Secretary
                   new time proposed                   coordinates a new time
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Flutter (Dart) |
| Backend | Python, Flask, Flask-SQLAlchemy, Flask-CORS |
| Database | MySQL |
| Auth | Flask-Bcrypt password hashing |
| Notifications | Firebase Cloud Messaging (FCM) |

## Project structure

```
executive_system/
├── backend/          # Flask API (app.py), seed and helper scripts
├── frontend/         # Flutter app
│   └── lib/          # Pages, role dashboards, notification service
└── database.sql      # MySQL schema
```

## Running it locally

**Requirements:** Python 3.11+, MySQL, Flutter SDK, and an Android emulator or device.

### 1. Create the database
```bash
mysql -u root -p < executive_system/database.sql
```
Or open `database.sql` in MySQL Workbench and run it.

### 2. Configure the backend
In `executive_system/backend/app.py`, set the MySQL username, password, host and database name to match your setup.

For push notifications, download a Firebase **service account key** (Firebase Console → Project settings → Service accounts) and save it as `executive_system/backend/serviceAccountKey.json`.

> ⚠️ **Never commit `serviceAccountKey.json`.** It is listed in `.gitignore`.

### 3. Start the backend
```powershell
cd executive_system\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install Flask Flask-SQLAlchemy Flask-Cors Flask-Bcrypt PyMySQL firebase-admin
python app.py
```

### 4. Point the app at the backend
In `executive_system/frontend/lib/api_config.dart`, set `ApiConfig.baseUrl`:
- **Android emulator:** `http://10.0.2.2:5000`
- **Physical phone:** `http://<your-computer's-LAN-IP>:5000` (same Wi-Fi network)

### 5. Run the app
```bash
cd executive_system/frontend
flutter pub get
flutter run
```

## Team

Built by BS Information Technology students of **Leyte Normal University**:

- **Daylan S. Cue Kim Dit** · [GitHub](https://github.com/daylancue07) · cuekimdit.daylan@gmail.com
- **Markkent T. Cabradilla**
- **Trisha Mae Empillo**

---

© 2026 Daylan S. Cue Kim Dit, Markkent T. Cabradilla and Trisha Mae Empillo. All rights reserved.
