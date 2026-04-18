# mark-notification
sends  mark records to parents
Student Grading & SMS Notification System

Developer Documentation

1. System Overview

This is a standalone desktop application built with Python and PySide6. It is designed to allow teachers to calculate student exam marks across multiple sections, apply automated rule violation penalties, save records locally, and send formatted SMS notifications to parents containing the final grade breakdowns.

The application runs entirely offline for grading and saving records, requiring internet access only when dispatching the SMS payload via the Infobip API.

2. Technology Stack

Language: Python 3

GUI Framework: PySide6 (Qt for Python)

Database: SQLite3 (Built-in)

HTTP Client: requests module

SMS Gateway: Infobip REST API

3. Project Architecture

The system is built using a modular, decoupled architecture to separate the user interface, business logic, and database operations.

main.py: The application entry point. It initializes the database schema and launches the PySide6 event loop.

database.py: Handles all SQLite database connections, schema creation, schema migrations (ALTER TABLE), and CRUD operations.

ui.py: Contains all PySide6 code. Handles the login screen, the grading dashboard, dynamic section visibility, UI math calculations, and pop-up dialogs.

sms_service.py: Contains the formatting logic for the text messages and handles the POST requests to the Infobip API.

4. Database Schema

The system uses a single local SQLite file named school_data.db. It consists of two relational tables:

Table: students

Column

Type

Description

id

INTEGER

Primary Key (Auto-increment)

name

TEXT

Student's First Name

surname

TEXT

Student's Surname

parent_phone

TEXT

Parent's phone number (International format)

Table: marks

Column

Type

Description

id

INTEGER

Primary Key

student_id

INTEGER

Foreign Key linking to students.id

sec_a / sec_b / sec_c

INTEGER

Marks achieved per section

sec_a_max..._max

INTEGER

The maximum possible mark for that section

total_max

INTEGER

Sum of all maximum possible marks

penalty

INTEGER

Automatically calculated as 10% of achieved total

final_score

INTEGER

Total achieved minus penalty

5. Setup & Installation (Linux/Chromebook Environment)

Because this application relies on PySide6, specific Linux GUI libraries are required if running inside a ChromeOS Crostini container.

System Dependencies:

sudo apt update
sudo apt install python3-venv python3-pip libxcb-xinerama0 libxkbcommon-x11-0 libxcb-cursor0


Environment Setup:

python3 -m venv myenv
source myenv/bin/activate
pip install PySide6 requests


Run Application:
Ensure school.png (background image) is in the root directory.

python main.py


6. Important Developer Notes & Quirks

6.1. Chromebook PySide6 Garbage Collection Bug

CRITICAL: When running PySide6 on Wayland/Linux (Chromebooks), creating transient windows like QMessageBox or QDialog without a strong reference causes the Python garbage collector to crash the entire application when the pop-up closes.

The Fix: Never use standalone .exec() on temporary dialogs. Always bind the dialog to self first.

Example in codebase: Look at self._show_msg() and self.add_student_dialog in ui.py.

6.2. Penalty Logic

The penalty logic calculates a flat 10% deduction of the ACHIEVED total mark (not the maximum mark).

Example: If a student scores 40/50 and 40/50, the total achieved is 80. The 10% penalty deducts 8 marks. Final score: 72.

6.3. Infobip SMS Constraints

The current sms_service.py is configured with an Infobip Free Trial API key.

Constraint 1: Trial accounts can only send messages to verified phone numbers registered in the Infobip dashboard. Testing on random numbers will yield a 400 Bad Request or 401 Unauthorized HTTP error.

Constraint 2: Phone numbers must be formatted with the country code (e.g., +26377... or 26377...).

6.4. Authentication Setup

Currently, the authentication system is hardcoded for quick deployment.

File: ui.py -> _check_login()

Credentials: admin / admin123

Future Enhancement: Migrate these credentials into a hashed users table in the SQLite database.
