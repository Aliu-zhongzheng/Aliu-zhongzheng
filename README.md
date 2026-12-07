# Aliu Zhongzheng

PHP / Laravel full-stack developer. I build back-office automation where the output is a **draft for a human**, not a decision.

## Working on

**[saas-ai](https://github.com/Aliu-zhongzheng/saas-ai)** — Invoice intake and risk pre-screening for bookkeeping firms. Laravel 12 + Vue 3, multi-tenant with row-level isolation, eight deterministic risk rules that run before any model does. The disclaimer sits in the interface, not in the contract. · [Write-up](https://juejin.cn/post/7716008835849879578)

**[laravel-compat](https://github.com/Aliu-zhongzheng/laravel-compat)** — Static compatibility audit for legacy Laravel projects. Wraps PHPCompatibility 10.x and turns the output into a Markdown report you can hand to a client before quoting a migration.

## Stack

PHP 8.2 · Laravel 12 · MySQL 8 · Redis · queue workers · Sanctum
Vue 3 · TypeScript · Vite · Element Plus
DeepSeek / Qwen · OCR pipelines · OFD and XML e-invoice parsing

## What I take on

- **Legacy Laravel / PHP upgrades.** Audit first, report second, migration third. You get the list of what breaks before anyone touches code.
- **Multi-tenant SaaS.** Tenant isolation, sub-accounts, per-tenant quotas, usage metering with cost and billing tracked as separate ledgers.
- **AI inside an existing workflow.** Structured extraction, retrieval, drafting — placed where a deterministic rule can check the result afterwards.

## What I don't take on

- Generic CRUD outsourcing with no domain.
- Scope that keeps growing after the quote.
- Any job that needs me to promise accuracy on tax or accounting output. The code produces drafts; an accountant signs off. That boundary isn't negotiable.

## Contact

Open an issue on any repository — I read them.

中文沟通没问题。
