# Drummond Customer Portal — Strategic Proposal & Prototype

Interactive concept prototype and strategic overview for Drummond's **Digital, Technology & AI Modernization** initiative. Demonstrates a modern customer self-service layer on top of the existing Pace ERP system.

**Prepared for Drummond team review • June 2026**

---

## Live demo (after Vercel deploy)

Once connected to Vercel, the site deploys automatically from this repository:

| Page | URL |
|------|-----|
| Homepage | `/` or `/index` |
| Strategic overview | `/proposal` |
| Customer portal | `/portal` |
| Getting started | `/START-HERE` |
| Single-file version | `/drummond-prototype-standalone` |

---

## Quick start (local)

1. Clone this repository
2. Open `index.html` in a browser, or start a local server:

```bash
python3 -m http.server 8080
# Visit http://localhost:8080
```

3. Click **Customer Portal** and log in with demo credentials below

**Note:** First load requires internet access for Tailwind CSS and Font Awesome CDN resources. After that, the browser caches them.

---

## Demo credentials

| Field | Value |
|-------|-------|
| Email | `demo@winshape.org` |
| Password | `demo123` |

---

## What this demonstrates

This prototype shows how Drummond B2B customers could experience:

- **Real-time visibility** into jobs synced from Pace
- **Instant proof collaboration** and approval workflows
- **Transparent invoicing** and simulated one-click payments
- **AI-assisted status summaries** and the Pace Assist chatbot
- A **clean, trustworthy corporate experience** matching Drummond's premium brand

All interactions are simulated client-side using `localStorage`. No backend required.

---

## Key interactive flows

1. **Homepage → Portal** — Value proposition and "Powered by Pace" messaging
2. **Login → Dashboard** — AI summary, KPIs, recent orders, pending proofs
3. **Proof approval** *(star flow)* — Approve, request changes, or reject; state persists
4. **Order tracking** — Smart search by PO, job name, or status; full production timeline
5. **Invoices & payments** — View invoices, simulate Pay Now, balance updates live
6. **Pace Assist** — Floating teal chat bubble with contextual responses

Use the **Walkthrough Guide** on the homepage for a 5–7 minute scripted tour.

---

## Repository structure

```
├── index.html                          # Public marketing homepage
├── proposal.html                       # Strategic proposal overview
├── portal.html                         # Portal login + dashboard
├── orders.html, proofs.html            # Order tracking + proof approval
├── invoices.html, account.html         # Billing + account management
├── drummond-prototype-standalone.html  # All-in-one single-file version
├── START-HERE.html                     # Friendly onboarding page
├── vercel.json                         # Vercel static deployment config
└── README.md
```

---

## Deploy to Vercel

1. Push this repo to GitHub
2. In [Vercel](https://vercel.com), import the repository
3. Framework preset: **Other** (static HTML — no build step)
4. Deploy — `index.html` serves as the homepage automatically

No environment variables or build commands required.

---

## Reset demo state

In browser dev tools console:

```js
localStorage.clear();
location.reload();
```

Or use a private/incognito window.

---

## Related proposal materials

This prototype supports the broader modernization proposal covering:

- **Customer Self-Service Portal** (this prototype)
- **Pace optimization** — job ticket simplification and workflow improvements
- **AI agents** — chatbot and voicebot for customer support
- **Website & digital marketing** — SEO, content, and lead capture improvements

See `proposal.html` for the strategic overview aligned to those documents.

---

**Built as a strategic concept prototype — June 2026**

Questions or feedback welcome. This prototype is intentionally opinionated to spark discussion about Drummond's desired future customer experience.
