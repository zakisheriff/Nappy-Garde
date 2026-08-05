# <div align="center">Nappy Garde</div>

<div align="center">
<strong>Premium Baby Care Essentials</strong>
</div>

<br />

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.1-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS%20Secured-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Notifications-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

<br />

<a href="https://nappygarde.lk">
<img src="https://img.shields.io/badge/View%20Live%20Store-Click%20Here-0071e3?style=for-the-badge&logo=safari&logoColor=white" height="50" />
</a>

<br />
<br />

**[Visit Live Site: https://nappygarde.lk](https://nappygarde.lk)**

</div>

<br />

> **"Premium Comfort for Your Little One, Reimagined."**
>
> Nappy-Garde is a high-end e-commerce platform specializing in premium baby care products like Pampers and Velona.  
> Built on an ultra-modern stack and powered by a **Supabase (PostgreSQL) backend** with a purpose-built admin portal, it combines enterprise-grade reliability with an Apple-inspired "Liquid Glass" aesthetic.

---

## 🌟 Vision

Nappy-Garde's mission is to be:

- **The Most Trusted Baby Care Platform** — Curating only the best for your child.
- **A Seamless Shopping Engine** — Zero friction from browsing to WhatsApp-integrated fulfillment.
- **A Design Masterpiece** — Leveraging "Liquid Glass" aesthetics to provide a premium, native feel.

---

## ✨ Why Nappy-Garde?

Shopping for baby essentials should be as smooth as the products themselves.  
Nappy-Garde democratizes premium retail by offering **transactional inventory integrity, instant order alerts, and an uncompromising focus on UI/UX excellence**.

---

## 🎨 Apple-Inspired Design

- **Pure CSS Minimalist Aesthetics**  
  A completely custom styling system with no bloated frameworks—just raw CSS elegance following Apple's design language.

- **Liquid Glass Effects**  
  Deep use of `backdrop-filter: blur()` and translucent overlays to create focus, depth, and a high-end feel.

- **Soft Elevation (35px+ Radius)**  
  Every card, button, and input features a standardized 35px+ border radius, creating a friendly, "bubbly" aesthetic that feels premium and safe.

- **Fluid Performance**  
  Optimized for 60fps animations and instant state transitions across all devices.

---

## 🗄️ Supabase & PostgreSQL Architecture

The platform runs on a fully relational **PostgreSQL** database hosted on **Supabase**, replacing an earlier spreadsheet-driven backend.

- **Atomic Checkout**  
  Orders are placed through a single PostgreSQL function that validates stock, decrements it under a `SELECT … FOR UPDATE` row lock, prices every line from the database, re-validates promotions, and writes the order — all in one transaction. Two shoppers racing for the last unit can never both succeed, and prices sent by the browser are never trusted.

- **Row Level Security, Forced**  
  RLS is enabled *and forced* on every table. The public key can read nothing beyond published catalogue content — orders, customers and staff records are unreachable with it, by policy rather than by convention.

- **Relational Integrity**  
  Products, categories, brands, customers, orders, line items, promotions and delivery rates are properly normalised with foreign keys, check constraints and indexes.

- **Supabase Storage**  
  Product imagery is uploaded through the admin portal, verified by magic bytes, re-encoded to WebP server-side, and served from a CDN-backed bucket.

---

## 🛠️ Admin Portal

A complete, role-aware management console built into the platform at `/admin`.

- **Operations Dashboard**  
  Revenue trends, order pipeline, low-stock alerts, best sellers and customer growth at a glance.

- **Full Catalogue Control**  
  Products, categories and brands with drag-free bulk actions — stock adjustments, visibility, featured and bestseller flags — plus drag-and-drop image upload.

- **Order Lifecycle**  
  An enforced status workflow (pending → confirmed → packed → shipped → delivered) with opt-in restocking on cancellations and a full status history per order.

- **Customers, Promotions & Content**  
  Customer profiles with lifetime value, database-driven promo codes with per-household limits, homepage banners, reviews, product requests and newsletter subscribers.

- **Reporting**  
  One-click CSV export for orders, products, customers and subscribers.

---

## 🔐 Security Engineering

- **Hardened Authentication**  
  Passwords hashed with bcrypt (cost 12). Sessions are httpOnly, `SameSite=Lax` and `Secure`, backed by revocable server-side records — changing a password or deactivating an account ends every session immediately.

- **Role-Based Access Control**  
  Three tiers — Owner, Admin and Staff — enforced server-side on every request, never merely hidden in the UI.

- **Brute-Force Protection**  
  Database-backed login throttling, per-email and per-IP, with progressive account lockout. Deliberately not in-memory, so it holds up across serverless instances.

- **Full Audit Trail**  
  Every administrative change is recorded with actor, before/after values and IP address, with credentials automatically redacted.

---

## 🤖 Intelligent Integrations

- **WhatsApp Alert System**  
  Integrated with CallMeBot API to send real-time order notifications (customer details, order ID, items list) directly to the business owner's phone.

- **Transactional Email Receipts**  
  Branded HTML order confirmations delivered over SMTP the moment an order is placed.

- **Secure Promotion Logic**  
  Server-side validation engine that uses fuzzy matching (Phone + Address) to prevent promo code abuse while maintaining a seamless user experience.

- **PDF Receipt Generation**  
  On-the-fly rendering of professional orders and receipts using `html2canvas` and `jsPDF`.

---

## ⚡ Performance

- **WebP Image Pipeline**  
  Every asset is served as WebP at its true display size. Static assets were reduced from 9.4 MB to 192 KB, and uploads are converted automatically on ingest.

- **Incremental Static Regeneration**  
  Product pages are pre-rendered for SEO and revalidated on a short interval, so live stock and pricing edits surface without a rebuild.

- **Edge-Guarded Routing**  
  Admin routes are gated at the edge for instant redirects, with the real authorization check always re-run server-side.

---

## 🎯 Key Features

### For Parents

✅ **Curated Catalog** — Browse premium brands like Pampers and Velona  
✅ **Smart Filtering** — Filter by category, brand, and size  
✅ **Liquid Checkout** — 30-second checkout flow with district-based shipping  
✅ **Promo Engine** — Dynamic discount codes for savvy shoppers  
✅ **Order Proofs** — Professional UI for order summaries  

### For Business Owners

✅ **Purpose-Built Admin Portal** — Manage the entire shop from any phone, tablet or laptop  
✅ **Real Inventory Control** — Transactional stock that cannot be oversold  
✅ **WhatsApp Alerts** — Receive every new order as a structured WhatsApp message  
✅ **Team Access** — Add staff with scoped permissions and a full activity log  
✅ **Business Reporting** — Revenue trends, best sellers and CSV exports  

---

## 🔧 Tech Stack

### Core
- **Next.js 16** + **React 19** — Lightning-fast SSR/ISR
- **TypeScript** — Type-safe architecture
- **Pure CSS** — High-performance "Liquid Glass" design
- **Sonner** — Elegant toast notifications

### Data & Auth
- **Supabase** — Managed PostgreSQL, storage and CDN
- **PostgreSQL** — Transactional functions, constraints and Row Level Security
- **bcrypt + JOSE** — Password hashing and signed session tokens
- **Zod** — End-to-end schema validation

### Integration
- **CallMeBot API** — WhatsApp notification gateway
- **Nodemailer** — Transactional email receipts
- **Sharp** — Server-side WebP image processing
- **jsPDF / html2canvas** — Client-side document generation

---

## 📜 Repository Status

> [!IMPORTANT]
> This repository is **Private** and contains proprietary code. This README serves as a public showcase of the platform's architectural depth and design excellence.

---

<p align="center">
Made by <strong>Zaki Sheriff</strong>
</p>
