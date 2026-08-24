# 📡 API Documentation

This document describes the REST API endpoints and data schemas used by Travel Explorer.

---

## 🌐 API Base URLs

- **Development**: `http://localhost:3000` (via local `json-server`)
- **Production**: `https://my-json-server.typicode.com/Nivedreddy6/Travel-`

---

## 📍 Destinations Endpoints

### 1. Get All Destinations
- **Method**: `GET`
- **Path**: `/destinations`
- **Response**: Array of destination objects (`200 OK`)

### 2. Get Single Destination
- **Method**: `GET`
- **Path**: `/destinations/:id`
- **Response**: Destination object (`200 OK`)

### 3. Create Destination
- **Method**: `POST`
- **Path**: `/destinations`
- **Headers**: `Content-Type: application/json`
- **Request Body**:
```json
{
  "name": "Goa",
  "country": "India",
  "category": "Beach",
  "budget": "Medium",
  "image": "https://images.unsplash.com/photo-1512343879784-a960bf40e7f2",
  "description": "Goa is famous for its beaches, nightlife, and Portuguese architecture.",
  "bestTimeToVisit": "November to February",
  "duration": "3-5 Days",
  "rating": 4.7,
  "price": 15000,
  "language": "Konkani",
  "currency": "INR",
  "famousFor": "Beaches and Water Sports",
  "weather": "24°C - 32°C",
  "attractions": [
    "Baga Beach",
    "Calangute Beach",
    "Dudhsagar Falls",
    "Fort Aguada"
  ]
}
```

### 4. Update Destination
- **Method**: `PUT`
- **Path**: `/destinations/:id`
- **Headers**: `Content-Type: application/json`

### 5. Delete Destination
- **Method**: `DELETE`
- **Path**: `/destinations/:id`

---

## 👤 Users Endpoints

### 1. Get Users (Authentication lookup)
- **Method**: `GET`
- **Path**: `/users?email={email}`

### 2. Register New User
- **Method**: `POST`
- **Path**: `/users`
- **Request Body**:
```json
{
  "name": "Alex",
  "email": "alex@example.com",
  "password": "securepassword123"
}
```
