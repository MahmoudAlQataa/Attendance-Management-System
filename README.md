# Attendance Management System

A lightweight, offline attendance management system built with **HTML, CSS, and Vanilla JavaScript**. It allows users to manage multiple attendance sheets, track daily attendance, generate monthly summaries, and transfer data between devices using JSON backups.

## ✨ Features

- **Multiple Attendance Sheets:** Create, rename, and delete attendance sheets.
- **Student Management:** Add, edit, and remove students within each sheet.
- **Daily Attendance Tracking:** Mark students as present or absent for any selected date.
- **Monthly Summary:** View each student's total attendance and absence days for a selected month.
- **Automatic Saving:** Attendance data is automatically saved in the browser using `localStorage`.
- **Data Backup & Restore:** Export all application data as a JSON file and import it later.
- **Cross-Device Data Transfer:** Move attendance records between devices using backup files.
- **Responsive Design:** Works on desktop and mobile screens.
- **Offline Support:** No internet connection, backend, or external database required.

## 🛠️ Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- JSON for data backup and restoration

## 🚀 Getting Started

No installation or setup is required.

1. Download or clone this repository.
2. Open `attendance_portable.html` in your web browser.
3. Start managing your attendance sheets.

```bash
git clone https://github.com/MahmoudAlQataa/Attendance-Management-System.git
```

## 💾 Data Storage & Backup

The application stores data locally in the browser using `localStorage`.

To transfer data between devices:

1. Open the application on the source device.
2. Export a JSON backup.
3. Transfer the backup file to the target device.
4. Open the application on the target device.
5. Import the backup file.

**Important:** Importing a backup replaces the currently stored application data. Export a backup of your current data before importing another one.

The HTML file and its locally stored data are separate. Copying the HTML file to another device does not transfer attendance records.

## 📱 Compatibility

Designed for modern web browsers on desktop and mobile devices.

Since the application uses browser-based local storage, data is associated with the browser and environment in which the application is opened.

## 🔒 Privacy

All attendance data is stored locally in the browser. The application does not send data to external servers.

## 📄 License

This project is licensed under the MIT License.
