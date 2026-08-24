# 🧭 Welcome to the Travel Explorer Wiki

<p align="left">
  <a href="https://github.com/Nivedreddy6/Travel-"><img src="https://img.shields.io/badge/%E2%AC%85%EF%B8%8F_Back_to-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" /></a>
  <a href="https://travel-rose-kappa.vercel.app"><img src="https://img.shields.io/badge/LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" /></a>
</p>

Welcome to the official documentation and knowledge base for **Travel Explorer**! This wiki provides a reference for developers, contributors, and users to understand the architecture, design, and workflows of the application.

---

## 🔗 Quick Links

- ⬅️ **Code Repository**: [https://github.com/Nivedreddy6/Travel-](https://github.com/Nivedreddy6/Travel-)
- 🌐 **Live Web Application**: [https://travel-rose-kappa.vercel.app](https://travel-rose-kappa.vercel.app)
- ⚡ **Mock REST API**: [https://my-json-server.typicode.com/Nivedreddy6/Travel-](https://my-json-server.typicode.com/Nivedreddy6/Travel-)

---

## 🛠️ Tech Stack

- **Frontend Core**: React 19, JavaScript (ES6+), HTML5, Vanilla CSS3
- **Build Tool**: Vite 8
- **State Management**: Redux Toolkit & React-Redux
- **Routing**: React Router DOM v7 (SPA with Protected Routes)
- **Networking**: Axios
- **Backend / Mock API**: JSON Server (local) & My JSON Server (production)
- **UI Enhancements**: Lucide React (Icons), Canvas Confetti (Animations)
- **Deployment**: Vercel

---

## ✨ Key Features

1. **🔐 Authentication & Route Guards**: Full user registration, login, and session persistence using `localStorage`.
2. **🏖️ Destination Catalog**: Search by name, filter by categories (*Beach*, *Hill Station*, *Historical*, *Heritage*), and filter by budget levels (*Low*, *Medium*, *High*).
3. **📌 Detailed Destination Views**: Comprehensive destination information including weather, language, currency, rating, best time to visit, and top attractions.
4. **➕ Complete CRUD Support**: Add new destinations, edit existing destination details, and delete entries with automatic REST API updates.
5. **❤️ Global Favorites**: Add favorite places with confetti celebratory effects and manage your saved list.

---

## 🚀 Local Development Setup

### 1. Clone & Install
```bash
git clone https://github.com/Nivedreddy6/Travel-.git
cd travel
npm install
```

### 2. Run Servers

**Terminal 1 (Mock API Server):**
```bash
npm run server
```

**Terminal 2 (Frontend Dev Server):**
```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## 📡 REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/destinations` | Fetch all destinations |
| `GET` | `/destinations/:id` | Fetch destination by ID |
| `POST` | `/destinations` | Add a new destination |
| `PUT` | `/destinations/:id` | Update an existing destination |
| `DELETE` | `/destinations/:id` | Delete a destination |
| `GET` | `/users?email=...` | User login lookup |
| `POST` | `/users` | User registration |
