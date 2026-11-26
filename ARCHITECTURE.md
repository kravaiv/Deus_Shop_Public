# System Architecture Specification (Deus Drone Shop)
> **Structured following IEEE 1016 SDD conventions**

---

## 1. Architectural Goals & Design Philosophy

**Deus Drone Shop** follows a clean **SPA + REST API Modular Monolith** pattern designed for predictable deployment, low operational overhead, and high read concurrency.

1. **Single-Container Delivery:** FastAPI serves both `/api/*` REST endpoints and the compiled Vite production bundle (`frontend/dist`), eliminating cross-origin deployment complexity.
2. **Zero-Config ACID Persistence:** SQLite 3 in Write-Ahead Logging (`WAL`) mode with strict foreign keys (`PRAGMA foreign_keys=ON`) supports concurrent storefront reads and admin/order writes without external database daemons.
3. **Structured Extensibility:** Product technical passports, add-ons, platform compatibility lists, and galleries are stored as validated JSON columns alongside indexed relational attributes.

---

## 2. Layered System Decomposition & SPA Middleware

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Client Browser
    participant MW as FastAPI SPA Middleware
    participant Static as Static / Assets Mount
    participant API as REST Routers (store / admin)
    participant DB as SQLite 3 WAL

    Browser->>MW: HTTP GET /product/pack-6s2p
    MW->>MW: Check prefix (/api, /static, /assets, /health)
    alt Frontend Route (SPA)
        MW-->>Browser: Serve frontend/dist/index.html (200 OK)
        Browser->>API: Fetch GET /api/products/pack-6s2p
        API->>DB: Read-only WAL query + JSON parse
        DB-->>API: Product + Specs DTO
        API-->>Browser: 200 OK JSON
    else API or Static Request
        MW->>API: Forward directly to router or StaticFiles
    end
```

The custom HTTP middleware (`app/main.py`) cleanly separates backend endpoints from client-side routing:
- Requests matching `/api/*`, `/static/*`, `/assets/*`, or `/health` pass directly to backend handlers.
- All other `GET` requests resolve physical files in `frontend/dist` (e.g., vector favicons) or fall back to `frontend/dist/index.html` for React Router navigation.

---

## 3. Relational Schema & Entity-Relationship Model

```mermaid
erDiagram
    categories ||--o{ products : "category_id (CASCADE)"

    categories {
        int id PK
        string slug UK
        string name
        text description
        int sort_order
        int is_active
    }

    products {
        int id PK
        string sku UK
        string slug UK
        int category_id FK "CASCADE"
        string name
        int price
        int old_price
        string stock_status "in_stock, waiting, testing, preorder"
        int stock_qty
        string config_formula
        string chemistry "Li-ion, Si-C, Hardware, RF Hardware"
        string capacity_ah
        int weight_g
        string flight_time_min
        text compatible_platforms_json
        text addons_json
        text specs_json
        text gallery_json
        int is_featured
        int is_active
    }

    orders {
        int id PK
        string order_number UK
        string order_type "cart, quick"
        string customer_name
        string customer_phone
        string delivery_method
        string payment_method
        text items_json
        int total_amount
        string status "new, processing, shipped, completed, cancelled"
        text admin_notes
        string created_at
    }

    feedback {
        int id PK
        string name
        string phone
        string email
        string subject
        text message
        string status "new, resolved"
        text admin_notes
        string created_at
    }
```

---

## 4. REST API Contract Summary

### 4.1. Public Storefront Router (`app/routes/store.py`)
- `GET /api/categories` — Lists active hardware categories ordered by `sort_order`.
- `GET /api/products` — Supports multi-dimensional filtering (`category`, `chemistry`, `platform`, `search`, `sort_by`).
- `GET /api/products/{slug}` — Returns full product details and parsed `specs`, `addons`, `compatible_platforms`, and `gallery`.
- `POST /api/orders` — Creates cart or quick orders with deterministic sequence numbering and JSON line-item snapshots.
- `POST /api/feedback` — Captures customer/institutional consultation inquiries.

### 4.2. Protected Admin Router (`app/routes/admin.py`)
- `POST /api/admin/login` — Authenticates administrative sessions against the environment-enforced `ADMIN_PASSWORD`.
- `GET/POST/PUT/DELETE /api/admin/products` — Full catalog CRUD, chemistry classification, `stock_status` management, and media uploads.
- `GET/PUT /api/admin/orders` — Order lifecycle transitions (`new` -> `processing` -> `shipped` -> `completed` / `cancelled`) and internal notes.
- `GET/PUT/DELETE /api/admin/feedback` — Inquiry triage and resolution.

---

## 5. Order Fulfillment Lifecycle (FSM)

```mermaid
stateDiagram-v2
    [*] --> new: Cart Checkout or Quick Order
    new --> processing: Manager Verification & Document Prep
    processing --> shipped: Carrier Dispatch / Handover
    shipped --> completed: Delivery & Acceptance Confirmed
    new --> cancelled: Order Cancelled
    processing --> cancelled: Order Cancelled
    completed --> [*]
    cancelled --> [*]
```

---

## 6. Containerization & CI/CD Deployment Pipeline

```mermaid
graph LR
    Push["Merge to main"] --> Build["GitHub Actions (ubuntu-latest / linux/amd64)"]
    Build --> GHCR["Push Image to GHCR"]
    GHCR --> Backup["Pre-Deploy Hot SQLite Backup (5-Snapshot Rotation)"]
    Backup --> Prune["Docker Image & Builder Prune"]
    Prune --> Up["docker compose up -d (127.0.0.1:<APP_PORT>)"]
    Up --> Chown["Normalize Volume Ownership (1000:1000)"]
    Chown --> Poll["Adaptive /health Poll (2s interval, >=30s)"]
```

- **Non-Root Runtime:** `Dockerfile` (`python:3.12-slim`) runs as `appuser` (`UID/GID 1000:1000`), aligning host volume permissions (`./data`, `./static/uploads`, `./backups`) to prevent SQLite WAL `readonly database` errors.
- **Diagnostic Fail-Safe:** If `/health` fails to report `healthy` within the timeout window, the deployment script automatically prints `docker ps -a` and the trailing 100 lines of container logs before exiting.

---

## 7. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [Compliance & Security Architecture](COMPLIANCE_AND_SECURITY.md)
- [Frontend Engineering & Mobile UX](FRONTEND_AND_UX.md)
