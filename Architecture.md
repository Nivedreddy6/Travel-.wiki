# 🏛️ Architecture & Tech Stack

This document details the architectural design, directory layout, state management, and routing structure of the Travel Explorer application.

---

## 🏗️ High-Level Architecture

```text
+-----------------------------------------------------------+
|                   React 19 Frontend (Vite)                |
|                                                           |
|  +------------------+  +-------------------------------+  |
|  | React Router DOM |  |         Redux Store           |  |
|  |     (Pages)      |  | (favoriteSlice, localStorage) |  |
|  +--------+---------+  +---------------+---------------+  |
|           |                            |                  |
|           +-------------+--------------+                  |
|                         |                                 |
|               +---------v---------+                       |
|               |   Axios Service   |                       |
|               |  (src/services)   |                       |
|               +---------+---------+                       |
+-------------------------|---------------------------------+
                          |
             +------------v------------+
             | REST API Backend Layer  |
             |  - Dev: json-server     |
             |  - Prod: My JSON Server |
             +-------------------------+
```

---

## 📂 Directory Structure

```text
d:/travel/
├── db.json                      # Mock database (users and destinations)
├── vercel.json                  # Vercel SPA rewrite configuration
├── package.json                 # Project dependencies and npm scripts
├── vite.config.js               # Vite bundler configuration
└── src/
    ├── app/
    │   └── store.js             # Redux Store configuration
    ├── components/
    │   ├── DestinationCard.jsx  # Reusable destination card UI
    │   └── Navbar.jsx           # Top navigation bar
    ├── features/
    │   └── favoriteSlice.js     # Redux slice for favorite destinations
    ├── pages/
    │   ├── Home.jsx             # Landing page
    │   ├── Destinations.jsx     # Browse & filter destination catalog
    │   ├── DestinationDetails.jsx # Comprehensive view of single destination
    │   ├── AddDestination.jsx   # Create destination form (Protected)
    │   ├── EditDestination.jsx  # Update destination form
    │   ├── Favorites.jsx        # Saved user favorites
    │   ├── Login.jsx            # User authentication (Login)
    │   ├── Register.jsx         # User registration
    │   └── Logout.jsx           # User logout handling
    ├── routes/
    │   ├── AppRoutes.jsx        # Declarative route configuration
    │   └── ProtectedRoute.jsx   # Client-side authentication guard
    └── services/
        └── api.js               # Axios instance with environment switching
```

---

## 🗂️ State Management (Redux Toolkit)

Global state is managed via Redux Toolkit inside `src/features/favoriteSlice.js`:
- **State**: Array of favorited destination objects.
- **Actions**:
  - `addFavorite`: Adds a destination and prevents duplicates.
  - `removeFavorite`: Removes a destination by `id`.

---

## 🛣️ Routing & Route Guards

Client-side routing is handled by **React Router DOM v7**:
- Public Routes: `/`, `/destinations`, `/destinations/:id`, `/favorites`, `/login`, `/register`.
- Protected Routes: `/add-destination` (Wrapped with `<ProtectedRoute>` requiring an authenticated user in `localStorage`).
