# Accounting firm operations panel (Mexico)

An operations panel for Mexican accounting firms that manage many taxpayers (RFC): see at a glance which client needs attention and let automation do the repetitive work. All names, RFCs and amounts in the screenshots are fictional demo data.

![Client traffic lights](docs/01-client-traffic-lights.png)

## What it solves
An accountant with dozens of clients has to chase documents, deadlines and bank movements by hand. The panel turns that into a short, prioritized list: red clients first, with the reason shown.

## Features
- Clients (RFC) with tax regime and assigned accountant
- **Traffic light per client** (overdue tasks, invoices with problems, unreconciled movements) and a **task inbox** (manual and automatic tasks)
- **Obligations calendar** by tax regime; generates the month's tasks per client
- **CFDI 4.0**: secure XML upload, cross-check against the SAT **69-B** list, SAT bulk-download connector (simulated in the demo)
- **Bank reconciliation**: bank statements (CSV/Excel) matched against invoices by amount, date and RFC; the accountant accepts or rejects every match
- **Expense classification** suggested by rules or by AI (a **local model** via Ollama, or Claude): "AI proposes, rules verify, the accountant confirms" — nothing is applied without a person's approval
- English / Spanish interface

## Screenshots
| | |
|---|---|
| ![Obligations calendar](docs/02-obligations-calendar.png) | ![CFDI and expense proposals](docs/03-cfdi-expense-proposals.png) |
| ![Reconciliation proposal](docs/04-bank-reconciliation-proposal.png) | ![Matched movements](docs/05-bank-reconciliation-matched.png) |
| ![Task inbox](docs/06-task-inbox.png) | |

## Built-in quality
- 2FA login, data isolation per firm (PostgreSQL Row Level Security), audit log
- Hardened file parsing: XXE-safe XML, size limits, zip-bomb protection
- Automated tests, linting, type checks and security scan
- Docker deployment with automatic HTTPS

## Stack
Python · FastAPI · PostgreSQL · Next.js · TypeScript · Docker · local AI with Ollama (or Claude)

> The source code is private; a live demo is available on request. Demo video: coming soon.

🇲🇽 *Panel operativo para despachos contables: semáforo por cliente, CFDI, 69-B, conciliación bancaria y clasificación con IA local.*
