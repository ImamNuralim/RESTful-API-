# Product REST API

Simple RESTful API built with Laravel and MySQL for technical test purpose.

## Purpose
This project is created to demonstrate:
- RESTful API implementation
- CRUD operations
- Relational database usage
- Clean project structure & code quality
- Git usage and API documentation

## Tech Stack
- PHP 8
- Laravel 9
- MySQL
- Postman

## Installation & Setup
1. Clone this repository
2. Run `composer install`
3. Copy `.env.example` to `.env`
4. Configure database in `.env`
5. Run `php artisan key:generate`
6. Run `php artisan migrate`
7. Run `php artisan serve`

## Base URL
http://127.0.0.1:8000/api

## API Endpoints
### Get all products
GET /products

### Get product by ID
GET /products/{id}

### Create product
POST /products

Request body:
```json
{
  "name": "Laptop Asus",
  "price": 12000000,
  "description": "Laptop gaming"
}

Update product
PUT /products/{id}

Delete product
DELETE /products/{id}

Error Response Example
{
  "success": false,
  "message": "Product not found"
}
