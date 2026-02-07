# Product REST API

RESTful API sederhana menggunakan Laravel dan MySQL untuk keperluan technical test developer.

## Tujuan
Project ini dibuat untuk menunjukkan kemampuan dalam:
- Pembuatan RESTful API
- Implementasi CRUD (Create, Read, Update, Delete)
- Penggunaan database relasional (MySQL)
- Struktur project yang rapi dan code quality
- Penggunaan Git serta dokumentasi API

## Tech Stack
- PHP 8
- Laravel 9
- MySQL
- Postman

## Instalasi & Setup
1. Clone repository
2. Jalankan perintah `composer install`
3. Copy file `.env.example` menjadi `.env`
4. Sesuaikan konfigurasi database pada file `.env`
5. Jalankan `php artisan key:generate`
6. Jalankan `php artisan migrate`
7. Jalankan server dengan `php artisan serve`

## Base URL
http://127.0.0.1:8000/api


## Daftar Endpoint API

### Ambil semua produk
GET /products

### Ambil produk berdasarkan ID
GET /products/{id}

Contoh request:
GET http://127.0.0.1:8000/api/products/1

Contoh response (sukses):
```json
{
  "id": 1,
  "name": "Laptop Asus",
  "price": 12000000,
  "description": "Laptop gaming",
  "created_at": "2026-02-07T12:11:30.000000Z",
  "updated_at": "2026-02-07T12:11:30.000000Z"
} 
```
Contoh response (data tidak ditemukan):
``` json
{
  "success": false,
  "message": "Product not found"
}
```

### Tambah produk
POST /products
Request body:

``` json
{
  "name": "Laptop Asus",
  "price": 12000000,
  "description": "Laptop gaming"
}
```

### Update produk
PUT /products/{id}

### Hapus produk
DELETE /products/{id}


