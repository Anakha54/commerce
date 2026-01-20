# Smart Inventory Dashboard

A full-stack retail inventory management system with real-time stock updates and visual alerts.

## Features

### Backend
- RESTful API with Express.js
- JSON file-based storage (no database required)
- Stock validation (prevents negative quantities)
- Error handling and validation

### Frontend
- React-based responsive UI
- Real-time stock updates
- Visual alerts for low/out-of-stock items
- Loading states and error handling
- Mobile-responsive design

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn

## Installation

### 1. Clone the repository
```bash
git clone <repository-url>
cd smart-inventory-dashboard
```

### 2. Install Backend Dependencies
```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies
```bash
cd ../frontend
npm install
```

## Running the Application

### Start Backend Server
```bash
cd backend
npm start
```

The backend will run on `http://localhost:5000`

For development with auto-reload:
```bash
npm run dev
```

### Start Frontend Application

In a new terminal:
```bash
cd frontend
npm start
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### GET /products
Returns all products with their current stock levels.

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Wireless Headphones",
      "price": 79.99,
      "stock": 15,
      "lowStockThreshold": 10
    }
  ]
}
```

### POST /update-stock
Updates stock quantity for a specific product.

**Request Body:**
```json
{
  "id": 1,
  "newQuantity": 20
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Wireless Headphones",
    "price": 79.99,
    "stock": 20,
    "lowStockThreshold": 10
  }
}
```

**Error Response (negative stock):**
```json
{
  "success": false,
  "error": "Stock quantity cannot be negative"
}
```

## Project Structure