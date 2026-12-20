# Automotive ECN Change Tracker

A no-build, single-page Engineering Change Management tracker based on the supplied `ECN Tracker.xlsx` column structure.

## Features
- ECN / CR / customer change register with editable records
- Planned and actual closure dates, responsibility, action plan and remarks
- Green / Yellow / Red status overview
- Open, closed and overdue counts
- Quoted vs. actual settled cost summary and variance
- Search and filters
- CSV import and export
- Browser-local persistence using localStorage

## Run locally
Open `index.html` in a modern browser. No dependencies or build step are required.

## Deploy to GitHub + Vercel
1. Create a GitHub repository.
2. Upload the files in this ZIP directly to the repository root (no subdirectories).
3. In Vercel, choose **Add New → Project**, import the repository.
4. Framework preset: **Other**. Build command: leave blank. Output directory: `.` (root).
5. Deploy.

## Data and limitations
The supplied workbook contained column headers but no populated change records. The app starts empty and does not invent ECN data. Records are stored in the current browser's localStorage; they are not automatically shared between users or devices. Export CSV regularly for backup and use the import function to restore or transfer records. The app displays ₹ as the dashboard currency; change this in `app.js` if your tracker uses another currency.
