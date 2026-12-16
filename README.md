# Awesome-Personal-Finance-Credit-Monitoring

# Top Personal Finance & Credit Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Budgeting Apps, Credit Intelligence & Self-Hosted Finance Managers*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Personal Finance & Credit Monitoring**. These tools help individuals track spending, build budgets, monitor credit health, and manage investments—spanning commercial all-in-one apps (Credit Karma, YNAB, Monarch) and self-hosted alternatives that keep financial data on your own machine.

**Examples** include Intuit Credit Karma, NerdWallet, Experian, Credit Sesame, YNAB, Monarch Money, Rocket Money, Empower, Simplifi by Quicken, PocketGuard, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature open-source foundation for budgeting and expense tracking**, though **credit monitoring specifically has no direct open-source equivalent**—credit scores come from bureau data that requires regulated access. **Actual Budget** is the standout: MIT-licensed, local-first envelope budgeting with 30,000+ GitHub stars and active development, explicitly positioned as a YNAB/Monarch/Rocket Money alternative . **Firefly III** offers a broader self-hosted personal finance manager with double-entry bookkeeping . **Ghostfolio** covers wealth and investment tracking as an Empower/Personal Capital alternative . The gap versus SaaS is credit bureau integration—no open-source project pulls FICO or VantageScore data from Experian/Equifax/TransUnion.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Intuit Credit Karma](https://www.creditkarma.com/)**  
  Free credit score monitoring (VantageScore from TransUnion and Equifax) with personalized recommendations for cards, loans, and refinancing. Monetizes through partner offers.

- **[NerdWallet](https://www.nerdwallet.com/)**  
  Financial comparison platform with free credit score access and editorial reviews of cards, loans, and banking products.

- **[Experian](https://www.experian.com/)**  
  One of the three major credit bureaus; offers direct credit monitoring, score access, and identity theft protection products.

- **[Credit Sesame](https://www.creditsesame.com/)**  
  Free credit score monitoring with identity protection and credit card recommendations; monetizes through partner offers.

- **[YNAB (You Need A Budget)](https://www.ynab.com/)**  
  Envelope budgeting app built around the "give every dollar a job" method. Subscription-based (~$109/year); cloud-first with bank sync.

- **[Monarch Money](https://www.monarchmoney.com/)**  
  All-in-one personal finance platform combining budgeting, investments, and net worth tracking; subscription-based, cloud-first.

- **[Rocket Money](https://www.rocketmoney.com/)**  
  Subscription cancellation and bill negotiation service combined with expense tracking; monetizes through premium subscriptions and savings share.

- **[Empower (formerly Personal Capital)](https://www.empower.com/)**  
  Wealth management and net worth tracking with free tools; monetizes through advisory services for high-net-worth clients.

- **[Simplifi by Quicken](https://www.quicken.com/)**  
  Personal finance app with budgeting, spending plans, and investment tracking; subscription-based.

- **[PocketGuard](https://pocketguard.com/)**  
  Budgeting app focused on "how much can I safely spend" after bills and savings goals; subscription-based.

## Open-Source GitHub Projects

- **[Actual Budget](https://github.com/actualbudget/actual)**  
  The leading open-source **envelope budgeting** app (MIT, **30,833 GitHub stars**, active daily development) . **Local-first**: data lives on your device and works fully offline; sync happens in the background across devices . **Key capabilities**: envelope budgeting assigning real cash to categories, **bank sync via goCardless (EU/UK) and SimpleFIN (US/Canada)**, transaction imports (QIF, OFX, QFX, CAMT.053, CSV), split transactions, **YNAB4 and nYNAB importers** for switching from YNAB, optional **end-to-end encryption**, and API access . **Self-hosted sync server** means your data never touches a third-party service unless you choose bank sync . **Best for**: YNAB users wanting a self-hosted, privacy-first alternative with envelope budgeting and bank sync options.

- **[Firefly III](https://github.com/firefly-iii/firefly-iii)**  
  Self-hosted personal finance manager (**25,470 GitHub stars**) with **double-entry bookkeeping**, budgets, rules, recurring transactions, and a REST API . Budgeting workflow is **calendar-month-oriented** rather than envelope-based . **Best for**: users wanting a broader personal finance manager with accounting-grade double-entry ledger and budgets, accepting a steeper learning curve than Actual.

- **[Ghostfolio](https://github.com/ghostfolio/ghostfolio)**  
  Open-source **wealth management** software for tracking stocks, ETFs, and crypto—explicitly positioned as an alternative to **Personal Capital, Empower, Sharesight, and Kubera** . Tracks portfolio performance, allocation, and net worth. **Best for**: investment and net worth tracking; pairs with Actual or Firefly III for budgeting.

- **[Stoic Budget](https://github.com/stoic-budget/stoic-budget)**  
  Self-hosted budgeting from **bank statements without bank login**—supports **120+ banks** via PDF, CSV, XLSX, OFX, QIF, MT940, CAMT.053, or photo OCR . **Key features**: review queue (only confirmed rows count), rules-based categorization **without external AI**, budgets, goals, net worth across accounts/investments/metals/crypto, workspaces with roles, 2FA, encrypted scheduled backups . Positioned as a **YNAB and Monarch alternative** with no proprietary SaaS lock-in. **Best for**: users wanting statement-based budgeting with no bank login and full data ownership.

- **[Open Net Worth](https://pypi.org/project/open-net-worth/)**  
  Self-hosted **multi-currency ledger, budgets, and investments** with an **AI agent (Lucius)** that can read and change the books through guarded write tools . Positioned as an alternative to **Monarch, YNAB, Actual Budget, Firefly III, and Ghostfolio**—combining budgeting with holdings, loans, and property in one book . **Agent permissions**: every tool carries a permission level (`always_allow`, `needs_approval`, `blocked`) enforced at dispatch . **AGPL-3.0**. **Best for**: users wanting a unified ledger with an AI agent that can act on their finances under configurable approval rules.

- **[money](https://github.com/thedavidweng/money)**  
  Local-first, self-hostable **personal finance backend for AI agents and power users** . Pulls data from Plaid, Bridge, or CSV into an **encrypted SQLite database**; exposes **stable CLI + JSON contracts** for agents, scripts, and cron jobs . **No embedded AI, no telemetry, no required server**—your agent owns the reasoning . **BYOK providers**—bring your own Plaid/Bridge credentials . **Best for**: developers wanting a programmable finance backend their AI agents can query without a full web app.

- **[fin (getfin)](https://pypi.org/project/getfin/)**  
  Local-first personal finance with **SimpleFIN or CSV import**, subscription detection (150+ known services), duplicate/unusual charge alerts, and spending breakdowns . **SQLite on your machine**, credentials in OS keyring, **Age-encrypted backups**, no cloud sync or telemetry . **Best for**: users wanting a lightweight CLI/web dashboard with automatic subscription detection and SimpleFIN sync (~$1.50/month).

- **[Gilt](https://pypi.org/project/gilt-cli/)**  
  Local-only, privacy-first **command-line tool** for normalizing bank CSV exports across multiple accounts . **No network I/O, no cloud services**; deterministic output; dry-run by default . Links inter-account transfers automatically. **Best for**: users comfortable with CLI who want to normalize and reconcile bank CSVs without a GUI.

### Additional Strong Open-Source Options

- **ezBookkeeping** — Lightweight self-hosted bookkeeping with **AI receipt scanning**, two-level accounts, multi-currency, and broad data import from GnuCash and Firefly III (6,262 stars, MIT) .
- **Sure.am** — All-in-one personal finance platform (AGPL-3.0, 19,475 stars, growing quickly) .
- **YAFFA** — Free self-hosted personal finance app for long-term planning with double-entry system, multi-currency, rule engine, and REST API (MIT, 114 stars) .
- **Money Manager Ex** — Popular Android personal finance app; sync via your own cloud .
- **My Expenses** — Rich-functionality open-source Android personal finance manager .
- **Oinkoin** — Easy and secure Android money manager .

### Credit-Scoring Open-Source Libraries (Not Consumer Apps)

- **CreditSetu** — General-purpose, explainable **credit intelligence engine** for thin-file and alternative-data lending (MIT). Scores customers on behavioral transaction data—including those with **no bureau score**—using Intent, Capacity, and Guardrail engines with SHAP-backed explanations and adverse action reason codes . **This is a lending library, not a consumer credit monitoring app**—it helps lenders score borrowers, not consumers monitor their scores.
- **OpenCredit** — End-to-end explainable credit scoring ML project with SHAP, LightGBM, Docker deployment, and a Hugging Face demo . **Lending-side scoring, not consumer monitoring**.
- **NEXUS** — Open-weight AI financial identity and trust network for students/freelancers/gig workers lacking traditional credit history; generates a transparent 4-pillar Financial Trust Score with consent-based revocable sharing . **Early-stage hackathon project, not production consumer app**.

**Frameworks for building custom systems**: For **envelope budgeting with bank sync**, **Actual Budget** is the primary open-source choice—MIT-licensed, active, and explicitly built as a YNAB alternative . For **double-entry accounting with budgets**, **Firefly III** provides the ledger foundation . For **wealth and investment tracking**, **Ghostfolio** covers stocks, ETFs, and crypto . For **statement-based budgeting without bank logins**, **Stoic Budget** handles 120+ banks with a review queue . For **AI-agent-accessible finance data**, **money** provides encrypted SQLite with stable JSON contracts . For **subscription detection and SimpleFIN sync**, **fin** offers a lightweight local-first dashboard . **No open-source project provides consumer credit score monitoring**—that requires regulated bureau access. CreditSetu, OpenCredit, and NEXUS are **lending-side or alternative scoring tools**, not consumer credit monitoring apps .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Credit monitoring has no open-source equivalent**: Consumer credit scores come from Experian, Equifax, and TransUnion—regulated bureaus that require contractual access. **CreditSetu**, **OpenCredit**, and **NEXUS** are **lending-side scoring tools** or **alternative trust scores**, not consumer credit monitoring apps . If you need FICO/VantageScore monitoring, commercial platforms (Credit Karma, Experian, Credit Sesame) are the only options.
- **Budgeting vs. wealth tracking vs. credit monitoring are distinct jobs**: Actual, Firefly III, and Stoic Budget track **spending and budgets**. Ghostfolio tracks **investments and net worth** . None monitor **credit bureau data**. Choose based on the job that matters most.
- **Self-hosting requires operational ownership**: Server management, backups, security patching, and database maintenance are your responsibility. Actual requires a sync server for multi-device access . Firefly III needs a web server and database. Stoic Budget runs via Docker Compose .
- **AI agents in finance require governance**: Open Net Worth enforces **permission levels** on every agent tool (`always_allow`, `needs_approval`, `blocked`) . **money** has no embedded AI—your agent owns the reasoning . Evaluate agent write access against your risk tolerance before enabling autonomous changes.
- **Licensing varies**: Actual is MIT ; Firefly III and Ghostfolio are AGPL-3.0 ; Stoic Budget and Open Net Worth are AGPL-3.0 ; CreditSetu is MIT . AGPL may have implications for hosted service distribution.

---

**Made for personal finance enthusiasts, self-hosters, and developers evaluating budgeting and wealth tracking infrastructure.**  
Let's be honest about the gap between commercial credit monitoring and open-source finance tools.
