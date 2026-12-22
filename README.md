<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img src="./assets/hero-light.svg" alt="Hadi Khanian — Lead Engineer, commerce systems and applied AI" width="100%">
  </picture>
</p>

Hi, I'm **Hadi Khanian** — Lead Engineer at **Bina Business Development Consultants**, the team behind **Binacity**. I build the platform our projects run on, and the AI that works inside it. My work sits where engineering meets the P&L: the point of the code is that something sells better, costs less, or stops wasting someone's day.

Fifteen years at the same company, from assembling servers and running Linux boxes, through an LMS, Joomla and WordPress (70+ plugins in PHP), to the last four years building that platform and its assistant. That long arc is why I read a sales conversation and a query plan with the same reflexes.

Most of the production work lives in private repositories. What is public here are standalone tools, modules and experiments — the platform itself is not on GitHub.

### What I actually optimize for

- **Revenue** — conversion, basket recovery, retention, margin per order. A feature that does not move one of those numbers is decoration.
- **Hours back for the team** — the counter staff, the accountant, the marketer. The best automation is the one nobody has to think about.
- **Cost that holds at volume** — metered AI usage, queries that were measured, queues that drain, servers that do not page anyone at 3am.

### The platform

One modular core, configured per project. A storefront when the business sells; a catalog or a magazine when it publishes; a back office for orders, stock, accounting and support. Commerce is one shape of it, not the definition of it — the same core runs content sites, service businesses and internal tools, and the marketing side — SEO, content, media — sits on the same foundation instead of in a parallel campaign.

The point of that arrangement is speed without rot: a new project starts from a working platform instead of an empty repository, and every project inherits the same release, migration and monitoring discipline.

### The Bina Intelligence Engine

A layer inside the platform, not a separate product. It reads what the platform already knows — the live catalog, orders, ledgers — and acts on it: a copilot on the public site, an accounting assistant on real books and the ERP, a customer club that responds to what a customer actually does, an operations copilot for the team behind the counter.

Grounded in live data rather than guesses, tool-driven rather than chatty, metered so the economics hold, and Persian-first — RTL, typography, retrieval and phrasing that read as Persian rather than translated.

The hard part is not adding an LLM to a page. It is making the assistant grounded, useful, safe to operate and affordable at volume.

### Under the hood

The core production stack is PHP, Laravel, Vue/Inertia, PostgreSQL, Redis, Linux, Docker, Octane/FrankenPHP and CI/CD — that is where the years of depth are. A modular core — event bus, admin framework, per-project configuration — sits behind a fixed Inertia/Vue contract, so the product evolves without rewriting the frontend. Rust is the active direction for parts of the platform, moved one piece at a time with parity tests against existing behavior before anything moves. Operations are part of the product: hardening, supply-chain review, release automation.

### How I work

- Keep the frontend contract fixed while the backend changes underneath.
- Treat retrieval, tool use, cost and safety as product features, not afterthoughts.
- Ship the vertical slice, then harden it for production.
- Sit in the sales and marketing conversation; the real requirement is usually there, not in the ticket.

---

**Contact**  
[Bina Business Development Consultants](https://www.binacity.com/) · [LinkedIn](https://www.linkedin.com/in/hadikhanian/) · [GitHub](https://github.com/hadikhanian)
