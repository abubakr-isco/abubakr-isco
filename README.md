## Abubakr Bahronov

Full-stack engineer. I build backend-heavy web systems on **Python / Django / PostgreSQL** with **React + TypeScript** frontends: internal CRMs, REST APIs and automation for small businesses.

I care about boring, reliable software: explicit data models, tested business rules, and code the next developer can read.

[Resume](https://my-resume-fyhl.onrender.com) · [Telegram](https://t.me/isco_lancaster) · [Email](mailto:abubakrbahronov@gmail.com)

---

### Selected work

**[AI Trading Agent](https://github.com/abubakr-isco/aiagent)** · Django REST · React · TypeScript · PostgreSQL<br>
Trading agent for MetaTrader 5 with a dashboard. Multi-timeframe analysis → rule-based strategy → AI veto → deterministic risk manager → execution with fill verification.
- Single-runner process guarded by a PostgreSQL advisory lock
- Pluggable MT5 gateway: `mock`, native, or remote HTTP bridge to a Windows host
- Live trading is off by default and needs several explicit steps to enable; 150 automated tests

**[SDS UZ: website, CRM & Telegram bot](https://github.com/abubakr-isco/SDS)** · React · TypeScript · Tailwind · aiogram · SQLAlchemy · Docker · [sdsuz-inc.com](https://sdsuz-inc.com)<br>
Digital stack for a US trucking & freight company.
- Marketing site: the React homepage is prerendered at build time so its content is in the HTML for crawlers
- Customer Telegram bot: a 10-step freight quote wizard, request status lookup and an admin flow; async SQLAlchemy 2 + Alembic migrations, tested with pytest
- Internal CRM for the team

**Azim Travel CRM** · Django · PostgreSQL · JavaScript<br>
Internal CRM for a travel agency: bookings, transport schedules, drivers, settlements and customers, with Excel data import to migrate existing records.

**Smaller things:** [DRF filtering & pagination](https://github.com/abubakr-isco/DRF) · [To-Do REST API](https://github.com/abubakr-isco/todo-api-homework-45) · [JWT auth with token refresh](https://github.com/abubakr-isco/JWT) · [Telegram bot](https://github.com/abubakr-isco/tg-bot)

---

### Stack

| | |
|---|---|
| **Backend** | Python, Django, Django REST Framework, FastAPI, aiogram, SQLAlchemy, Alembic, PostgreSQL |
| **Frontend** | TypeScript, React, React Native, Vite, Tailwind CSS |
| **Infra & tools** | Docker, Linux, Git, Render |
| **Practices** | REST API design, data modeling, testing with pytest, JWT auth |

---

### Currently

- Hardening the trading agent: real MT5 connectivity and backtesting on broker data
- Going deeper into system design, background jobs and observability

Open to full-stack or backend roles and freelance projects. The fastest way to reach me is [Telegram](https://t.me/isco_lancaster).

<br>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=abubakr-isco&theme=github_dark" width="100%" />
