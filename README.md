# StudentSphere | Student Management Portal

Static web portal (HTML/CSS/JS) with separate **Student** and **Admin** portals. Data is stored in a real **SQLite database** (sql.js, tables: users, marks, attendance, notices, meta with foreign keys) inside the browser, with localStorage fallback; passwords are SHA-256 hashed.

## Demo logins
- Student: `STU20260001` / `student123` (or `STU20260002`)
- Admins (2, stored in the database): `ADMIN001` / `admin123` and `ADMIN002` / `admin456`
- Use the **Admin Login** tab for admins and **Student Login** for students. Credentials only work on their own tab.
- Before real use: change both admin passwords in Settings and delete the demo box from `index.html`.

## Student portal
Overview, editable profile, academics (grades, pass/fail), attendance (percent + daily records), notices, change password.

## Admin portal
Overview (low-attendance alerts), add/search/filter/view/edit/delete students, reset passwords, mark daily attendance, **reports (department / semester wise, print or CSV)**, semester + department tracking, enter subject marks, post notices, export JSON/CSV, import backup.

## Deploy on GitHub Pages
1. Create a repo, upload `index.html`, `style.css`, `app.js`, `README.md` to the root (names must match exactly).
2. Settings → Pages → Deploy from branch → `main` → `/(root)` → Save.

## Admin security
Sign-up can only create students. Admin accounts exist only in the database. Admin actions are blocked for student sessions, sessions use random tokens, and 5 wrong attempts lock that ID for 5 minutes.

## Limits
Front-end only: data is per-browser/device and not shared, and an admin role can be tampered with via DevTools. For real multi-user use you need a backend (Spring Boot / Node) and a database. Use fictional data only.

`StudentManagementSystem.java` is a separate console demo.
