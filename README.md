# Knowledge App — Dynamic Verified Curriculum Seeds & Blueprints

Welcome to the official, public seed catalog for **Knowledge App**.

This repository hosts structured, human-verified educational blueprints, vendor documentation references, and career matrices used by the Knowledge App ecosystem across Android and Desktop platforms.

---

## Repository Structure

```text
knowledge-app-seeds/
├── seeds/
│   └── vendors.json          # Curated vendor catalogs (CyberArk, Fortinet, AWS, CTET, Ping)
├── roles/
│   └── skills_matrix.json    # Career Navigator matrices & indicative salary benchmarks
├── exams/
│   └── blueprints.json       # Certified exam objective mappings & practice blueprints
└── README.md
```

---

## Content Philosophy: Curated, Not Crawled

1. **Official Layer (Highest Trust):** Official vendor training documentation, product administration guides, and exam blueprints. We link and summarize; we do not re-host copyrighted material.
2. **Expert Layer:** Verified practitioners, conference talks (RSA, Black Hat, AWS re:Invent), and vetted educational lecture streams.
3. **Strictly Anti-Braindump:** This repository strictly prohibits leaked real exam questions. All practice materials represent original objective-mapped drills.

---

## Security & Anti-Tampering Controls

- **Transport:** Delivered worldwide via GitHub's TLS 1.3 Fastly/Cloudflare global edge network.
- **Protocol Neutrality:** All endpoints strictly enforce HTTPS schemes.
- **Schema Validation:** Ingesting clients validate catalog structure before updating on-device caches.
