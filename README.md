# SavePlate - Technical Documentation Portfolio

> **Note:** This repository is a **technical showcase** of the SavePlate architecture and development process. It contains the documentation, architectural decisions, and work logs generated during the engineering of the platform.

## 🌟 About The Project
**SavePlate** is a marketplace platform connecting food establishments with consumers to sell surplus food at discounted prices.
It aims to fight food waste while providing affordable high-quality meals and extra revenue for partners.

## 🔗 Live Project
Access the live application here: **[saveplate.oconnector.tech](https://saveplate.oconnector.tech)**

## 👨‍💻 Engineering Contact
**Dev OConnector**  
📧 [dev@oconnector.tech](mailto:dev@oconnector.tech)

---

## 📚 Documentation Structure

The documentation follows a consolidated structure to ensure maintainability and clarity for 9+ engineers working in parallel.

### 1. [System State (STATE.md)](./SYSTEM_STATE.md)
The current snapshot of the system, including:
- **Architecture Overview:** Monorepo structure (React Frontend + Cloudflare Workers Backend).
- **Design Patterns:** Factory Pattern for API abstraction (Mock vs Real).
- **Security:** Secret management and environment variable handling.
- **Roadmap:** Next steps and known risks.

### 2. [Work Log (WORKLOG.md)](./WORKLOG.md)
A detailed chronological log of the engineering sessions, covering:
- **Audit:** Identifying security flaws (exposed secrets) and structural debt.
- **Refactoring:** Moving from a chaotic root structure to a clean `src/` architecture.
- **Testing:** Implementing automated testing pipelines with Vitest.

### 3. Architecture Decisions
See the `03_decisions_adr/` folder for Architecture Decision Records (ADRs).

---

## 🛠 Tech Stack

- **Frontend:** React, TypeScript, Vite, TailwindCSS.
- **Backend:** Cloudflare Workers, Hono, D1 Database.
- **Testing:** Vitest, React Testing Library.
- **CI/CD:** GitHub Actions (Planned), Cloudflare Wrangler.

## 🔒 Security Highlights

- **Secret Management:** Strict `.env` usage, no hardcoded secrets in source control.
- **API Abstraction:** Secure switching between Mock and Real APIs using Factory Pattern, preventing accidental production writes during development.

---

*This documentation repository allows external auditors and hiring managers to review the engineering quality without accessing the private source code.*
