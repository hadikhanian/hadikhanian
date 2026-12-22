<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img src="./assets/hero-light.svg" alt="Hadi Khanian — AI commerce and platform engineer" width="100%">
  </picture>
</p>

Hi, I'm **Hadi Khanian** — an AI commerce and platform engineer. I design and ship the **Bina Intelligence Engine (IE)**, a production AI copilot and advisor for commerce.

Most AI commerce products stop at a chat box. IE is built as a layer across the whole business: it reads live catalog, order, and operational data; reasons over customer intent; recommends the next best action; and calls real tools to get work done. It serves customers on the storefront, supports the team behind the counter, and gives the business an advisor that understands what is actually happening.

### The Bina Intelligence Engine

IE is a multi-surface system, not a single storefront widget:

- **Storefront copilot** — product discovery, comparisons, availability, cart and order guidance, and natural Persian conversations grounded in the live catalog.
- **Operations copilot** — answers from orders, customers, inventory, and internal knowledge; retrieves the right context and takes action through tools instead of returning generic text.
- **Commerce advisor** — turns customer intent and catalog signals into recommendations, next-best actions, and human handoff when the conversation needs a person.
- **AI platform layer** — retrieval-augmented generation, tool calling, conversation state, voice and realtime channels, multi-provider model routing, usage metering, and per-project isolation.
- **Persian-first engineering** — RTL, typography, locale-aware retrieval, and responses that sound natural in Persian instead of translated.

The hard part is not adding an LLM to a page. It is making the assistant grounded, useful, safe to operate, and affordable at production volume. That is the work I care about.

### Platform engineering

The assistant sits on a modular commerce platform I build and maintain:

- Laravel and Rust services behind a fixed Inertia/Vue contract, so the product can evolve without rewriting the frontend.
- [`laravel-rust-modules`](https://github.com/hadikhanian/laravel-rust-modules) — a compiled-module runtime for Laravel for Rust, with typed providers, `modules_statuses.json`, priority registration, seeders, CLI, and runtime enable/disable. Published on crates.io.
- Commerce, ERP, payment, SMS, and analytics integrations; PostgreSQL, Redis, queues, Octane/FrankenPHP, SSR, and CI/CD.
- Security and operations as part of the product: Linux, Docker, server hardening, application security, supply-chain review, and release automation.

### Growth and media

I also work on the growth side of the same system: technical SEO, content architecture, video and media pipelines, and marketing operations. The point is not to run disconnected campaigns; it is to make the product, the content, and the assistant reinforce each other.

### How I work

- Ground AI in real data and measurable outcomes, not demos.
- Keep the frontend contract fixed while the backend changes underneath.
- Treat retrieval, tool use, cost, and safety as product features, not afterthoughts.
- Ship the vertical slice, then harden it for production.

---

**Contact**  
[Binacity](https://www.binacity.com/) · [LinkedIn](https://www.linkedin.com/in/hadi-khanian-432b3758/) · [GitHub](https://github.com/hadikhanian)
