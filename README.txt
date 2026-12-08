# Class Attendance App — M.Sc. CS A

## Run
1. Extract this ZIP.
2. Open the `class_attendance_app` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. Internet is needed for the jsPDF CDN used by the PDF download feature.

## Features
- Includes the supplied 41-student roster.
- Register number format: `26PCS8` + two-digit D.No (example: D.No 01 → 26PCS801).
- Every new attendance date starts with all students marked Present.
- Mark individual students Present or Absent.
- Search and filter students.
- Add students using D.No; register number is generated automatically.
- Separate Edit D.No action; updates the current roster and saved attendance history.
- Remove students from the current class roster.
- View and edit previous attendance dates.
- Full PDF report with all students, status, and a separate absentees list.
- Export and restore JSON backup.
- Automatically saves attendance in browser localStorage.
- Automatically migrates old saved register numbers from `V26PCS...` to `26PCS...`.

## Storage note
Data is stored in localStorage for this browser on this device. Export JSON backups regularly. Clearing browser data or switching browsers/devices does not automatically transfer records.
