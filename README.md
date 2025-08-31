# 📚 Book Finder Backend

This is the **Node.js + Express backend** for the Book Finder app.  
It serves as a proxy between the React frontend and the [OpenLibrary API](https://openlibrary.org/developers/api).

---

## 🚀 Features
- REST API endpoint: `/api/books`
- Accepts query parameter: `title`
- Fetches book data from OpenLibrary
- Returns the first 12 results in JSON format
- Handles errors gracefully

---

## 🛠 Tech Stack
- **Node.js**
- **Express**
- **CORS**
- **node-fetch**

---

## ⚙️ Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/book-finder-backend.git
cd book-finder-backend
