# Compliance & Security Architecture (Deus Drone Shop)

---

## 1. Regulated Public & Defense Procurement Compliance

**Deus Drone Shop** is engineered to support decentralized institutional and defense-sector procurement workflows in alignment with public procurement regulations and marketplace standards:

1. **Primary Documentation Package:** Checkout, delivery, and institutional onboarding views explicitly structure the required primary accounting documents (supply contract, commercial invoice, delivery waybill, acceptance act, and per-unit manufacturer quality passport / QC certificate).
2. **Dynamic Technical Passport (`/product/:slug`):** Rather than static marketing copy, each product page renders verified telemetry directly from structured `specs_json` (operating frequencies, RF amplification stages, discharge currents, nominal voltages, and mass) paired with quality-certification disclosures.
3. **Non-Cash Institutional Settlement:** The checkout pipeline supports dedicated non-cash bank transfer workflows tailored to institutional finance departments and charitable procurement foundations.
4. **Terminology & Claims Governance:** Automated verification tests assert that unverified marketing claims or deprecated technical terms never enter the compiled production bundle.

---

## 2. Operational Security (OPSEC) & Threat Modeling

| Threat Category | Potential Attack Vector | Architectural Mitigation |
|---|---|---|
| **Spoofing / Weak Defaults** | Deploying public storefront with empty or default admin password | Fail-Fast `RuntimeError` in `app/main.py` if `ADMIN_PASSWORD` is unset or blank in `.env`. |
| **Information Disclosure (OPSEC)** | Exposing administrative portal links in public UI navigation | Complete removal of `/admin` links from public `Navbar`, mobile drawers, and `Footer`. |
| **Tampering / Unauthorized Writes** | Unauthenticated catalog or order-status mutation | Protected `api_admin_router` endpoints gated behind administrative session verification. |
| **SQLite WAL Permission Lockout** | Root-owned container processes creating `0644` `-wal`/`-shm` files | Strict non-root `appuser` (`1000:1000`) execution and CI/CD `chown`/`chmod` normalization. |
| **Network Exposure** | Direct external access to application port bypassing reverse proxy | Container binds strictly to loopback (`127.0.0.1:<APP_PORT>:<APP_PORT>`) behind Nginx TLS termination. |

---

## 3. Fail-Fast Startup & Secret Isolation

```python
# Enforced at module import in app/main.py before serving traffic
ADMIN_PASSWORD = os.getenv("ADMIN_PASSWORD")
if not ADMIN_PASSWORD or ADMIN_PASSWORD.strip() == "":
    raise RuntimeError("Critical security error: ADMIN_PASSWORD is not configured in .env")
```

- **Environment-Only Secrets:** Production credentials, session keys, and environment variables reside exclusively on the target host (`.env` with restricted permissions) and are never committed to Git or baked into Docker layers.
- **OPSEC Route Concealment:** Public-facing navigation (`Navbar.jsx`, `Footer.jsx`) contains zero references to `/admin`; administrative access is reachable only via direct URL navigation and valid authentication.

---

## 4. Database Backup & Recovery Resilience

- **Pre-Deploy Hot Snapshots:** Every CI/CD deployment creates a timestamped SQLite snapshot (`predeploy_YYYYMMDD_HHMMSS.db`) via an isolated utility container before pulling or restarting services.
- **Rolling Disk Protection:** Automated rotation retains only the 5 most recent backups, paired with `docker image prune` and `docker builder prune` to prevent overlayfs exhaustion.

---

## 5. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Frontend Engineering & Mobile UX](FRONTEND_AND_UX.md)
