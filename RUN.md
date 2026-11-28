# حاضر — prototype v2

Requires Node 22.13+.

    npm install
    ATTENDANCE_SECRET="$(openssl rand -hex 32)" TEACHER_PASSWORD='replace-with-strong-password' npm start

Persist ATTENDANCE_SECRET and attendance.db securely across restarts. Use HTTPS reverse proxy for mobile camera, geolocation and service worker. Login as teacher, enroll student accounts, then sign in on each student device and wait for offline cache installation before disconnecting. Teacher creates a session and displays QR. Students scan and save, then reopen app online to sync. Teacher must sync sessions before student records can upload. Review all records manually. Export XLSX/CSV or print to PDF.

Not production ready: rotating QR is encoded, not cryptographically signed; client time and GPS are forgeable. Local storage retains bearer credentials and records; use separate browser profiles for different users. No automatic proof of physical presence, no short numeric PIN, no background sync while app is closed, no tested deployment yet. Manual JSON import is untrusted. Do not use real student data until hardened. Dependencies: Express, ZXing, qrcode, SheetJS. Test with npm test.
