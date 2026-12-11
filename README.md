ID-Based Attendance Monitoring System

A Python console application that records students' daily attendance using their unique ID numbers. It marks students as Present or Late when they log in, marks everyone who didn't log in as Absent, saves all records to a JSON file, and shows an attendance summary for each student.

Problem

Taking attendance by hand is slow and records can get lost. This program lets students log themselves in with an ID, keeps the records saved between runs, and gives teachers a quick summary of absences and attendance rates.

Features

- Log attendance by entering a student ID (invalid IDs are rejected)
- Prevents logging in twice on the same day
- Marks a student as Late if they log in after 8:00 AM, otherwise Present
- Marks students who did not log in as Absent
- View all saved attendance records
- Summary showing each student's number of absences and attendance rate
- Records are saved in `attendance.json` so they are still there after closing the program

Data Stored (`attendance.json`)

| Field  | Description                    | Example      |
|--------|--------------------------------|--------------|
| id     | Student ID number              | 101          |
| date   | Date of attendance (YYYY-MM-DD)| 2026-12-11   |
| status | Present, Late, or Absent       | Present      |

Sample records:

| ID  | Date       | Status  |
|-----|------------|---------|
| 101 | 2026-12-11 | Present |
| 102 | 2026-12-11 | Late    |
| 103 | 2026-12-11 | Absent  |

Menu

1. Log attendance
2. View records
3. Mark absentees
4. Summary
0. Exit

Group Members

- UM Athena Aquino
- Vincel Gheadric Gamisera
- Ylhynne Harp Mendez
- Lemuel Hari Plana
