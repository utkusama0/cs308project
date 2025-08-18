# CS308 Online Store — Backend + Frontend Monorepo

An educational e-commerce project that combines a Python backend (FastAPI-style endpoints) with a TypeScript/CSS frontend. It exposes REST endpoints for products, carts, orders, invoices, refunds, delivery, ratings, wishlist, user management, mailing and more, backed by SQL tables and lightweight setup scripts. The repository includes test scaffolding and basic charts for analysis.

> Tech mix (per GitHub): **Python ~42%**, **TypeScript ~35%**, **CSS ~23%**. :contentReference[oaicite:0]{index=0}

---

## ✨ Features

- **Product & Catalog**
  - `product_endpoints.py`, `product_sort_endpoints.py`, `categorysearch_endpoints.py`, `update_categories.py` :contentReference[oaicite:1]{index=1}
- **Cart & Wishlist**
  - `cart_endpoints.py`, `wishlist_endpoints.py` :contentReference[oaicite:2]{index=2}
- **Orders, Invoices & Refunds**
  - `order_endpoints.py`, `invoice_endpoints.py`, `combined_invoice_endpoints.py`, `refund_endpoint.py`, `refund_process.py`, `cancel_order_endpoints.py` :contentReference[oaicite:3]{index=3}
- **Users & Ratings**
  - `user_endpoints.py`, `models.py`, `rating_endpoints.py` :contentReference[oaicite:4]{index=4}
- **Logistics**
  - `delivery_endpoints.py` :contentReference[oaicite:5]{index=5}
- **Mailing**
  - `mailing_endpoints.py`, `mailing_service.py` :contentReference[oaicite:6]{index=6}
- **Database & Setup**
  - `db.py`, `setup_database.py`, `sql/`, `create_*_table.py` helpers :contentReference[oaicite:7]{index=7}
- **Frontend**
  - `online-store/` with `package.json` / `package-lock.json` :contentReference[oaicite:8]{index=8}
- **Tests & Charts**
  - `tests/`, `charts/` (+ `chart.png`) :contentReference[oaicite:9]{index=9}

---

## 🧱 Repository Structure

```
cs308project/
├─ online-store/                # TypeScript/CSS frontend
├─ services/                    # (service helpers, if used)
├─ sql/                         # SQL files (schema/queries)
├─ tests/                       # Backend tests (pytest)
├─ charts/                      # Analytics/visuals (e.g., chart.png)
├─ invoices/                    # Invoice-related assets/files
├─ main.py                      # Backend app entrypoint
├─ db.py                        # DB connection/utilities
├─ models.py                    # Data models / schemas
├─ setup_database.py            # One-off DB setup orchestration
├─ create_users_table.py        # Table helpers (examples below)
├─ create_products_table.py
├─ create_ratings_table.py
├─ create_deliveries_table.py
├─ order_endpoints.py           # …plus the rest under “Features” above
├─ product_endpoints.py
├─ cart_endpoints.py
├─ wishlist_endpoints.py
├─ invoice_endpoints.py
├─ refund_endpoint.py
├─ product_manager_endpoints.py
├─ stock_endpoints.py
├─ delivery_endpoints.py
├─ mailing_endpoints.py
├─ mailing_service.py
├─ categorysearch_endpoints.py
├─ product_sort_endpoints.py
├─ combined_invoice_endpoints.py
├─ cancel_order_endpoints.py
├─ user_endpoints.py
├─ package.json                 # Frontend tooling (root)
└─ README.md
```

_File/dir names from the repo listing._ :contentReference[oaicite:10]{index=10}

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+**
- **Node.js 18+** (for the frontend workspace)
- A local SQL database (SQLite is fine for dev) — `db.py` / `setup_database.py` orchestrate connections & table creation. :contentReference[oaicite:11]{index=11}

### 1) Backend setup

```bash
# from the repo root
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# install your deps (if you maintain requirements.txt)
pip install -r requirements.txt

# alternatively, install the frameworks you use directly:
# pip install fastapi uvicorn[standard] pydantic sqlalchemy python-dotenv

# initialize database tables (adjust as needed)
python setup_database.py
# or run individual creators:
# python create_users_table.py
# python create_products_table.py
# python create_ratings_table.py
# python create_deliveries_table.py
```

Run the API (assuming `main.py` exposes `app`):

```bash
uvicorn main:app --reload
```

> Endpoints are implemented across `*_endpoints.py` modules; import-wiring in `main.py` should expose them under a common FastAPI app. :contentReference[oaicite:12]{index=12}

### 2) Frontend (optional)

```bash
# if the frontend builds from the root package.json
npm install
npm run dev    # or: npm run build && npm run preview

# if it's isolated inside online-store/
cd online-store
npm install
npm run dev
```

---

## 🧪 Testing

- `pytest.ini` exists; use **pytest** to run backend tests:

```bash
pytest -q
```

Keep unit tests for endpoint handlers under `tests/` and prefer **fixtures** for DB state. :contentReference[oaicite:13]{index=13}

---

## 🔌 API Overview (glance)

> The actual routes live in `*_endpoints.py`. Typical resource groups:

- `/products`, `/products/search`, `/products/sort`  
- `/cart`, `/wishlist`  
- `/orders`, `/invoices`, `/refunds`, `/cancel`  
- `/users`, `/ratings`  
- `/delivery`  
- `/mailing`  

Use `uvicorn` logs or add `FastAPI`’s `/docs` (Swagger) to explore interactively.

---

## 🗃️ Data & Migrations

- Create and seed tables via `create_*_table.py` scripts and/or `setup_database.py`.  
- Keep raw SQL scripts in `/sql`.  
- Consider adding Alembic for versioned migrations if the schema evolves.

---

## 📊 Screens & Assets

- `charts/` and `chart.png` hold visuals you can embed in docs/demos. :contentReference[oaicite:14]{index=14}

---

## 🛡️ Environment & Config

Typical `.env` entries you may want:

```
DATABASE_URL=sqlite:///./local.db
MAIL_HOST=smtp.example.com
MAIL_USER=...
MAIL_PASS=...
```

Load these in `db.py` / `mailing_service.py` or via `dependencies.py`. :contentReference[oaicite:15]{index=15}

---

## 🧭 Roadmap (suggested)

- [ ] Add OpenAPI docs (`/docs`) & a minimal `requirements.txt`  
- [ ] Dockerize backend + DB  
- [ ] CI for tests (`pytest`)  
- [ ] Seed script for demo data (e.g., `realistic_products_with_images*.csv`) :contentReference[oaicite:16]{index=16}

---

## 📄 License

Add a LICENSE (MIT recommended for coursework unless your university requires otherwise).

---

## 👥 Contributors

See the contributors graph in GitHub Insights. :contentReference[oaicite:17]{index=17}
