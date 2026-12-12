# Jeet Vaghela

Software engineer from Junagadh, Gujarat, India. I write PHP, Python and JavaScript, and these days I spend most of my time inside the WordPress and WooCommerce codebases.

I like the parts of software that break quietly: a webhook that arrives twice, a checkout submitted three times in one second, a test that passes on my laptop and fails on a clean machine. Most of what I build is about getting those cases right, and writing down how.

<a href="https://www.linkedin.com/in/jeetvaghela12"><img src="assets/linkedin.svg" height="36" alt="LinkedIn: jeetvaghela12"></a>&nbsp;
<a href="mailto:jeetvaghelaj@gmail.com"><img src="assets/email.svg" height="36" alt="Email: jeetvaghelaj@gmail.com"></a>

---

### Tech I use

<img src="https://skillicons.dev/icons?i=php,wordpress,mysql,py,fastapi,postgres,js,react,html,css,git,githubactions,docker,linux&perline=7" alt="PHP, WordPress, MySQL, Python, FastAPI, PostgreSQL, JavaScript, React, HTML, CSS, Git, GitHub Actions, Docker, Linux">

Also: WooCommerce, WP-CLI, wp-env, PHPCS, PHPUnit, SQLAlchemy, pytest

---

### Open source

- <a href="https://github.com/Automattic/jetpack/pull/55577"><img src="https://img.shields.io/github/pulls/detail/state/Automattic/jetpack/55577?label=Jetpack%20PR%20%2355577" alt="Jetpack pull request 55577 status" align="top"></a> [WP Abilities: Skip a category that is already registered](https://github.com/Automattic/jetpack/pull/55577)
- <a href="https://github.com/woocommerce/woocommerce/issues/69865"><img src="https://img.shields.io/github/issues/detail/state/woocommerce/woocommerce/69865?label=WooCommerce%20issue%20%2369865" alt="WooCommerce issue 69865 status" align="top"></a> Reproduced duplicate orders on WooCommerce 11.3.1 and traced the cause in [Prevent duplicate orders with modern payment gateways](https://github.com/woocommerce/woocommerce/issues/69865)
- Feedback on the experimental Extensible abilities API in WooCommerce, after adding it to my own plugin: [discussion #70044](https://github.com/woocommerce/woocommerce/discussions/70044)
---

### Projects

**[Duplicate Order Guard](https://github.com/jeetvaghela12/duplicate-order-guard)** (PHP, WordPress) [![Lint](https://github.com/jeetvaghela12/duplicate-order-guard/actions/workflows/lint.yml/badge.svg)](https://github.com/jeetvaghela12/duplicate-order-guard/actions/workflows/lint.yml)

A WooCommerce plugin that stops the same order from being placed twice by mistake. Each checkout is claimed with one atomic database insert, and the plugin never blocks a sale if something goes wrong. If a duplicate still gets through, for example on the Checkout block, it is put on hold with a note before anyone ships it. AI agents that use the WooCommerce MCP server can see these flagged orders too. The WordPress Coding Standards and a PHP 7.4 to 8.4 check run on every push.

**[Open Source Contribution Analyzer](https://github.com/jeetvaghela12/opensource-contribution-analyzer)** (Python, GitHub Actions) | [live dashboard](https://jeetvaghela12.github.io/opensource-contribution-analyzer/) [![Tests](https://github.com/jeetvaghela12/opensource-contribution-analyzer/actions/workflows/tests.yml/badge.svg)](https://github.com/jeetvaghela12/opensource-contribution-analyzer/actions/workflows/tests.yml)

A daily dashboard of how fast WooCommerce, Jetpack and Gutenberg reply to pull requests from outside contributors, and which ones nobody has answered yet.

**[ClientShield](https://github.com/jeetvaghela12/clientshield)** (JavaScript) | [try it](https://jeetvaghela12.github.io/clientshield/) [![Tests](https://github.com/jeetvaghela12/clientshield/actions/workflows/tests.yml/badge.svg)](https://github.com/jeetvaghela12/clientshield/actions/workflows/tests.yml)

Checks a new client's website and email with public DNS and domain records before you start unpaid work. First built in 22 hours at a hackathon.

**[RemitCore by JvX Nexus](https://github.com/jeetvaghela12/JvX_Nexus)** (Python, FastAPI, PostgreSQL), paused [![Tests](https://github.com/jeetvaghela12/JvX_Nexus/actions/workflows/tests.yml/badge.svg)](https://github.com/jeetvaghela12/JvX_Nexus/actions/workflows/tests.yml)

A compliance layer that lets an Indian bank collect international payments for freelancers inside its own app. Signed webhooks, idempotent payment records, field-level encryption, and tests against a real PostgreSQL database.

---

### Experience

**AI Coding Trainer, DataAnnotation** (remote, contract) | September 2026 to now
- Created and reviewed 50+ coding tasks used to train and evaluate AI coding agents, built on real public open-source repositories in Python and JavaScript, including React and Svelte web apps.
- For each task: find a real bug or missing feature in an unfamiliar codebase, write a clear spec and a reference fix, and write tests that pass only for a correct fix while protecting the behaviour that already works.
- Reviewed other contributors' tasks and repaired weak tests, rubrics and graders.
- Wrote Gujarati prompts with English grading rubrics for language evaluation.

**Founder, JvX Nexus** | June 2026 to September 2026
- Built RemitCore on my own, from the data model and webhook security to reading the RBI and FEMA rules it had to follow.
- Selected in the top 42 of the GIFT IFIH Young Builders Program. The idea reached the final screening of MeitY GENESIS EiR 3.0.
- Paused the company in September 2026. The [README](https://github.com/jeetvaghela12/JvX_Nexus#the-story) explains why and what I learned.

---

### How I work

- I reproduce a bug before I change any code, and I keep the reproduction as a test.
- I write status honestly: what works, what is mocked, and what is not built yet.
- I think about the person on the other side: the shopper who taps "Place order" twice, the contributor whose pull request nobody has answered.
- I write things down. Almost all of my work so far has been remote and in writing.
- I use AI coding tools every day, and I review and test what they produce before it ships.

