# 🚀 Getting Started

This guide walks you through setting up and running the Travel Explorer project on your local machine.

---

## 📋 Prerequisites

Before starting, ensure you have the following installed:
- **Node.js** (v18.0.0 or higher recommended): [Download Node.js](https://nodejs.org/)
- **npm** (comes bundled with Node.js) or **yarn** / **pnpm**
- **Git**: [Download Git](https://git-scm.com/)

---

## 🛠️ Step-by-Step Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Nivedreddy6/Travel-.git
cd travel
```

### 2. Install Dependencies

Install all required frontend and backend dependencies:

```bash
npm install
```

---

## 🖥️ Running the Project

The application requires two processes in development:
1. **Mock REST API Server** (`json-server`)
2. **Frontend Dev Server** (`vite`)

### Terminal 1: Start the REST API Server

```bash
npm run server
```
- Runs `json-server` on `http://127.0.0.1:3000`
- Watches `db.json` for live database reads and writes

### Terminal 2: Start the Vite Dev Server

```bash
npm run dev
```
- Runs Vite dev server at `http://localhost:5173/`
- Open your browser and navigate to `http://localhost:5173`

---

## 🔍 Available Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Launches the Vite frontend development server |
| `npm run server` | Starts the `json-server` backend at port 3000 |
| `npm run build` | Builds the production bundle in `/dist` |
| `npm run preview` | Locally previews the production build |
| `npm run lint` | Runs `oxlint` to perform fast static code analysis |
