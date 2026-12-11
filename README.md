# SaaSCorredora — Insurance Brokerage Management Platform

> A multi-tenant SaaS platform that lets insurance brokers manage clients, policies, renewals and documents for several brokerage companies from a single system.

🇪🇸 [Leer en español](README.es.md)

> **Note:** This repository is a project showcase. The source code is proprietary and private.

![Panel principal](docs/screenshots/dashboard.png.png)
![Panel principal](docs/screenshots/dashboard2.png.png)
![Pólizas](docs/screenshots/policies.png.png)
![Pólizas](docs/screenshots/policies2.png.png)
![Calendario](docs/screenshots/calendar.png.png)
![Calendario](docs/screenshots/calendar2.png.png)
![Recordatorio](docs/screenshots/recordatorio.png.png)
![Clientes](docs/screenshots/clientes.png.png)

## The problem

Insurance brokers keep track of many clients, policies and expiration dates, often across spreadsheets, paper files and chat messages. Missing a renewal means losing a client, and each brokerage needs its data kept strictly separate from the others.

## What it does

- **Client and policy management:** centralized records for clients, policies, insurers and insurance types.
- **Renewals and expiration calendar:** see upcoming expirations at a glance and track renewals.
- **Automatic reminders:** daily generation of reminders for policies about to expire, with push notifications to users.
- **Document management:** upload and store policy PDFs per brokerage.
- **Automatic data extraction from policy PDFs:** a separate Python microservice reads the text of a PDF and LLM models extract the key fields, with a fallback provider if the first one fails.
- **Roles and permissions:** three access levels per brokerage (administrator, agent and read-only viewer).
- **Subscription plans:** feature tiers (Basic, Pro, Enterprise) that unlock capabilities such as reports, multiple users and API access.
- **Superadmin panel:** manage all registered brokerages from one place.
- **Automated backups:** daily backups of the central database and of every brokerage's database to cloud storage.

## Architecture highlights

- **Database-per-tenant multi-tenancy.** Every brokerage gets its own isolated database and its own subdomain, with a central database that tracks tenants and their domains. This keeps customer data separated and makes per-client backups straightforward.
- **Microservice for PDF extraction.** The AI-based extraction runs as an independent Python service, so the main application stays simple and the extraction logic can evolve separately.
- **Scheduled background jobs.** Daily tasks update expired policies, generate reminders and run backups for every tenant.
- **Role-based access control** applied per tenant, plus a separate authentication guard for the superadmin.

## Tech stack

| Area | Technology |
|---|---|
| Backend | PHP, Laravel |
| Database | MySQL |
| Multi-tenancy | stancl/tenancy |
| Roles and permissions | spatie/laravel-permission |
| Frontend | TailwindCSS, Flowbite |
| Push notifications | Firebase Cloud Messaging |
| File and backup storage | Cloudflare R2 |
| PDF extraction service | Python, FastAPI, pdfplumber |
| AI extraction | LLM APIs with a fallback provider |
| Local environment | Docker (Laravel Sail) |
| Hosting and delivery | Linux server, Nginx, Cloudflare |

## My role

Solo developer: I designed and built the system end to end, including the data model, the multi-tenant architecture, the backend, the interface, the PDF extraction integration, the scheduled jobs and the production deployment.

## Challenges I solved

- Isolating each brokerage's data while keeping a single codebase and a central admin.
- Running scheduled tasks and backups across every tenant automatically.
- Turning unstructured policy PDFs into structured data reliably, with a fallback when an AI provider fails.
- Keeping permissions consistent across roles and subscription plans.

## Status

<!-- Edit this line: e.g. "In production with real users" / "Finished, pending launch" -->
pending launch.

## Contact

- LinkedIn: []
- Email: [developer.sebastian16@gmail.com]

## License

Proprietary. The source code is not publicly available.
