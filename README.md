# REQUIREMENTS — Market-Ready Product Brief

**Product name:** **Tiffin** — an on-demand food ordering & delivery platform
**Goal:** Online food order and delivery app
**Tech stack (LOCKED — see `.ibo/STACK.md`):** React + Vite · Node.js + Express · JavaScript · MongoDB · Jest + Supertest
**Document owner:** Requirements Analysis Agent
**Status:** Authoritative. Every downstream agent (architecture, ui-designer, frontend, backend, test-writer, critics) builds against THIS brief. The product can only ever be as complete and ambitious as this document.

---

## 1. Vision

**Tiffin is a three-sided, real-time food-delivery marketplace** that connects hungry customers, restaurant partners, and delivery riders, governed by a platform admin. It is the "Swiggy/DoorDash in a box" — a complete, sellable product, not a single-screen demo.

A client pays ₹10–20 lakh for this because it ships the things that are genuinely hard and genuinely expected: a rich, filterable restaurant catalog with menus & modifiers; a real cart that understands per-item customization; a checkout with coupons, tips, taxes, delivery fees and multiple payment methods; an **order lifecycle that moves through real states in real time** (placed → accepted → preparing → ready → picked up → delivered); a **restaurant partner console** to manage menu, hours, and incoming orders; a **rider app flow** to accept and complete deliveries; and an **admin control tower** over the whole marketplace. It looks alive on first boot — seeded with real-feeling restaurants, dishes, photos, reviews, and in-flight orders.

The differentiator is not "yet another delivery clone." It's **trust + speed + delight**: live map-style order tracking, an AI-style "Crave" recommender, group ordering, schedule-ahead, a loyalty wallet, and transparent rider/ETA intelligence — the features that make a customer pick Tiffin over the incumbent and make a restaurant want to list on it.

---

## 2. Category & Market

**Category:** On-demand **food-delivery marketplace** (hyperlocal, multi-vendor, three-sided + admin). Sub-genre: real-time logistics commerce. This is distinct from a single-restaurant ordering site — it is a **platform** aggregating many restaurants.

**Best-in-class exemplars & what makes them lead:**
| Exemplar | What it nails (we must match or beat) |
|---|---|
| **Swiggy** | Hyperlocal discovery, lightning filters, live order tracking, "Swiggy One" membership, blazing UX on weak networks. |
| **Zomato** | Rich restaurant pages, photos & reviews, dining-out + delivery, strong brand/visual polish, ratings trust. |
| **DoorDash** | Dasher (rider) logistics engine, merchant portal depth, schedule-ahead, DashPass subscription. |
| **Uber Eats** | Real-time map tracking, ETA precision, seamless payments, group orders. |
| **Deliveroo** | Editorial curation ("Hop"), premium feel, Plus membership, tight rider dispatch. |

**Who is the BUYER:** a food-tech operator / cloud-kitchen aggregator / regional restaurant network commissioning a branded delivery platform. They buy because building this in-house is 12+ months of work; they pay a premium for a product that is *complete on all three sides* and operationally credible.

**Who are the USERS:** Customers (the demand), Restaurant Partners (the supply), Delivery Riders (the logistics), Platform Admin (the operator). See §3.

**Why a buyer chooses Tiffin & pays a premium:** it is the only option in this build that ships **all three sides + admin** working end-to-end with real-time order state, not just a customer-facing menu. Plus the §5 differentiators give it a story beyond parity.

---

## 3. Personas & Access Model

**Access model (chosen, not assumed): Multi-role, multi-tenant marketplace with JWT auth + Role-Based Access Control (RBAC).** Four first-class roles. A single account has exactly one primary role for clarity (a person could hold multiple accounts). Restaurants are tenants that own their own menu/order data; riders are independent actors assigned to orders; admin sees everything.

| Role | Persona | Goals | Can do | Cannot do |
|---|---|---|---|---|
| **Customer** | *Priya, 29, urban professional* | Find good food fast, trust the ETA, reorder favourites, pay easily | Browse/search/filter restaurants, view menus, build cart, checkout, pay, track orders live, rate & review, manage addresses/wallet/favourites, schedule orders, group order | Touch other users' data, manage menus, see admin metrics |
| **Restaurant Partner** | *Rahul, owns "Curry Leaf"* | Receive orders reliably, manage menu & availability, get paid, grow rating | Manage own restaurant profile, hours, menu items + modifiers + stock, accept/reject/advance incoming orders, view own sales analytics, respond to reviews | See other restaurants' data, manage riders, access platform-wide admin |
| **Delivery Rider** | *Imran, gig rider* | Maximise completed deliveries, clear navigation, fair assignment | Toggle online/offline, view & accept assigned/available deliveries, advance delivery states (picked-up → delivered), view earnings | Edit menus, see customer payment details, access admin |
| **Platform Admin** | *Operations lead* | Keep marketplace healthy, onboard/suspend partners, resolve disputes | Full visibility: all users, restaurants, orders, riders; approve/suspend restaurants & riders, manage coupons/categories/cuisines, view global analytics, override order state, refunds | — (full access) |

**Auth & session:** email + password registration, hashed passwords (bcrypt), JWT access tokens, role embedded in token, protected routes per role on both API and client. Guest browsing of catalog allowed; checkout requires login.

---

## 4. Complete Feature Set

Grouped **Table-stakes → Advanced → Differentiators**. Every feature has a testable statement, Given/When/Then acceptance criteria, and the screens/flows it implies. This set is intended to be COMPLETE — a paying client must not find an expected capability missing.

### 4.1 TABLE-STAKES (the product is "broken" without these)

**TS-1 — Accounts & Auth (all roles)**
Users register, log in, and stay authenticated with role-aware access.
- *Given* a new visitor, *When* they register with name/email/password/role, *Then* an account is created (password hashed) and they receive a JWT and land on their role's home.
- *Given* wrong credentials, *When* they log in, *Then* a clear inline error shows and no token is issued.
- *Given* a logged-in user, *When* they hit a route for another role, *Then* they're blocked (403 / redirect).
- Screens: Register, Login, role-aware redirect, persistent header avatar/menu, Logout.

**TS-2 — Restaurant Catalog & Discovery (customer)**
A browsable, searchable, filterable list of restaurants with rich cards.
- *Given* the home page, *When* it loads, *Then* a grid of restaurant cards shows (image, name, cuisines, rating, ETA, price-level, delivery fee, open/closed badge, promo tag).
- *Given* a search term, *When* the customer types "biryani", *Then* results filter by restaurant name, cuisine, and dish name (debounced).
- *Given* filters (cuisine, veg/non-veg/vegan, price level, rating ≥, free delivery, open-now) and sorts (relevance, rating, ETA, cost), *When* applied, *Then* the list updates and the active filters are visible & clearable.
- *Given* many restaurants, *When* the list exceeds the page size, *Then* results paginate (server-side, page+limit) with total count.
- Screens: Home/Discovery, filter bar, sort menu, search.

**TS-3 — Restaurant Detail & Menu (customer)**
Full restaurant page with categorized menu, item modifiers, photos, reviews.
- *Given* a restaurant card, *When* opened, *Then* the page shows hero, info (hours, address, rating breakdown, ETA, fees), and the menu grouped by category (Starters, Mains, Desserts, Drinks…).
- *Given* a menu item with options, *When* the customer opens it, *Then* a modal shows description, photo, price, required/optional modifier groups (e.g. size, spice level, add-ons) with min/max selection rules and price deltas.
- *Given* an out-of-stock item, *Then* it shows "Unavailable" and cannot be added.
- Screens: Restaurant detail, item-customization modal, reviews section.

**TS-4 — Cart & Modifiers (customer)**
A persistent cart that respects per-item customization and single-restaurant rule.
- *Given* an item with chosen modifiers + quantity, *When* "Add to cart", *Then* the cart line reflects base + modifier prices × qty and the cart badge/count updates.
- *Given* a cart with items from Restaurant A, *When* the customer adds an item from Restaurant B, *Then* they're warned and can replace the cart or cancel (single-restaurant cart rule).
- *Given* a cart, *When* the customer edits qty or removes a line, *Then* totals recompute live (subtotal, taxes, delivery fee, packaging fee).
- *Given* a reload, *Then* the cart persists (server + local).
- Screens: Cart drawer/page, quantity steppers, "clear cart".

**TS-5 — Checkout, Coupons, Tips & Payment (customer)**
A complete checkout with address, fees, discounts, tip, and payment method.
- *Given* a non-empty cart, *When* the customer checks out, *Then* they pick/add a delivery address, see an itemized bill (subtotal, item-level taxes, delivery fee, packaging, **coupon discount**, **tip**, grand total), choose a payment method (Card / UPI / Cash on Delivery / Wallet), and place the order.
- *Given* a coupon code, *When* applied, *Then* it validates (existence, min-order, expiry, per-user/global usage) and adjusts the total, or shows why it's invalid.
- *Given* placement, *When* successful, *Then* an order is created in `PLACED`, cart clears, and a confirmation with order ID + live-tracking link shows.
- Screens: Checkout, address selector/add, coupon field, tip selector, payment selector, confirmation.

**TS-6 — Order Lifecycle & Live Tracking (customer + restaurant + rider)**
Orders move through real states in real time across roles.
- State machine: `PLACED → ACCEPTED → PREPARING → READY_FOR_PICKUP → PICKED_UP → OUT_FOR_DELIVERY → DELIVERED`, plus `REJECTED` / `CANCELLED`.
- *Given* a placed order, *When* the restaurant accepts, *Then* the customer's tracking view advances and an ETA shows; each subsequent transition reflects within a few seconds (polling or socket) on all relevant dashboards.
- *Given* an order in `PLACED`, *When* the customer cancels before acceptance, *Then* it moves to `CANCELLED` and (if paid) a refund is recorded.
- *Given* a delivered order, *Then* the customer is prompted to rate restaurant + rider.
- Screens: Customer order-tracking (animated stepper + map-style ETA card), restaurant order queue, rider delivery card.

**TS-7 — Order History & Reorder (customer)**
- *Given* past orders, *When* the customer opens History, *Then* a paginated list shows status, items, totals, date; tapping shows full detail + invoice.
- *Given* a past order, *When* "Reorder", *Then* the same items (still available) refill the cart.

**TS-8 — Ratings & Reviews (customer + restaurant)**
- *Given* a delivered order, *When* the customer rates 1–5 + comment, *Then* the restaurant's aggregate rating recomputes and the review appears on the restaurant page.
- *Given* a review, *When* the partner responds, *Then* the response shows under it.

**TS-9 — Restaurant Partner Console (restaurant)**
Self-service control of profile, menu, hours, stock, and live orders.
- *Given* a partner, *When* they open the console, *Then* they see KPIs (today's orders, revenue, avg rating, pending actions) and an **incoming-order queue** with accept/reject + advance-state buttons.
- *Given* the menu manager, *When* the partner adds/edits/deletes a menu item (name, price, category, photo, veg flag, modifier groups, stock/availability), *Then* it reflects on the customer menu immediately.
- *Given* business hours / "pause orders" toggle, *When* set, *Then* the restaurant shows open/closed accordingly and rejects orders while paused.
- Screens: Partner dashboard, order queue, menu manager (+ item editor), hours/availability, reviews, sales analytics.

**TS-10 — Rider Delivery Flow (rider)**
- *Given* an online rider, *When* an order is `READY_FOR_PICKUP` and assigned/available, *Then* it appears in their queue with pickup + drop addresses, item count, and payout.
- *Given* an accepted delivery, *When* the rider advances states (`PICKED_UP → OUT_FOR_DELIVERY → DELIVERED`), *Then* the customer & restaurant views update and the rider's earnings increment on delivery.
- *Given* offline toggle, *Then* no new deliveries are offered.
- Screens: Rider dashboard, online/offline toggle, active-delivery card, earnings.

**TS-11 — Admin Control Tower (admin)**
- *Given* admin, *When* they open the console, *Then* global KPIs (GMV, orders today, active restaurants/riders, new signups) and trend charts show.
- *Given* the restaurants list, *When* admin approves/suspends a partner, *Then* the partner's visibility/ability changes accordingly.
- *Given* management areas, *Then* admin can manage users, riders, **coupons** (CRUD with constraints), **cuisines/categories**, and view/override any order (incl. refunds & forced cancellation).
- Screens: Admin dashboard, restaurants, users, riders, orders, coupons, cuisines.

**TS-12 — Addresses & Profile (customer)**
- Manage multiple saved addresses (label, line, geo-ish lat/lng, default); edit profile (name, phone, avatar); change password.

**TS-13 — Notifications & Toasts (all)**
- In-app notification center + transient toasts for key events (order accepted, out for delivery, coupon applied, errors). Unread badge.

**TS-14 — Cross-cutting platform qualities (all)**
Search, filtering, sorting, **server-side pagination**, input validation (client + server), consistent API envelope (`success`, `data`, `error`, pagination meta), audit timestamps, and seedable demo data. These are acceptance-tested, not optional.

### 4.2 ADVANCED (lifts it above a toy — incumbents have these)

**ADV-1 — Schedule-Ahead Orders (customer):** choose a future delivery slot at checkout; order is held and released to the restaurant near the slot. *Given* a scheduled order, *Then* it shows "Scheduled for 7:30 PM" and only enters the restaurant queue at the right time.

**ADV-2 — Loyalty Wallet & Tiffin Points (customer):** every completed order earns points; wallet balance is usable as a payment method; balance & ledger visible. *Given* a delivered order of ₹X, *Then* points accrue per the rule and show in the wallet ledger.

**ADV-3 — Favourites & Personalized Home (customer):** favourite restaurants/dishes; a "Reorder your usual" and "Because you liked…" row on home seeded from history.

**ADV-4 — Partner Sales Analytics (restaurant):** revenue over time, top items, peak hours, rating trend, accept/reject rate — charted.

**ADV-5 — Admin Global Analytics (admin):** GMV trend, orders by status, cuisine mix, rider utilisation, top restaurants — charted.

**ADV-6 — Coupon & Promo Engine (admin + customer):** percentage/flat coupons, min-order, expiry, usage caps, first-order-only, restaurant-scoped or global; surfaced as promo tags on cards.

**ADV-7 — Real-time order updates:** push state changes to relevant clients via WebSocket (Socket.IO) with graceful polling fallback, so dashboards feel live.

**ADV-8 — ETA & Delivery-fee intelligence:** ETA computed from prep-time + distance; delivery fee from distance/order-value; both shown pre-checkout.

### 4.3 DIFFERENTIATORS / UNIQUE — see §5 for the headline set

(Listed fully in §5 so downstream agents prioritise them.)

---

## 5. Unique / Standout Features (the reason to choose Tiffin)

These 5 are first-class scope, not nice-to-haves. They are what make Tiffin beat the incumbents.

**U-1 — "Crave" Smart Recommender.**
A taste-aware discovery engine: from the customer's order history, favourites, time-of-day, and current filters, Tiffin surfaces a personalised "Crave picks" rail and a one-tap "Surprise me" that builds a suggested cart. *Why it wins:* turns a blank-page "what do I eat?" into instant delight — the single biggest friction in food apps. *Acceptance:* given history, the rail shows relevant restaurants/dishes ranked by an explainable score (cuisine affinity + rating + recency + time-of-day), with a visible "why this" reason chip.

**U-2 — Group Order ("Feast Mode").**
A host opens a shared cart with a join link; friends add their own items into one consolidated order with a single checkout and per-person itemisation. *Why it wins:* office/family ordering is a huge real use-case the basic clones skip. *Acceptance:* given a group cart, multiple participants' items merge, the host sees per-person breakdown, and one payment places the combined order.

**U-3 — Live "Kitchen-to-Door" Tracker with honest ETA.**
A premium, animated tracking experience: a map-style route card, an animated state stepper, the assigned rider's name/rating/vehicle, and a **continuously updated ETA** that visibly recalculates as states advance — plus an editorial "your food is being plated" microcopy layer. *Why it wins:* trust & transparency are the emotional core of delivery; this is the screen people stare at. *Acceptance:* the tracker reflects every state transition within seconds and shows a recomputed ETA and rider identity once assigned.

**U-4 — Tiffin One Membership.**
An optional subscription that grants free delivery over a threshold, bonus loyalty points, and exclusive coupons; clearly shows savings-to-date. *Why it wins:* proven retention/monetisation lever (Swiggy One/DashPass) most clones never build. *Acceptance:* a member checking out over the threshold sees ₹0 delivery fee and accrues bonus points; non-members see the upsell with computed potential savings.

**U-5 — Transparent Rider Dispatch & Fair-Queue.**
Riders see a fair, transparent queue (distance, payout, est. time) rather than a black box, and customers see a real assigned rider. Admin sees rider utilisation. *Why it wins:* rider fairness + customer transparency is a differentiated, ethical stance the market increasingly rewards. *Acceptance:* a `READY_FOR_PICKUP` order surfaces to eligible online riders with payout/distance; on accept it's exclusively theirs and the customer sees the rider.

---

## 6. UX & Visual Standards

**Distinctive art direction (NOT the generic white-card / indigo SaaS template):**
- **Mood:** warm, appetising, "fresh-market" energy — food is emotional, the UI should make you hungry.
- **Palette:** deep charcoal/ink base (`#1A1A1F`) with a **warm saffron-to-chilli gradient accent** (`#FF7A18 → #FF3D54`), fresh-basil green for success/veg (`#2EBD6B`), cream/paper surfaces (`#FFF8F0`) for content cards. Veg/non-veg indicator dots per Indian convention (green square / maroon triangle).
- **Typography:** an expressive display face for headings (e.g. "Clash Display"/"Sora") paired with a highly legible sans (Inter) for body; large, confident food titles.
- **Imagery:** generous food photography, rounded 16–20px cards with soft shadows, subtle grain/texture, gradient promo ribbons.
- **Motion:** spring-physics add-to-cart fly animation, animated order stepper, skeleton shimmer on load, micro-interactions on like/favourite, smooth page transitions. Tasteful, never janky.
- **Layout shell:** sticky top bar with location + search + cart; role-aware side/nav for partner/rider/admin consoles; content max-width with comfortable spacing.

**Non-negotiable quality bar (every screen):**
- Loading **skeletons** (never raw spinners on full pages), meaningful **empty states** (illustration + CTA, e.g. "No orders yet — discover restaurants"), **error states** with retry, **inline validation** with helpful messages, **toasts** for actions, optimistic UI where safe.
- **Responsive** mobile-first (the real usage is phones) → tablet → desktop. Touch-friendly targets.
- **Accessible:** semantic HTML, labelled controls, keyboard navigable, sufficient contrast, focus states, `aria` on interactive widgets, alt text on food images.
- **Pagination/infinite-scroll** on every long list; debounced search; persistent filter state in URL.

---

## 7. Data Realism (seed so it looks ALIVE on first boot)

The app must never boot empty. Seed script populates MongoDB with realistic, photo-rich data.

**Seed users / roles (passwords for demo; documented in README):**
| Role | Email | Password | Notes |
|---|---|---|---|
| Admin | `admin@tiffin.app` | `Admin@123` | Full control tower |
| Restaurant Partner | `rahul@curryleaf.app` | `Partner@123` | Owns "Curry Leaf" |
| Restaurant Partner | `mei@wokstar.app` | `Partner@123` | Owns "Wok Star" |
| Rider | `imran@tiffin.app` | `Rider@123` | Online, has active delivery |
| Customer | `priya@tiffin.app` | `Customer@123` | Has order history + favourites + wallet points |

**Seed content (representative volumes):**
- **12–15 restaurants** across cuisines (North Indian, South Indian, Chinese, Italian/Pizza, Biryani, Burgers, Healthy/Salads, Desserts, Café, Street Food), each with hero image, rating (3.8–4.8), ETA, price level, open/closed, ≥1 promo tag on some.
- **Per restaurant: 12–25 menu items** across 3–5 categories, with descriptions, prices, photos, veg flags, and **modifier groups** (size, spice level, add-ons, crust, etc.); some items out-of-stock.
- **8–10 cuisines/categories**, **5–6 coupons** (e.g. `WELCOME50` 50% up to ₹100 first-order; `FREESHIP` free delivery; `TIFFIN20` flat ₹20).
- **40–60 reviews** spread across restaurants with realistic comments + a few partner responses.
- **Orders in varied live states** for the seed customer (1 `OUT_FOR_DELIVERY`, 1 `PREPARING`, several `DELIVERED`), so tracking, history, analytics, and the rider/partner queues all show real data immediately.
- **Wallet ledger + loyalty points** for the seed customer; **Tiffin One** active for one customer to demo membership.
- **Addresses** (Home/Work) for the seed customer with lat/lng.

---

## 8. Acceptance Criteria — Gherkin (per role)

```gherkin
Feature: Customer ordering (happy path)
  Background:
    Given the database is seeded and I am logged in as customer "priya@tiffin.app"

  Scenario: Discover, customize, and order
    Given I am on the Discovery page
    When I filter by cuisine "Biryani" and sort by "Rating"
    Then I see only matching open restaurants ranked by rating with pagination
    When I open "Curry Leaf" and add "Chicken Biryani" with spice "Hot" and an add-on
    Then the cart total reflects the base price plus the add-on times quantity
    When I checkout, select my "Home" address, apply coupon "TIFFIN20", add a 10% tip, and pay by "UPI"
    Then an order is created in state PLACED with an itemized bill and the cart clears
    And I am taken to the live tracker showing an ETA

  Scenario: Live tracking advances in real time
    Given I have an order in state PLACED
    When the restaurant accepts and advances it to PREPARING
    Then my tracker updates to "Preparing" within a few seconds and shows a recomputed ETA
    When a rider picks it up and marks OUT_FOR_DELIVERY
    Then my tracker shows the assigned rider's name and rating

  Scenario: Reorder and review
    Given I have a DELIVERED order in my history
    When I tap "Reorder"
    Then the still-available items refill my cart
    When I rate the restaurant 5 stars with a comment
    Then the restaurant's aggregate rating updates and my review appears
```

```gherkin
Feature: Restaurant partner operations
  Background:
    Given I am logged in as partner "rahul@curryleaf.app"

  Scenario: Manage incoming orders
    Given a new order arrives in my queue in state PLACED
    When I accept it and advance it through PREPARING and READY_FOR_PICKUP
    Then the customer's tracker and the rider queue reflect each transition

  Scenario: Manage menu and availability
    When I add a menu item "Paneer Tikka" priced 240 with a spice modifier group
    Then it appears on my public menu immediately
    When I mark "Chicken Biryani" out of stock
    Then customers see it as Unavailable and cannot add it
    When I toggle "Pause orders"
    Then my restaurant shows as closed and new orders are blocked

  Scenario: See my analytics
    When I open the analytics tab
    Then I see today's revenue, order count, top items, and rating trend charts
```

```gherkin
Feature: Rider delivery flow
  Background:
    Given I am logged in as rider "imran@tiffin.app" and I am Online

  Scenario: Accept and complete a delivery
    Given an order is READY_FOR_PICKUP near me
    Then it appears in my available queue with pickup, drop, item count, and payout
    When I accept it
    Then it becomes exclusively mine and disappears from other riders' queues
    When I advance it to PICKED_UP, OUT_FOR_DELIVERY, then DELIVERED
    Then the customer and restaurant views update and my earnings increment on delivery

  Scenario: Go offline
    When I toggle Offline
    Then no new deliveries are offered to me
```

```gherkin
Feature: Platform admin control tower
  Background:
    Given I am logged in as "admin@tiffin.app"

  Scenario: Marketplace oversight
    When I open the admin dashboard
    Then I see global KPIs (GMV, orders today, active restaurants/riders, signups) and trend charts
    When I suspend a restaurant
    Then it stops appearing in customer discovery and cannot accept orders

  Scenario: Coupon management
    When I create a coupon "FEAST15" for 15% off, min order 300, expiring next month, usage cap 100
    Then customers can apply it within its constraints and it is rejected outside them

  Scenario: Order override and refund
    Given a customer order is stuck
    When I force-cancel it and issue a refund
    Then the order shows CANCELLED with a recorded refund and the customer is notified
```

```gherkin
Feature: Access control (all roles)
  Scenario Outline: Role boundaries enforced
    Given I am logged in as "<role>"
    When I request a "<other-role>" only endpoint
    Then I receive a 403 and am redirected to my own area
    Examples:
      | role     | other-role |
      | customer | admin      |
      | rider    | restaurant |
      | restaurant | admin     |
```

---

## 9. Risks & Assumptions

| # | Risk / Ambiguity | Interpretation / Mitigation (chosen — not blocking) |
|---|---|---|
| R-1 | Real payment gateway & money movement | **Simulated payment** layer (Card/UPI/COD/Wallet) with realistic statuses; architected so a real gateway (Razorpay/Stripe) can drop in. No real charges. |
| R-2 | Real-time maps / GPS | **Map-style** tracking using stored lat/lng + computed ETA (no paid maps API required); UI conveys live movement via state + ETA recalculation. Socket.IO for push, polling fallback. |
| R-3 | True geo dispatch by GPS proximity | Distance approximated from stored coordinates; rider availability modeled. Good enough to demonstrate fair-queue dispatch (U-5). |
| R-4 | SMS/email notifications | **In-app** notifications + toasts as the canonical channel; email/SMS left as a pluggable interface. |
| R-5 | Scope breadth across 4 roles | Mitigated by shared API envelope, RBAC middleware, and seed data so every role's screens are demonstrable from first boot. |
| R-6 | "Single-restaurant cart" vs multi-restaurant | Chosen **single-restaurant cart** (industry standard for delivery logistics) with explicit replace-cart prompt. |
| A-1 | Currency | **INR (₹)** throughout (Indian market framing). |
| A-2 | Membership monetisation | **Tiffin One** is in-scope as a demonstrable feature (status flag + benefits applied at checkout), not a real recurring-billing system. |

---

## 10. Traceability summary (for downstream agents)

- **Roles:** Customer, Restaurant Partner, Rider, Admin (RBAC, JWT).
- **Core entities implied:** User, Restaurant, MenuItem (+ModifierGroups), Cart, Order (+OrderItems, status history), Review, Coupon, Address, Cuisine/Category, WalletLedger, Notification, RiderProfile/Delivery, Membership.
- **Must-build flows:** auth+RBAC · discovery/search/filter/paginate · restaurant+menu+modifiers · cart (single-restaurant) · checkout (coupons/tip/tax/fee/payment) · order lifecycle state machine + live tracking · order history/reorder · reviews · partner console (orders+menu+hours+analytics) · rider flow · admin control tower (restaurants/users/riders/orders/coupons/cuisines/analytics).
- **Must-build differentiators:** Crave recommender · Group order (Feast Mode) · Kitchen-to-Door live tracker · Tiffin One membership · Transparent rider fair-queue.
- **Must-pass quality bar:** skeletons, empty/error states, inline validation, toasts, responsive, accessible, paginated, seeded-rich.

*This brief is COMPLETE and intentionally ambitious. Downstream agents: do not ship a thin subset. Every Table-stakes feature is mandatory; the five Differentiators are what makes this product sellable.*
