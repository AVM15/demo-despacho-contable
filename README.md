# Accounting firm operations panel (Mexico)

An operations panel for Mexican accounting firms that manage many taxpayers (RFC): see at a glance which client needs attention and let automation do the repetitive work.

## Features
- Clients (RFC) with tax regime and assigned accountant
- **Traffic light per client** and a **task inbox** (manual and automatic tasks)
- Obligations calendar by tax regime
- **CFDI 4.0**: secure XML upload, cross-check against the SAT **69-B** list, SAT bulk-download connector (simulated in the demo)
- **AI-assisted bank reconciliation**: bank statements (CSV/Excel) matched against invoices; expense classification suggested by rules or AI, always confirmed by the accountant ("AI proposes, rules verify")
- English / Spanish interface

## Built-in quality
- 2FA login, data isolation per firm (PostgreSQL Row Level Security), audit log
- Hardened file parsing: XXE-safe XML, size limits, zip-bomb protection
- Automated tests, linting, type checks and security scan

## Stack
Python · FastAPI · PostgreSQL · Next.js · TypeScript · Docker · Claude AI (local AI with Ollama planned)

> Screenshots and demo video: coming soon. The source code is private; contact me for a live demo.

🇲🇽 *Panel operativo para despachos contables: semáforo por cliente, CFDI, 69-B y conciliación bancaria con IA.*
