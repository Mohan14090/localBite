# LocalBite System Architecture

## Scope

This document describes the target architecture for LocalBite. It covers
the web applications, backend services, data stores and external providers.

## Frontend

- Customer App: React + Vite
- Restaurant Dashboard: React + Vite
- Rider App: React + Vite
- Admin Dashboard: React + Vite

## Main Backend

- Django
- Django REST Framework
- PostgreSQL

## Additional Services

- FastAPI: Location services
- Node.js + Express: Notifications
- Redis: Caching and background tasks

## Reporting

- MySQL: Separate reporting database

## Real-time Communication

- Django Channels and WebSockets

## External Integrations

- Razorpay
- Google Maps
- Firebase Cloud Messaging

## Request Flow

1. The appropriate frontend authenticates a user through Django REST
   Framework.
2. Django owns core domain operations, including users, restaurants,
   menus, carts, orders and payments.
3. FastAPI provides location lookup and distance calculations.
4. Redis caches frequently used data and can support background jobs.
5. Node.js sends transactional and real-time notifications.
6. Django Channels sends order updates to connected clients through
   WebSockets.
7. MySQL receives reporting data without changing the PostgreSQL primary
   transaction database.

## Deployment

- Run public-facing frontends behind HTTPS.
- Deploy Django, FastAPI and Node.js as independently scalable services.
- Place PostgreSQL and MySQL in private networks with encrypted backups.
- Use a managed Redis instance or a secured private Redis deployment.
- Store secrets outside source control and restrict provider credentials
  by environment.
