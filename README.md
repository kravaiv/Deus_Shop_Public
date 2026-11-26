# DEUS DRONE SHOP: FULL-STACK E-COMMERCE & REGULATED PROCUREMENT ARCHITECTURE
> **React 18 + Tailwind CSS SPA, FastAPI REST API, SQLite WAL Persistence, and Defense Procurement Compliance Showcase**

[![Specification](https://img.shields.io/badge/Specification-IEEE%201016%20Conventions-purple.svg)]()
[![Frontend](https://img.shields.io/badge/Frontend-React%2018%20%2B%20Vite%20%2B%20Tailwind-blue.svg)]()
[![Backend](https://img.shields.io/badge/Backend-FastAPI%20REST%20API-green.svg)]()
[![Storage](https://img.shields.io/badge/Storage-SQLite%20WAL%20(Non--Root)-orange.svg)]()
[![Compliance](https://img.shields.io/badge/Compliance-Regulated%20Procurement%20Workflow-red.svg)]()
[![CI/CD](https://img.shields.io/badge/CI%2FCD-Docker%20GHCR%20%2B%20Hot%20Backup-blue.svg)]()

---

> [!NOTE]
> **Repository Scope & Architectural Showcase**:
> This repository serves as a **System Architecture & Technical Specifications Showcase** presenting the full-stack design, SPA middleware architecture, regulated procurement compliance workflows, mobile WebKit OOM mitigations, and CI/CD deployment standards of the **Deus Drone Shop** platform.
> Production code, commercial product catalogs, pricing, and operational databases are maintained in a private repository.

---

## 1. Executive Summary

**Deus Drone Shop** is a full-stack e-commerce and institutional procurement platform engineered for unmanned aerial system (UAS) power assemblies, battery cells, and RF communications hardware.

Key engineering pillars demonstrated in this architecture:
- **Unified SPA + REST Monolith:** `React 18 + Vite` single-page application served directly by `FastAPI` via custom SPA-fallback middleware (`app/main.py`) with clean `/api/*` separation.
- **Regulated Institutional Procurement Compliance:** Built-in support for decentralized defense and public-sector procurement workflows (standardized primary documentation sets, non-cash institutional settlement, and dynamic per-unit technical quality passports).
- **Operational Security (OPSEC):** Fail-Fast `ADMIN_PASSWORD` startup validation, complete concealment of administrative entry points from public navigation, and non-root container execution (`UID/GID 1000:1000`).
- **Mobile WebKit Stability:** Strict DOM unmounting of closed modals/drawers, exclusive mobile/desktop viewport rendering (`useIsMobile(768)`), `>= 44x44px` touch targets, and WCAG AAA Light/Dark contrast compliance.
- **Automated Verification & CI/CD:** End-to-end Python regression suite validating API contracts, production bundle purity, and stress-tested concurrency (`0` 5xx errors under 50-thread load).

---

## 2. High-Level Architecture

```mermaid
graph TD
    subgraph Client ["Presentation Tier (React 18 + Vite + Tailwind)"]
        SPA["SPA Router (Catalog, Product Passport, Cart, Checkout, Delivery)"]
        AdminUI["Concealed Admin Console (/admin)"]
        Theme["Semantic CSS Variables (WCAG AAA Light & Dark Themes)"]
        MobileGuard["useIsMobile(768) + Modal Unmount Guard"]
    end

    subgraph Gateway ["Application & Middleware Tier (FastAPI)"]
        SPAMW["SPA Fallback Middleware (Excludes /api, /static, /assets, /health)"]
        AuthGuard["Fail-Fast ADMIN_PASSWORD Startup Guard & Session Auth"]
        StoreAPI["Storefront REST Router (app/routes/store.py)"]
        AdminAPI["Admin REST Router (app/routes/admin.py)"]
        HealthEP["Adaptive Healthcheck Endpoint (/health)"]
    end

    subgraph Persistence ["Data Tier (SQLite WAL)"]
        DB[("SQLite 3 (WAL Mode, Foreign Keys ON)")]
        Uploads["Static Product Media Storage"]
    end

    SPA --> SPAMW
    AdminUI --> SPAMW
    Theme --> SPA
    MobileGuard --> SPA
    SPAMW --> StoreAPI
    SPAMW --> AdminAPI
    SPAMW --> HealthEP
    AdminAPI --> AuthGuard
    StoreAPI --> DB
    AdminAPI --> DB
    AdminAPI --> Uploads
```

---

## 3. Technical Stack

| Tier | Technology | Purpose |
|---|---|---|
| **Frontend Framework** | React 18, Vite, Tailwind CSS, Lucide Icons | Fast SPA with semantic design tokens and zero-hardcode theming |
| **Backend API** | Python 3.12, FastAPI, Uvicorn | Async REST API (`/api/*`) + SPA static asset & fallback serving |
| **Database** | SQLite 3 (`journal_mode=WAL`, `foreign_keys=ON`) | Single-file ACID storage with non-blocking concurrent reads |
| **Containerization** | Docker (`python:3.12-slim`), non-root `appuser` (`1000:1000`) | Isolated runtime with persistent `./data`, `./static/uploads`, `./backups` volumes |
| **Reverse Proxy** | Nginx + Cloudflare Origin SSL | TLS termination and local port isolation (`127.0.0.1:<APP_PORT>`) |
| **CI/CD & QA** | GitHub Actions (`linux/amd64`), GHCR, Python `unittest`/E2E | Automated image build, pre-deploy hot SQLite backup, adaptive `/health` poll |

---

## 4. Core Functional Capabilities

1. **Multi-Chemistry Technical Catalog:** Filtering across hardware categories (`cells`, battery packs, RF modules) and chemistries (`Li-ion`, `Si-C`, `Hardware`, `RF Hardware`), platform compatibility tags, and full-text SKU/formula search.
2. **4-State Semantic Availability FSM:** Supports `in_stock`, `waiting`, `testing`, and `preorder` states across catalog cards, product pages, and admin editors.
3. **Dynamic Technical Product Passport:** Renders structured JSON specifications (`specs_json`: frequencies, amplifier stages, discharge currents, voltages, weights) and manufacturer quality-control compliance notes per SKU.
4. **Dual Checkout Flows:** Supports standard multi-item cart checkout and one-click quick orders, generating deterministic daily order identifiers (`YYYYMMDD-XXXX`).
5. **Regulated Procurement & Institutional Settlement:** Dedicated delivery, about, and checkout flows detailing non-cash settlement and primary document packages (contract, invoice, waybill, acceptance act, quality passport).
6. **Concealed Admin Operations Console:** Protected CRUD for products, categories, stock statuses, order lifecycle management, and customer feedback triage.

---

## 5. Specifications & Documentation Index

- **[System Architecture Specification](ARCHITECTURE.md)** — IEEE 1016 layered design, SPA fallback middleware, SQLite WAL ER schema, API contracts, and CI/CD pipeline.
- **[Compliance & Security Architecture](COMPLIANCE_AND_SECURITY.md)** — Regulated procurement workflow, OPSEC route concealment, Fail-Fast secret guards, and STRIDE threat model.
- **[Frontend Engineering & Mobile UX](FRONTEND_AND_UX.md)** — Semantic Light/Dark theming, WebKit OOM mitigations, bundle purity assertions, and load-test verification.
