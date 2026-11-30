# Jeet Vaghela

Solo founder, building from Junagadh, Gujarat.

I build backend systems for regulated financial infrastructure — the kind where a duplicate record or an unverified webhook is a real problem, not a warning in a log.

---

### What I'm building

**[RemitCore](https://github.com/jeetvaghela12/JvX_Nexus)** — cross-border compliance infrastructure for Indian banks.

Indian freelancers and small exporters lose 2–5% on every foreign payment and wait days for a FIRA certificate, so they leave their bank for PayPal or Wise. RemitCore is the data and compliance layer that lets a bank offer the same experience inside its own app.

The bank keeps the money and the customer. We never hold funds — which is also why no payment aggregator licence is required.

Working prototype. Python, FastAPI, PostgreSQL.

---

### Projects

**[Duplicate Order Guard](https://github.com/jeetvaghela12/duplicate-order-guard)**: a WooCommerce plugin that stops the same order from being placed twice by mistake (double clicks, page refreshes, resent requests). It claims each checkout with one atomic database insert, and it never blocks a sale if something goes wrong.

**[Open Source Contribution Analyzer](https://github.com/jeetvaghela12/opensource-contribution-analyzer)**: a daily dashboard of how fast WooCommerce, Jetpack and Gutenberg reply to pull requests from outside contributors. [Live dashboard](https://jeetvaghela12.github.io/opensource-contribution-analyzer/)

**[ClientShield](https://github.com/jeetvaghela12/clientshield)**: checks a new client's website and email with public DNS and domain records before you start unpaid work. First built at a hackathon. [Try it](https://jeetvaghela12.github.io/clientshield/)

---

### Open source

- **Jetpack**: [WP Abilities: Skip a category that is already registered](https://github.com/Automattic/jetpack/pull/55577) (pull request, open)
- **WooCommerce**: reproduced duplicate orders on WooCommerce 11.3.1 and traced the cause in [Prevent duplicate orders with modern payment gateways](https://github.com/woocommerce/woocommerce/issues/69865)

---

### What I work on

Backend and data modelling for money movement — idempotent recording, HMAC webhook verification against raw bytes, field-level encryption, duplicate detection, decimal-precision money handling.

Alongside that, the regulatory side: FEMA, RBI purpose codes, FIRA, and the outsourcing rules that decide what a technology vendor to a bank is allowed to do.

**Python · FastAPI · SQLAlchemy · PostgreSQL · REST APIs**

---

### Elsewhere

- Selected in the top 42 at the GIFT IFIH Young Builders Program startup hackathon
- Shortlisted for MeitY GENESIS EiR 3.0

---

[LinkedIn](https://www.linkedin.com/in/jeetvaghela12) · [jvxnexus.com](https://jvxnexus.com)