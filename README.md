# <div align="center">Nappy Garde</div>

<div align="center">
<strong>Premium Baby Care Essentials</strong>
</div>

<br />

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.1-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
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
> Built using an ultra-modern stack and powered by a real-time Google Sheets backend, it combines enterprise-grade reliability with an Apple-inspired "Liquid Glass" aesthetic.

---

## 🌟 Vision

Nappy-Garde's mission is to be:

- **The Most Trusted Baby Care Platform** — Curating only the best for your child.
- **A Seamless Shopping Engine** — Zero friction from browsing to WhatsApp-integrated fulfillment.
- **A Design Masterpiece** — Leveraging "Liquid Glass" aesthetics to provide a premium, native feel.

---

## ✨ Why Nappy-Garde?

Shopping for baby essentials should be as smooth as the products themselves.  
Nappy-Garde democratizes premium retail by offering **real-time inventory sync, instant order alerts, and an uncompromising focus on UI/UX excellence**.

---

## 🎨 Apple-Inspired "Liquid Glass" Design

- **Pure CSS Minimalist Aesthetics**  
  A completely custom styling system with no bloated frameworks—just raw CSS elegance following Apple's design language.

- **Liquid Glass Effects**  
  Deep use of `backdrop-filter: blur()` and translucent overlays to create focus, depth, and a high-end feel.

- **Soft Elevation (35px+ Radius)**  
  Every card, button, and input features a standardized 35px+ border radius, creating a friendly, "bubbly" aesthetic that feels premium and safe.

- **Fluid Performance**  
  Optimized for 60fps animations and instant state transitions across all devices.

---

## 📊 Google Sheets as a Database

- **Zero-Infrastructure Backend**  
  Full CRUD operations for inventory and orders using Google Sheets as a real-time CMS. No SQL/NoSQL maintenance required.

- **Real-Time Sync**  
  Product availability, pricing, and active promotions are mirrored instantly from the cloud to the storefront.

- **Business-First Management**  
  Store owners manage products and fulfill orders directly within the familiar Google Sheets interface.

---

## 🤖 Intelligent Integrations

- **WhatsApp Alert System**  
  Integrated with CallMeBot API to send real-time order notifications (Customer details, order ID, items list) directly to the business owner's phone.

- **Secure Promotion Logic**  
  Server-side validation engine that uses fuzzy matching (Phone + Address) to prevent promo code abuse while maintaining a seamless user experience.

- **PDF Receipt Generation**  
  On-the-fly rendering of professional orders and receipts using `html2canvas` and `jsPDF`.

---

## 📁 Project Structure

```
Nappy-Garde/
├── web/                          # Next.js 16 + React 19 Application
│   ├── src/
│   │   ├── app/                  # App Router Core
│   │   │   ├── api/              # Serverless API Endpoints (GSheets, WhatsApp)
│   │   │   ├── checkout/         # Multi-step Checkout Logic
│   │   │   ├── products/         # Dynamic Catalog & Filtering
│   │   │   └── cart/             # Shopping Cart Interface
│   │   ├── lib/                  # Core Business Logic (googleSheets.ts)
│   │   ├── components/           # Liquid Glass UI Components
│   │   ├── context/              # Shopping Cart State Management
│   │   └── styles/               # Pure CSS Design System
│   └── public/                   # Static Brand Assets
└── products_import.csv           # Legacy Product Data Source
```

---

## 🚀 Quick Start (Development)

### Prerequisites

- **Node.js** (v18+)
- **Google Cloud Account** (Service Account with Sheets API v4 access)
- **CallMeBot API Key** (for WhatsApp notifications)

### 1. Clone & Install

```bash
git clone https://github.com/zakisheriff/Nappy-Garde.git
cd web
npm install
```

### 2. Environment Setup

Create `web/.env.local`:

```env
GOOGLE_SERVICE_ACCOUNT_EMAIL=your-sa@project.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n..."
GOOGLE_SHEET_ID=your-sheet-id
CALLMEBOT_PHONE=your-whatsapp-phone
CALLMEBOT_API_KEY=your-api-key
```

### 3. Launch

```bash
npm run dev
```

Visit **http://localhost:3000** 🍼

---

## 🎯 Key Features

### For Parents

✅ **Curated Catalog** — Browse premium brands like Pampers and Velona  
✅ **Smart Filtering** — Filter by category, brand, and size  
✅ **Liquid Checkout** — 30-second checkout flow with district-based shipping  
✅ **Promo Engine** — Dynamic discount codes for savvy shoppers  
✅ **Order Proofs** — Professional UI for order summaries  

### For Business Owners

✅ **Sheet-Powered CMS** — Update stock and prices in seconds from your phone  
✅ **WhatsApp Alerts** — Receive every new order as a structured WhatsApp message  
✅ **Automated Fulfillment** — Orders are logged directly into the Sheets database  

---

## 🔧 Tech Stack

### Core
- **Next.js 16** + **React 19** — Lightning-fast SSR/ISR
- **TypeScript** — Type-safe architecture
- **Pure CSS** — High-performance "Liquid Glass" design
- **Sonner** — Elegant toast notifications

### Integration
- **Google Sheets API v4** — Real-time database engine
- **Google Auth Library** — Secure JWT authentication
- **CallMeBot API** — WhatsApp notification gateway
- **jsPDF / html2canvas** — Client-side document generation

---

## 📜 Repository Status

> [!IMPORTANT]
> This repository is **Private** and contains proprietary code. This README serves as a public showcase of the platform's architectural depth and design excellence.

---

<p align="center">
Made by <strong>Zaki Sheriff</strong>
</p>

<p align="center">
<em>Because premium care starts with a premium experience.</em>
</p>
