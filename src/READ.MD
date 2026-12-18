# Express API with MongoDB and Redis

A REST API built using Express.js, MongoDB, and Redis.

## Technologies

- Node.js
- Express.js
- MongoDB
- Redis
- Docker

## Features

- Import products from DummyJSON
- Prevent duplicate products
- Retrieve products with pagination
- Cache API responses using Redis
- Display cache HIT/MISS
- Measure request duration

## Installation

```bash
npm install
```

## Start MongoDB

```bash
docker run -d --name mongodb -p 27017:27017 mongo
```

## Start Redis

```bash
docker run -d --name redis -p 6379:6379 redis
```

## Run API

```bash
node server.js
```

## Endpoints

### GET /seed/products

Imports products from DummyJSON into MongoDB.

### GET /products

Returns products with Redis caching.

Parameters:

- limit
- skip

Example:

http://localhost:3000/products?limit=10&skip=0

## Cache

Responses include:

- HIT: Data retrieved from Redis
- MISS: Data retrieved from MongoDB
- duration: Request processing time

Cache expiration: 60 seconds.