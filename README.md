# Patient Health Record (PHR) System — Python OOP + PostgreSQL + PyQt6

A complete, Digital Public Goods (DPG)-aligned desktop **Patient Health Record (PHR) System** built with **Python**, **PostgreSQL**, and **PyQt6**.

## PROJECT FOLDER  STRUCTURE 

```Text
patient_health_record_system/
├── database/
│   ├── schema.sql              # Tables, CASCADE FKs, CHECK constraints, Indexes, Views, Triggers & Seeds
│   └── seed.sql                # Standalone idempotent seed script (20 clinics, 24 patients, 28 encounters)
├── phr_system/
│   ├── __init__.py
│   ├── models.py               # ABC interface, Encapsulation, Single/Hierarchical/Mixin Inheritance, Polymorphism
│   ├── data_structures.py      # In-memory dict, list, and immutable tuple structures
│   ├── repository.py           # Parameterized PostgreSQL repository (tables, views, audit logs)
│   └── gui.py                  # Multi-tab PyQt6 desktop interface (Patients, Encounters, Views & Audit)
├── main.py                     # Application entry point
├── requirements.txt            # Python dependencies
├── .env.example                # Environment variable template (no hardcoded secrets)
├── .gitignore                  # Git exclusions
├── LICENSE                     # MIT Open Source License (DPG requirement)
└── README.md                   # Documentation & Hardcopy Submission Guide
```

## RUBRIC Coverage Matrix

| Rubric Area | Implementation Details |
| :--- | :--- |
| **Classes & Objects (15 pts)** | `ClinicalEntity`, `AuditTrailMixin`, `Patient`, `OutpatientRecord`, `InpatientRecord`, `ClinicalEncounter` with instance, `@classmethod` (`from_db_row`), and `@staticmethod` (`is_valid_patient_id`) methods. |
| **Data Structures (10 pts)** | `PatientDirectory` uses `dict` (`_patients_by_id`, `_encounters_by_patient`) for O(1) lookup, `list` (`_patient_order`) for ordered filtering, and `tuple` (`VITAL_NORMAL_RANGES`, `metrics_snapshot_tuple()`) for immutable data. |
| **Encapsulation, Inheritance & Polymorphism (15 pts)** | Private `__patient_id` and protected `_full_name`, `_blood_group`, `_risk_status` with `@property`/setters; `Patient(AuditTrailMixin, ClinicalEntity)` + hierarchical `OutpatientRecord` & `InpatientRecord` overriding `care_summary()` and `patient_category` via `super()`. |
| **GUI Development — PyQt6 (15 pts)** | 3-tab `PHRMainWindow` with validated forms, live search & risk filter, `QTableWidget` views, CRUD buttons, and cascade confirmation prompts. |
| **Database Integration — PostgreSQL (15 pts)** | Normalized schema (`clinics`, `patients`, `clinical_encounters`, `audit_logs`), `ON UPDATE CASCADE` / `ON DELETE CASCADE`, `CHECK` constraints, indexes, 2 SQL views (`vw_patient_clinical_summary`, `vw_high_risk_patients`), and 3 PL/pgSQL trigger functions. |
| **Digital Public Goods Standards (5 pts)** | MIT open-source license, `.env` credential hygiene, data minimization, accessible UI labels, and reproducible SQL setup. |

## Setup & Execution

1. **Create PostgreSQL Database:**
   ```sql
   CREATE DATABASE patient_health_records_db;
   ```
2. **Install Python Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Configure Environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your PostgreSQL host, port, user, and password
   ```
4. **Run the Application:**
   ```bash
   python main.py
   ```
   *(On startup, `HealthRecordRepository.initialize_database()` automatically runs `database/schema.sql` to create all tables, cascades, views, triggers, and pre-populate **20 clinics**, **24 patients**, **28 clinical encounters**, and **24+ trigger-generated audit logs**.)*

## Login, Roles & Display Modes

The app now opens on a **sign-in screen**; nothing is accessible without a valid password.

| Username | Password | Role | Permissions |
| :--- | :--- | :--- | :--- |
| `admin` | `Admin@PHR2026` | Administrator | Full access, including deleting patients/encounters |
| `clinician` | `Clinic@PHR2026` | Clinician | Add/update/view; **cannot delete** |

- Passwords are stored as salted PBKDF2-SHA256 hashes in `users.json` (auto-created on first run, git-ignored). **Change the defaults before real use** by deleting `users.json` and editing `DEFAULT_ACCOUNTS` in `phr_system/auth.py` (or replace the hashes).
- 5 failed attempts lock the sign-in button for 30 seconds.
- **Display mode** choices (on the login screen and top-right of the main window, remembered between runs): System Default, Day Mode (Light), Night Mode (Dark), High Contrast.
- `Log out` returns to the sign-in screen.

|Name|.              |   id number|
Nyakeh J. Magbity.   905005893
BABATUNDE BANGURA.   905005464 
JOSHUA S L JONES.    905006421
