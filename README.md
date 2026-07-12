# 🏢 Smart Roomie

Smart Roomie is a comprehensive hostel management and room allocation system designed to streamline the process of matching students to their preferred accommodation. It offers an intuitive interface for students to apply for rooms and a powerful administrative dashboard to manage allocations efficiently.

## ✨ Key Features

### For Students
- **Easy Application Form**: Streamlined form to submit hostel applications.
- **Room Preferences**: Ability to select room types (e.g., AC or Non-AC).
- **Status Tracking**: Real-time status updates on room allocation.

### For Administrators
- **Centralized Dashboard**: A single view to manage all hostel applications.
- **Automated Matching Engine**: An intelligent algorithm that pairs students to rooms based on their submitted preferences.
- **Manual Overrides**: Admins can manually assign or reassign rooms as necessary.
- **Database Tools**: Scripts to verify database integrity and generate mock data for testing.

## 🛠️ Technology Stack

- **Backend**: Python, FastAPI (served via Uvicorn).
- **Database**: SQLite (managed via SQLAlchemy or native sqlite3 wrappers).
- **Frontend**: Vanilla HTML5, CSS3, and JavaScript. No heavy frontend frameworks to ensure fast loading times.
- **Scripts**: `generate-test-data.py` for mocking and `check_database.py` for debugging.

## 📂 Project Structure

```text
/smart-roomie
├── backend/
│   ├── app/
│   │   ├── __init__.py        # Package initialization
│   │   ├── database.py        # Database connection & querying logic
│   │   ├── main.py            # FastAPI application entry point
│   │   ├── matching.py        # Algorithmic matching for students to rooms
│   │   ├── models.py          # Data structures / ORM models
│   │   └── requirements.txt   # Python dependencies
│   └── smartroomie.db         # SQLite database file
├── frontend/
│   ├── assests/               # Contains main.js and styles.css
│   ├── index.html             # Student application portal
│   └── admin.html             # Administrative dashboard
├── check_database.py          # Diagnostics tool for database state
└── generate-test-data.py      # Generates mock data for development
```
