# Week 10 capstone — Student Records Management

## Problem
A small academic office needs a consistent way to register and view student records. Scattered files can make records difficult to find and duplicate admission numbers harder to detect.

## Proposed solution
An event-driven desktop application lets staff enter student details, select Save, receive validation feedback and view stored records.

## Functional requirements
1. Add a student with admission number, full name and course.
2. List registered students.
3. Reject blank required fields.
4. Prevent duplicate admission numbers.
5. Display useful success and error messages.

## Architecture
- **Presentation:** form, buttons, table and messages.
- **Controller:** receives UI events and calls services.
- **Service:** validates input and applies rules.
- **Repository/DAO:** performs parameterised database operations.
- **Database:** stores records and enforces uniqueness.

## Workflow
```mermaid
flowchart TD
 A([Start]) --> B[Open form] --> C[Enter details] --> D[Click Save]
 D --> E{Fields complete?}
 E -- No --> F[Show validation] --> C
 E -- Yes --> G{Admission exists?}
 G -- Yes --> H[Show duplicate warning] --> C
 G -- No --> I[Save record] --> J[Show confirmation] --> K([End])
```

## SQLite schema
```sql
PRAGMA foreign_keys = ON;
CREATE TABLE IF NOT EXISTS students (
  student_id INTEGER PRIMARY KEY AUTOINCREMENT,
  admission_no TEXT NOT NULL UNIQUE,
  full_name TEXT NOT NULL,
  course TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CHECK(length(trim(admission_no)) > 0),
  CHECK(length(trim(full_name)) > 0),
  CHECK(length(trim(course)) > 0)
);
```

## Fictional sample data
```sql
INSERT OR IGNORE INTO students(admission_no,full_name,course) VALUES
('SAMPLE001','Alex Sample','Computer Science'),
('SAMPLE002','Taylor Example','Information Technology'),
('SAMPLE003','Morgan Demo','Business Information Technology');
```

## Test plan
| ID | Input/action | Expected behaviour |
|---|---|---|
| T01 | Valid unique record | Record saved |
| T02 | Blank admission number | Validation message; no insert |
| T03 | Blank name | Validation message; no insert |
| T04 | Existing admission number | Duplicate rejected |
| T05 | List records | Stored records displayed |
| T06 | SQL-like text in name | Treated as data when parameterised SQL is used |

This is a design and SQL exercise, not a claim of a deployed or fully integrated university system. Sample data is fictional.
