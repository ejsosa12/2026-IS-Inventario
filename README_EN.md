<p align="center">
<img width="130" src="./res/box-open-logo.svg" alt="BoxLogo"/>

<div align="center">

# Inventory Module - IS 2026

Inventory module, built as a project to record a company's goods. In this case, inspired by a hardware store.

[Español](README.md) / English


<!--
TODO: Add here link directly to wiki
<a href="https://langbot.app">Website</a> i｜
<a href="https://langbot.app/docs/en/insight/guide">Docs</a> ｜
<a href="https://cloud.langbot.app">Use Online</a> ｜
<a href="https://space.langbot.app/market">Extension Marketplace</a> ｜
<a href="https://langbot.featurebase.app/roadmap">Roadmap</a>
-->

</div>

</p>

---

<p align="center">
<img src="./res/inventory-overview.png" alt="Inventory dashboard showing sales graph, total revenues, most sell products" width="720"/>
</p>

Try it: https://ejsosa12.github.io/2026-IS-Inventario/

## What it can do

- **Manage the catalog**: Register products with their category, unit (unit, lb, m, gal), sale and purchase price, and the presentations they are bought in (1 box = 50 lb).
- **Receive merchandise**: Enter supplier invoices exactly as they arrive (boxes, rolls, gallons) and the system converts them to the base unit. It flags invoices that arrived with shortages and lets you void or correct an invoice without deleting anything.
- **Sell and take returns**: Register sales, validate the customer's NIT (Guatemalan tax ID) and print an invoice, and also handle returns.
- **Record outputs**: Write off damaged merchandise or items used inside the store, with their reason and cost.
- **Run physical counts**: Print count sheets by category, enter what was counted and compare it with the system.
- **Business analysis**: The owner sees the money held in stock, the best-selling products, the ones that are not moving, each product's history (stock card) and every movement.
- **Users and permissions**: Two roles, owner and employee. Employees only see what they can use (selling, receiving merchandise, taking products out, counting), while purchase prices and reports are for the owner only. Stock and the order list can be checked from a phone.

---

# Installation

## Requirements (Docker)

To run it with Docker (recommended):
- **Docker Engine** with **Docker Compose v2** (the `docker compose` command), or Docker Desktop.
- **Git**.
- Ports **4200** (the application) and **3307** (the database) free.
- About 2 GB of space for the images.

You do not need to install Python, Node or MariaDB: everything runs inside the containers.

## Installing with Docker

**1. Clone the repository**
```bash
git clone https://github.com/ejsosa12/2026-IS-Inventario.git
cd 2026-IS-Inventario
```

**2. Create the `.env` file** with the passwords for the local environment (it is not pushed to the repository):
```bash
cp .env.example .env
```
Open it and replace the `change-me` values with whatever you like. `JWT_EXPIRES_IN` is how many hours a session lasts.

**3. Prepare the database.** Every `.sql` file in `docker/db/init/` runs only once, when the database is empty. Copy the schema with the sample data:
```bash
cp backend/query.sql docker/db/init/01-inventory.sql
```

**4. Build and start**
```bash
docker compose up --build
```
The first time takes a few minutes (it downloads images, installs dependencies and builds Angular). It is ready when the backend log shows `Booting worker`.

**5. Open** <http://localhost:4200> and log in with one of the test users:

| User                        | Role     | Password |
| --------------------------- | -------- | -------- |
| `don_rigo23@elclavo.com`    | Owner    | `12345`  |
| `kevin.pinones@elclavo.com` | Employee | `12345`  |
| `david.jimenes@elclavo.com` | Employee | `12345`  |

The sample data includes categories, products, presentations and suppliers, but **no stock**: start with *Entradas* (enter an invoice) or *Cargar desde Excel* (load from Excel) to have merchandise to sell.

### Useful commands

```bash
docker compose up -d             # start in the background
docker compose logs -f backend   # view the Flask log
docker compose ps                # container status
docker compose down              # stop (data is kept)
docker compose down -v           # stop and DELETE the database (docker/db/init/ is loaded again on the next start)
docker compose up --build        # rebuild after changing the code
```

To connect to the database from your computer: `localhost`, port `3307`, database `inventory`, with the `DB_USER` and `DB_PASSWORD` from `.env`.

> If you change the schema later (`ALTER TABLE …`), the existing database is not updated automatically: run the change by hand or use `docker compose down -v` to start from scratch.

## Installing without Docker (optional)

You need Python 3.13, Node.js 24 and MariaDB 11 installed, with an `inventory` database created from `backend/query.sql`.

**Backend** (http://localhost:5000):
```bash
cd backend
python -m venv .venv
.venv/bin/pip install -r requirements.txt
# create backend/app/.env with: FLASK_KEY, DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, JWT_SECRET, JWT_EXPIRES_IN
.venv/bin/python main.py
```

**Frontend** (http://localhost:4200; calls to `/api` are forwarded to Flask through `proxy.conf.json`):
```bash
cd frontend/inventory-display
npm install
npx ng serve
```

# Extras
## Structure

```
backend/                 Flask API
  app/                   one blueprint per area (catalog, movements, sales, counts, users…)
  app/access_data/       the only layer with SQL
  query.sql              full database schema + sample data
frontend/inventory-display/   Angular application
docker/db/init/          the .sql files loaded the first time the database starts
docker-compose.yml       local environment with Docker
deploy/                  docker compose and nginx for the production server
```

## Technologies

```
Browser ──► Angular 22 (nginx) ──/api/──► Flask 3 (gunicorn) ──► MariaDB 11.8
```

- **Frontend:** Angular 22 (standalone components and signals), Tailwind CSS.
- **Backend:** Python 3.13, Flask 3, PyMySQL, JWT (PyJWT), openpyxl for Excel, gunicorn.
- **Database:** MariaDB 11.8.
- **Containers:** Docker Compose (`db`, `backend`, `frontend`).
