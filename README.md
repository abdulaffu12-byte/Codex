# CodexREADME.md
# School Management MVP & Offline HTML Tools

Lightweight web tools built for **New Era International Preschool** operations and offline personal finance tracking:

- **School Management MVP:** Web app using Firebase Authentication and Cloud Firestore for student records, INR fee tracking, and printable payment receipts.
- **Offline HTML Tools (`My_Finance_Tool.html`):** Standalone browser tool backed by IndexedDB for separating balances, recording installments, and voice entry.

## Local Setup

1. Place your HTML/JS files in this folder (avoid committing real API secrets or live student/fee data).
2. Open `index.html` or `My_Finance_Tool.html` in a modern browser, or serve the folder with any static HTTP server:
   ```bash
   python -m http.server 8080
