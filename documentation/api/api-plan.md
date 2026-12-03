# LocalBite API Plan

Base URL: `/api/v1`

All endpoints require authentication unless stated otherwise. Use
JSON request and response bodies and standard HTTP status codes.

## Authentication

- POST /auth/register/
- POST /auth/login/
- POST /auth/refresh/
- POST /auth/logout/

## Restaurants

- GET /restaurants/
- GET /restaurants/{id}/
- POST /restaurants/
- PATCH /restaurants/{id}/

## Menu

- GET /restaurants/{id}/menu/
- POST /menu-items/
- PATCH /menu-items/{id}/
- DELETE /menu-items/{id}/

## Cart

- GET /cart/
- POST /cart/items/
- PATCH /cart/items/{id}/
- DELETE /cart/items/{id}/

## Orders

- POST /orders/
- GET /orders/
- GET /orders/{id}/
- POST /orders/{id}/cancel/

## Payments

- POST /payments/create/
- POST /payments/webhook/

## Delivery

- GET /delivery/available-orders/
- POST /delivery/assign/
- PATCH /delivery/{id}/status/

## Reviews

- POST /reviews/
- GET /restaurants/{id}/reviews/

## Admin

- GET /admin/dashboard/
