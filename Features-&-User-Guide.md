# ✨ Features & User Guide

Explore the core features and user flows available in Travel Explorer.

---

## 🔐 1. Authentication Flow

- **Registration (`/register`)**: New users can register with Name, Email, and Password. User credentials are saved to `db.json` via the REST API.
- **Login (`/login`)**: Users log in by matching registered email & password. An active session is saved to browser `localStorage`.
- **Logout (`/logout`)**: Clears user session from `localStorage` and redirects to login.
- **Protected Routes**: Attempting to access `/add-destination` while logged out automatically redirects the user to `/login`.

---

## 🏖️ 2. Destination Catalog & Filters

On the **Destinations** page (`/destinations`):
- **Live Search**: Search destinations in real-time by title.
- **Category Filter**: Filter destinations by type (*All*, *Beach*, *Hill Station*, *Historical*, *Heritage*).
- **Budget Filter**: Filter by budget (*All*, *Low*, *Medium*, *High*).
- **Dynamic Cards**: Displays image, name, country, category, price, rating, and actions.

---

## ➕ 3. CRUD Operations

- **Create (`/add-destination`)**: Add new destinations with image URL, description, category, budget, price, rating, weather, best time to visit, and top attractions.
- **Read (`/destinations/:id`)**: View deep details for a destination, including famous attractions, language, currency, and travel duration.
- **Update (`/edit-destination/:id`)**: Pre-populates form with existing destination data for swift editing and updates via `PUT /destinations/:id`.
- **Delete**: Remove a destination from the catalog with instantaneous database sync and UI updates.

---

## ❤️ 4. Favorites & Confetti

- Click **"Add To Favorites"** on any destination card.
- Triggers a colorful **confetti shower** animation powered by `canvas-confetti`.
- View and manage your saved destinations on the **Favorites** page (`/favorites`).
- Real-time favorites count dynamically updated in the navigation bar badge.
