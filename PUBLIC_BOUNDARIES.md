# Public Boundaries Policy

This document states clearly what this public case study **omits**, what it **shows**, and where my **freelance boundary** sits. It exists so there is no ambiguity: this repo is a sanitized illustration, not a leak of a private system.

---

## What this case study intentionally OMITS (and why)

- **Strategy / research logic** — no indicators, no rules, no decision logic. *Why:* this is the private, long-term value of KRONOS and is not for sale or display.
- **Parameters & thresholds** — no numeric settings, tuning values, or model configuration. *Why:* parameters are strategy; exposing them exposes the logic.
- **Credentials & secrets** — no API keys, tokens, passwords, SSH keys, or cookies. *Why:* secrets never belong in a repo, public or private, ever.
- **Infrastructure identifiers** — no real server names, IP addresses, hostnames, cron schedules, VPN/mesh details, or deployment topology. *Why:* these are attack surface and operational detail with no portfolio value.
- **Real logs, trades, or PnL** — no real market data, no real orders, no real profit/loss or capital figures. *Why:* it is private financial activity and irrelevant to demonstrating engineering skill.
- **The production source code** — none of the actual KRONOS codebase is here. *Why:* the point is to show *how I build*, not to publish the system.

## What this case study DOES show

- **Generalized architecture** — the *kinds* of components (scheduling, ingestion, storage, pluggable research modules, execution abstraction, logging, alerting, deployment) described abstractly.
- **Design principles** — idempotency, fail-closed behavior, paper/testnet-first defaults, observability, least privilege, boundary validation.
- **Mock artifacts** — fabricated structured log lines, a placeholder-only config template, and a generic diagram. All clearly labeled as mock and safe to read.
- **A realistic sense of engineering judgment** — how I reason about failure modes, safety, and operability.

Everything concrete in this repo is fabricated for illustration. If it looks like a real value, it is not — it is a placeholder.

---

## The freelance boundary

My paid work is **technical infrastructure only**:

- Python automation, API/webhook integrations, bug fixing & stabilization, Docker/VPS deployment, structured logging, and runbooks.

My paid work explicitly **does not** include:

- Trading signals, buy/sell recommendations, or any "what to trade" advice.
- Guaranteed-profit bots or any profit promise.
- Managing, custody of, or execution against live capital on a client's behalf.

When I build trading-adjacent infrastructure for clients (for example, a TradingView webhook → Telegram/log bridge), I build the **plumbing**: the endpoint, the notification, the logging, the deployment. The strategy and the risk are the client's own. Everything ships **paper/testnet-first**, fail-closed, and documented.

---

## In short

- KRONOS the system stays private.
- This repo shows the engineering discipline around it.
- Nothing here is real, secret, or actionable as a trading system — by design.
