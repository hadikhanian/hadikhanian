<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img src="./assets/hero-light.svg" alt="Hadi Khanian — Lead Engineer, commerce systems and applied AI" width="100%">
  </picture>
</p>

Hi, I'm **Hadi Khanian** — Lead Engineer at **Bina Business Development Consultants**, the team behind **Binacity**. I build the commerce systems our projects run on, and the AI that works inside them. My work sits where engineering meets the P&L: the point of the code is that something sells better, costs less, or stops wasting someone's day.

Nineteen years at the same company, from assembling servers and running Linux boxes, through an LMS, Joomla and WordPress (70+ plugins in PHP), to the last four years building the platform and the assistant behind every live project. That long arc is why I read a sales conversation and a query plan with the same reflexes.

Most of the production work lives in private repositories. What is public here are standalone tools, modules and experiments — the platform itself is not on GitHub.

### What I actually optimize for

- **Revenue** — conversion on the storefront, basket recovery, retention in the customer club, margin per order. A feature that does not move one of those numbers is decoration.
- **Hours back for the team** — the counter staff, the accountant, the marketer. The best automation is the one nobody has to think about.
- **Cost that holds at volume** — metered AI usage, queries that were measured, queues that drain, servers that do not page anyone at 3am.

### The Bina Intelligence Engine

One assistant, several jobs, all in production:

- **Storefront copilot** — product discovery, comparison, availability, cart and order guidance, in natural Persian grounded in the live catalog.
- **Accounting and ERP assistant** — connected to the cloud accounting system and the ERP, answering from real ledgers and documents instead of guessing.
- **Customer club (CMP)** — segmentation, loyalty mechanics and intelligent discounts that respond to what a customer actually does.
- **Operations copilot** — orders, customers, inventory and internal knowledge, with tools that act rather than chat.
- **Platform layer** — retrieval over live data, tool calling, conversation state, voice and realtime channels, multi-provider routing, usage metering, per-project isolation.
- **Persian-first** — RTL, typography, locale-aware retrieval, answers that read as Persian rather than translated.

The hard part is not adding an LLM to a page. It is making the assistant grounded, useful, safe to operate and affordable in volume.

### The platform underneath

- A modular Laravel core — event bus, admin framework, per-project configuration — behind a fixed Inertia/Vue contract, so the product evolves without rewriting the frontend.
- Commerce, ERP, payment, SMS and analytics integrations; PostgreSQL, Redis, queues, Octane/FrankenPHP, SSR, CI/CD.
- The platform is moving onto Rust, one piece at a time, with parity tests against existing behavior before anything moves.
- Security and operations as product features: Linux, Docker, hardening, supply-chain review, release automation.

### The modules, and what they are for

Accounting and ERP bridges, customer club and loyalty, coupons and intelligent discounting, inventory and shared stock, shipping rules, ticketing, CMS and SEO tooling. Each one exists because a business process was costing someone money or time — not because a framework made it easy. Technical SEO, content architecture and media pipelines sit in the same layer: the product, the content and the assistant are supposed to reinforce each other.

### How I work

- Keep the frontend contract fixed while the backend changes underneath.
- Treat retrieval, tool use, cost and safety as product features, not afterthoughts.
- Ship the vertical slice, then harden it for production.
- Sit in the sales and marketing conversation; the real requirement is usually there, not in the ticket.

---

**Contact**  
[Bina Business Development Consultants](https://www.binacity.com/) · [LinkedIn](https://www.linkedin.com/in/hadikhanian/) · [GitHub](https://github.com/hadikhanian)
