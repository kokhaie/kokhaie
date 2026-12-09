### Hi, I'm Mohammad Reza Kokhaie 👋

**Backend & Distributed Systems Engineer** with **5+ years** of experience building correctness-critical financial ledgers, real-time market-data engines, and distributed IoT control planes in **Python**, **Go**, and **PostgreSQL**.

🌐 **Portfolio & Case Studies:** [k0kh.ir](https://k0kh.ir) · 💼 **LinkedIn:** [linkedin.com/in/mohammadrezakokhaie](https://www.linkedin.com/in/mohammadrezakokhaie) · 📝 **Medium:** [@kokh](https://medium.com/@kokh) · ✉️ **Email:** hello@k0kh.ir

---

### Core Stack

- **Languages & Frameworks:** Python (`asyncio`, FastAPI, Django/DRF, SQLAlchemy 2.0, `asyncpg`, Pydantic, Celery & RedBeat), Go (`goroutines`, `channels`, `sync.RWMutex`), SQL
- **Data & Storage:** PostgreSQL (indexing, `EXPLAIN (ANALYZE, BUFFERS)`, MVCC, `FOR UPDATE` & optimistic locking), Redis (Cache-Aside, Pub/Sub), Parquet, SQLite WAL, Alembic
- **Real-Time & Distributed Systems:** WebSockets, Centrifugo, MQTT (`EMQX` Auth/ACL/DataBridge), Double-Entry & Atomic Multi-Leg Ledgers (`Blnk`), Idempotent REST APIs
- **Infrastructure & Testing:** Docker, Docker Compose, Nginx, GitHub Actions CI/CD, Sentry, S3/MinIO, TDD (`pytest`, `go test -race`)

---

### Featured Repositories & Architecture Case Studies

| Project | Stack | Focus & Outcomes | Links |
|---|---|---|---|
| **Crypto Market Data & Signal Engine** | Go, Python `asyncio`, LightGBM, Optuna, SHAP, SQLite WAL | 10-exchange real-time WS order-book scanner, Go `walkBook` L2 slippage guard, 6-month walk-forward arbitrage ML (**93.36% OOS / 96.59% WF precision**), and 12-phase pump-signal falsification study | [Repo](https://github.com/kokhaie/crypto-market-engine) · [ML Report](https://github.com/kokhaie/crypto-market-engine/tree/main/ml-pipeline) · [Case Study](https://k0kh.ir/projects/market-data-pipeline) |
| **Multi-Entity Financial Ledger** | Python, FastAPI, PostgreSQL, Blnk, SQLAlchemy 2.0 | Bilateral double-entry bookkeeping across custody wallets & exchangers (`atomic=True`), `asyncio.gather()` Temporal Validation replay engine, and 84 TDD suites | [Case Study](https://k0kh.ir/projects/financial-ledger) |
| **OxxaWeb IoT Control Plane** | Python, Django/DRF, EMQX, Celery, RedBeat, Redis | Dynamic EMQX HTTP auth/ACL hooks, DataBridge ingestion, astronomical (`ephem`) & weather scene automation (**+40% task throughput**), and OTA firmware delivery | [Repo](https://github.com/kokhaie/IoT-Platform-API) · [Case Study](https://k0kh.ir/projects/iot-control-plane) |
| **Smart-Refrigerator-Demo** | C (ESP-IDF), ESP32-S3, KiCad, CAD | Modular connected appliance prototype with firmware, schematic/PCB layout, enclosure DXFs, and live BOM | [Repo](https://github.com/kokhaie/Smart-Refrigerator-Demo) · [Projects](https://k0kh.ir/projects) |
| **Smart-Switch Firmware** | C++ (PlatformIO), ESP8266, MQTT/WSS | 1/2/3-gang Wi-Fi smart switch firmware with MQTT over WSS, NeoPixel state feedback, and OTA updates | [Repo](https://github.com/kokhaie/Firmware) |
| **Searx** | Nuxt 4, Vue 3, Tailwind CSS v4 | Keyboard-first monochrome frontend for SearXNG | [Repo](https://github.com/kokhaie/Searx) |

---

### Experience Snapshot

- **Backend & Systems Engineer (Independent Project)** · *Crypto Market Data & Signal Engine* (Jul 2026 – Present)
- **Backend Engineer** · *Exco Bookkeeping Platform* (Oct 2025 – Jul 2026) — FastAPI + Blnk immutable double-entry ledger & Temporal Validation engine
- **AIoT Product Engineer** · *Lina Industrial Group* (Feb 2024 – Jun 2025) — YOLOv8 LPR pipeline, industrial PLC/HMI backup automation, Odoo ERP & IoT lock
- **Python Backend Engineer** · *Nouyan Houshmand* (Aug 2021 – Feb 2024) — Django + EMQX smart-home platform & Celery/RedBeat scene engine
