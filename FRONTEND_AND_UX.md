# Frontend Engineering & Mobile WebKit UX (Deus Drone Shop)

---

## 1. Design System & Theme Architecture

The frontend (`frontend/src/`) is built with **React 18**, **Vite**, **Tailwind CSS**, and **Lucide** vector icons:

- **Semantic CSS Tokenization:** All colors are driven by CSS custom properties (`--background`, `--card`, `--foreground`, `--muted-foreground`, `--border`, `--accent`) rather than hardcoded utility colors.
- **WCAG AAA Contrast Compliance:** Supports seamless switching between Dark and Light themes while maintaining text contrast ratios $\ge 4.5:1$ on light surfaces.
- **4-State Availability Badges:** `ProductCard.jsx` and `ProductPage.jsx` render distinct semantic badges for `in_stock`, `waiting`, `testing`, and `preorder` inventory states.

---

## 2. Mobile WebKit OOM Mitigation & Touch Ergonomics

Mobile Safari (WebKit) aggressively terminates tabs experiencing excessive GPU compositor layer allocation or redundant DOM trees. The frontend enforces four structural safeguards:

1. **Complete Modal Unmounting:** Closed drawers, quick-order modals, and mobile menus return `null` (and inactive overlays enforce `display: none !important`), freeing `RenderLayerCompositor` GPU textures instead of hiding via `opacity: 0` or `visibility: hidden`.
2. **Breakpoint-Exclusive DOM Rendering:** The `useIsMobile(768)` hook ensures that mobile cards and desktop tables are never mounted simultaneously in the DOM.
3. **Centralized Viewport Handling:** Avoids attaching per-row `visualViewport` scroll/resize listeners across catalog lists.
4. **Touch Ergonomics:** Interactive controls, filter pills, and navigation buttons enforce minimum `44x44px` hit targets.

---

## 3. Automated End-to-End Verification & Load Benchmarks

The automated Python verification suite (`tests/test_react_migration.py`) validates every release across 8 functional blocks:

1. **Adaptive Healthcheck:** Polls `GET /health` expecting `status: healthy` and `database: sqlite_wal`.
2. **Production Bundle Purity:** Inspects compiled `frontend/dist` assets to guarantee 0 occurrences of forbidden/deprecated strings and 100% presence of required compliance markers.
3. **REST API & Filter Contracts:** Validates category counts, chemistry filters (`?chemistry=Si-C`), category filters (`?category=cells`), and absence of deprecated specification fields.
4. **Transactional Checkout & Feedback:** Exercises cart orders, quick orders, and consultation submissions end-to-end.
5. **Client Route Matrix:** Confirms `HTTP 200 OK` SPA fallback across all 16 client-side routes and vector favicon delivery.

### Concurrency Stress-Test Profile
- **Load Profile:** Up to 50 concurrent threads executing 1,000 HTTP requests against FastAPI + SQLite WAL.
- **Observed Throughput & Reliability:** Up to `69.5` RPS with `0.00%` 5xx errors and `147.0 ms` median latency at 10 concurrent threads.

---

## 4. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Compliance & Security Architecture](COMPLIANCE_AND_SECURITY.md)
