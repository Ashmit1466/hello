# Node.js E-Commerce Application

## Features
- Product Listing API
- Add to Cart API
- View Cart API
- Express.js Backend

## Installation

```bash
npm install
```

## Run Application

```bash
npm start
```

## API Endpoints

### Home
GET /

### Products
GET /products

### Add to Cart
POST /cart

Body:
```json
{
  "id": 1
}
```

### View Cart
GET /cart
