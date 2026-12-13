---
title: 'My Personal Work — Chapter 3: YourRadar API'
description: 'A containerized FastAPI service with JWT auth, role-based access, inventory CRUD, and a checkout/cart API.'
pubDate: 'Dec 13 2026'
---

**YourRadar API** is a containerized FastAPI service I built to practice
designing a realistic backend: authentication, authorization, CRUD with file
uploads, and a cart/checkout flow.

### What it does
- JWT-based login API — register, login, and "current user" endpoints
- Role-based access control (`user` / `admin`)
- Inventory CRUD API with image uploads (up to 3 images per item)
- Checkout (cart) API where users pick inventory items, and admins get full
  CRUD access across everyone's checkouts

### Stack
FastAPI + Uvicorn, SQLAlchemy (SQLite by default, swappable for
Postgres/MySQL), Passlib with bcrypt for password hashing, `python-jose` for
JWT tokens, all packaged with Docker/docker-compose.

### Deployment
It runs as a Docker container on port 8001, fronted by Apache with a
Let's Encrypt certificate at `https://95-216-223-17.sslip.io`, with HTTP
automatically redirected to HTTPS. Source lives at
[github.com/Janardhana123ram/YourRadar_api](https://github.com/Janardhana123ram/YourRadar_api).

One operational note to self: the app seeds a default admin account from
environment variables on first boot — a reminder to always rotate that
password before exposing anything publicly.

### Key commands

```bash
git clone https://github.com/Janardhana123ram/YourRadar_api.git
cd YourRadar_api/

# Build & run as a container, exposed on 8001
docker compose up -d --build
docker ps
```

Apache then reverse-proxies and terminates TLS in front of it:

```bash
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache
```
