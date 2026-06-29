# Drummond Customer Portal Prototype – Claude Briefing

**Purpose:** This is a condensed, accurate briefing extracted directly from the live prototype HTML (`drummond-prototype-standalone.html`). Use this + the images in this folder to build a precise, on-brand pitch deck. All text, flows, data, and UI details below are taken verbatim or directly summarized from the actual demo.

**File to reference for maximum accuracy:** `drummond-prototype-standalone.html` (single-file version the client will open).

---

## Overview & Positioning

- **Company:** Drummond – Print & Marketing Execution (mid-sized B2B)
- **Core Message:** A modern, customer-focused self-service portal **layer on top of** the existing Pace ERP system. It does not replace Pace — it gives clients real-time visibility, self-service actions, and a premium experience while Pace handles production, scheduling, and backend operations.
- **Tagline / Hero:** “Precision printing. Flawless execution.”
- **Key Differentiators highlighted in the demo:**
  - Real-time visibility synced from Pace
  - Instant proof approvals (instead of email threads)
  - AI-generated status summaries
  - Floating AI assistant (“Pace Assist”)
  - One-click payments and invoice transparency
  - “Powered by Pace” micro-copy throughout
- **Tone:** Professional, modern, trustworthy, executive-appropriate. Clean corporate aesthetic with generous whitespace.

**Design System (use consistently in deck)**
- Primary: Deep Navy `#1F3A5F`
- Accent: Teal `#0D9488`
- Typography: Inter (body) + Space Grotesk (display/headlines)
- Elements: Rounded-3xl cards, subtle shadows, status pills (yellow/amber for In Production, pink for Proofing, blue for Shipped, green for Delivered/Paid), prototype badge in amber.

---

## Demo Credentials & Customer Context

**Login (used throughout the portal):**
- Email: `demo@winshape.org`
- Password: `demo123`

**Customer in the demo:**
- Company: WinShape Foundation
- Contact: Jordan Hale, Director of Operations
- Account: C-48291 (since 2019)
- Account Manager: Alex Rivera, Senior Account Executive (arivera@drummondprint.com, (678) 555-0147)

---

## Key Screens & Exact Content

### 1. Homepage (Public / Marketing View)
- Top amber banner: “CONCEPT PROTOTYPE — Standalone single-file version for easy sharing. Not production.”
- Navigation: DRUMMOND logo (navy) + Solutions | Industries | Capabilities | prominent teal “Customer Portal” button
- Hero: Navy gradient over industrial image. Large headline: “Precision printing. Flawless execution.”
- Subheadline: “The modern B2B platform for brands that need reliable print production, marketing collateral, and promotional execution — backed by real-time visibility.”
- CTAs: White “Enter Customer Portal” + “Request a Quote”
- Stats bar: 98.7% on-time, 2.4M pieces, 47 programs, 12 days PO-to-ship
- Sections:
  - Solutions (Program Management, Production Intelligence, Self-Service Portal)
  - Capabilities (6 cards: Digital & Offset Printing, Large Format, Promotional Products, Kitting & Fulfillment, Direct Mail, Distribution & Logistics)
  - Industries served (Retail & CPG, Financial Services, Healthcare, Education & Non-Profit, Hospitality, Technology & B2B)
  - “POWERED BY PACE” section with mini portal preview card showing “3 jobs on track”, “2 proofs ready”, “$12,460” outstanding, 82% progress
  - Testimonials (3 quotes)
  - Final CTA + “Open Walkthrough Guide” button
- Footer: “Integrated with Pace™ Print Management • v24.1.4”

**Key flow from here:** Big teal “Customer Portal” button leads to login.

### 2. Portal Login
- Clean centered card with DRUMMOND logo
- Headline: “Welcome back” / “Sign in to the Drummond Customer Portal”
- Pre-filled fields: demo@winshape.org / demo123
- Button: “Sign in to Portal”
- Note: “Demo credentials pre-filled. demo@winshape.org / demo123”

After successful login → hides login, shows sub-navigation and dashboard.

### 3. Portal Dashboard (Primary View After Login)
- Header: “Good morning, Jordan” + “WinShape Foundation Portal”
- Right side: “Connected to Pace • Last sync 2 min ago” + Account C-48291
- Prominent **Pace AI Summary** card (teal robot icon):
  - Dynamically generated example: “You have 5 active orders moving through production. 2 proofs require your review. 4 are currently on track. Outstanding balance is $12,460.”
- Four KPI cards:
  - ACTIVE ORDERS (e.g. 5)
  - PENDING PROOFS (clickable, shows count + amber “ACTION NEEDED”)
  - OUTSTANDING BALANCE ($12,460) — clickable to Invoices
  - ON-TIME RATE (YTD) 97% with progress bar
- Two-column layout:
  - Recent Orders (4 rows with PO#, title, status pill, value, due date — clickable to order detail)
  - Pending Proofs mini + Quick Actions grid (Track an order, Review proofs, Pay invoices, Contact manager)
- Persistent elements: Prototype badge, “Powered by Pace” notes, floating teal Pace Assist chatbot (bottom right)

**Sub-navigation (always visible after login):** Dashboard | Orders | Proofs | Invoices | Account (teal underline on active)

### 4. Orders View
- Title: “Order Tracking”
- “Live from Pace” badge
- Smart search bar + status filter dropdown
- Table columns: PO # | Job | Status (colored pills) | Value | Due | View button
- Clicking row or View opens **Order Detail Modal**:
  - PO number + title
  - Status pill
  - Details grid (Quantity, Value, Ordered, Target In-Hand)
  - Items description
  - Full vertical production timeline from Pace (checkmarks for complete steps, clock for pending)
  - Tracking number if shipped
- Sample orders include realistic data (e.g. PO-28491 Q2 Retail Window Displays – In Production; PO-28512 Trade Show… – Proofing with proof link).

### 5. Proofs View (Star Workflow)
- Title: “Proofs awaiting your approval”
- Count header (e.g. “2 proofs need attention”)
- Grid of proof cards: thumbnail, title, order ID + version + uploaded date, “Pending your review” badge
- Clicking a card opens **Proof Viewer Modal** (large):
  - Big proof image with “PROOF — CUSTOMER REVIEW” overlay
  - Prepress notes (exact text from prototype)
  - “View related order →” link
  - Three action buttons:
    - **Approve & Release to Press** (emerald) → shows toast, removes from pending, updates state
    - **Request Changes** (amber) → opens textarea for feedback → “Submit feedback & hold job”
    - **Reject** (gray) → prompts for reason
- Below list: “RECENTLY ACTED ON” section showing previous decisions with dates and status badges
- All actions persist via localStorage (refresh the file and state remains).

### 6. Invoices View
- Title: “Invoices & Payments”
- Outstanding total displayed
- Table: Invoice ID | Related Order | Issued | Due | Amount | Status pill | Actions (View or Pay Now)
- Statuses: Due (amber), Overdue (red), Paid (green)
- Clicking View opens clean invoice preview modal with amount, line items summary, billed-to details
- “Pay Now” opens payment modal (pre-filled test card: 4242 4242 4242 4242)
- Completing payment updates table to Paid, reduces outstanding balance, and persists.

### 7. Account View
- “Account Overview”
- Company card: WinShape Foundation, since 2019, C-48291, primary contact details, billing address, payment terms
- Account Manager card: Alex Rivera photo + title + quick Email / Call buttons (trigger toasts)

---

## Core Interactive Flows (Highlight These in Deck)

1. **Login → Dashboard** (immediate value with AI summary and pending actions visible)
2. **Proof Approval** (most important demo flow):
   - Open proof → Review visual + notes → Approve (or Request Changes / Reject)
   - State updates live, proof moves out of pending list, “Recently acted on” updates
   - Affects dashboard count and can influence order status
3. **Smart Search in Orders** — type “PO-28” or “signage” or status to filter table instantly
4. **Order Detail Timeline** — click any order to see full Pace-sourced production steps
5. **Pay Now** — from invoices list or dashboard → simulated card payment → instant status change + balance update
6. **Floating Pace Assist Chatbot** — always available in portal. Sample prompts: “Where is PO-28491?”, “What do I owe?”, “Show pending proofs”. Gives contextual simulated answers based on current data.
7. **Persistence** — Approve a proof or pay an invoice, refresh the file — changes remain (uses localStorage)

**“How to use this prototype”** (from the built-in guide modal):
- Log in with demo credentials
- Explore dashboard → Proofs (approve one) → Orders (use search) → Invoices (Pay Now)
- Floating teal chat bubble = AI assistant

---

## Sample Data Highlights (use for realism)

- 6 orders with full timelines
- 2 pending proofs (PRF-410 Trade Show 10×20 Backdrop v3; PRF-407 Store Signage Refresh v2)
- 5 invoices (mix of Due, Overdue, Paid)
- Specific numbers: $12,460 outstanding, 97% on-time YTD, etc.
- All data presented as “live from Pace”

---

## Technical & Realism Notes (for deck copy)

- Fully client-side (vanilla JS). No backend.
- State (approved proofs, paid invoices, login) persists in browser localStorage.
- “Powered by Pace” messaging appears on every portal page and many cards.
- Prototype badge visible in portal header.
- Top banner on homepage clearly labels it as a concept prototype.
- All interactions are micro-interaction rich (loading states on actions, toasts, modal transitions).

---

## Suggested Pitch Deck Structure (with Image + Content Mapping)

Use the images in this folder as visual anchors. Prioritize real screenshots from the HTML for prototype screens if possible.

1. Title / Hero – 01-homepage-hero.jpg + “Precision printing. Flawless execution.”
2. The Current Challenge – 06-before-after-comparison.jpg
3. Introducing the Solution – 07-pace-integration-diagram.jpg (“Portal Layer on top of Pace”)
4. Live Experience: Dashboard & Visibility – 02-portal-dashboard.jpg
5. Proof Collaboration – 03-proofs-approval.jpg (walk through the three actions)
6. Order Tracking & Search – 04-orders-tracking.jpg
7. Invoices & Financial Control – 05-invoices-payments.jpg
8. Human Experience & Support – 08-lifestyle-approval.jpg
9. Business Impact & Why Now (use multiple prototype screenshots + AI summary highlight)
10. Next Steps / Call to Action (link to standalone.html or offer to walk through live)

---

**Usage Tip for Claude:**  
Base every headline, feature description, and flow explanation on the exact text and structure in this briefing and the uploaded HTML file. Use the provided images as visual references. Recommend replacing generated prototype screenshots with actual browser captures from `drummond-prototype-standalone.html` for the final deck.

This briefing + the 8 images + the standalone HTML = everything needed for an accurate, high-fidelity pitch deck.