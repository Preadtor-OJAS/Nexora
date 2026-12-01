# Nexora — Multi-Vendor E-Commerce Platform

A full-stack, real-time **multi-vendor e-commerce marketplace** built with **Next.js 16 (App Router)**, **React 19**, **Convex**, **Clerk**, and **Tailwind CSS v4**. Nexora delivers a modern glassmorphic storefront alongside dedicated **Customer**, **Seller**, and **Admin** portals with live order tracking, automatic multi-vendor order splitting, real-time messaging, notifications, and interactive analytics.

---

## ✨ Key Features

### 🛍️ Customer Storefront
- **Interactive Landing Experience**: Animated hero section, featured products showcase, platform benefits, live analytics preview, customer testimonials, and FAQ.
- **Product Discovery (`/shop`, `/products/[id]`)**: Full-text Convex search, category filtering (Electronics, Fashion, Home & Living, Beauty, Sports, Books, Gaming, Food & Grocery), sorting (Newest, Price Low–High / High–Low, Highest Rated), Grid/List view toggle, variant selection (colors & sizes), stock indicators, and verified product reviews.
- **Persistent Cart, Wishlist & Address Book (`/cart`, `/wishlist`, `/addresses`)**: Real-time database-synced cart and wishlist, plus multi-address management with default shipping selection.
- **3-Step Multi-Vendor Checkout (`/checkout`)**: Step-by-step `Address → Payment → Review` flow that automatically splits multi-vendor carts into separate per-seller orders, deducts product stock atomically, and updates customer spend/order metrics.
- **Live Order Tracking & Order Chat (`/orders`, `/orders/[id]`)**: Real-time order status lifecycle (`pending` → `confirmed` → `processing` → `shipped` → `delivered` / `cancelled` / `rejected`), shipment tracking links, order cancellation with automatic stock restoration, and built-in **Customer ↔ Seller** order messaging.

### 🏪 Seller Portal (`/become-seller`, `/seller-dashboard`)
- **Seller Onboarding & Approval**: Store application workflow (`pending` → `approved` / `suspended` / `rejected`) with re-application support.
- **Product Management (`/seller-dashboard/products`)**: Create, edit, and manage seller-scoped product listings, pricing, variants, and inventory.
- **Order Fulfillment (`/seller-dashboard/orders`)**: View and update order statuses, attach tracking IDs/URLs, and reply directly to customers in order threads.
- **Seller Analytics (`/seller-dashboard/analytics`)**: Interactive Recharts revenue, order, and performance visualizations.
- **Seller Support Chat (`/seller-dashboard/support`)**: Direct real-time messaging channel between sellers/applicants and platform admins.

### 🛡️ Admin Panel (`/admin`)
- **Platform Overview & Analytics (`/admin`, `/admin/analytics`)**: Storewide KPIs, 30-day revenue trends, order breakdowns, and customer insights powered by Recharts.
- **Catalog & Inventory Control (`/admin/products`, `/admin/inventory`)**: Manage all marketplace products, featured flags, active states, and low-stock monitoring.
- **Order & Customer Management (`/admin/orders`, `/admin/customers`)**: Oversee all orders across vendors and manage customer accounts/blocking.
- **Vendor Governance (`/admin/sellers`)**: Review seller applications, approve/suspend/reject stores, and communicate via real-time admin-seller chat.
- **Real-Time Notifications & Security Audit Logs**: Instant bell notifications (`notifications` table) for messages and updates, plus `audit_logs` tracking administrative and security events.

---

## ⚙️ How It Works (Architecture & Data Flow)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         Next.js 16 App Router                           │
│   Storefront (/shop, /cart, /checkout, /orders)                         │
│   Seller Portal (/seller-dashboard/*)   │   Admin Panel (/admin/*)      │
└───────────────────┬─────────────────────┴───────────────┬───────────────┘
                    │                                     │
         Clerk Auth & Edge Middleware           ConvexProviderWithClerk
       (Route Protection + IP Rate Limit)       (Real-Time Reactive Hooks)
                    │                                     │
                    ▼                                     ▼
┌───────────────────────────────┐         ┌───────────────────────────────┐
│             Clerk             │◄───────►│        Convex Backend         │
│  JWT Identity & User Session  │         │  Queries / Mutations / Indexes │
└───────────────────────────────┘         │  13-Table Reactive Database    │
                                          └───────────────────────────────┘
```

1. **Authentication & User Sync**:
   - **Clerk** handles sign-up/sign-in (`/sign-in`, `/sign-up`) and protects sensitive routes (`/admin`, `/checkout`, `/orders`, `/wishlist`) via Next.js `middleware.js`.
   - `middleware.js` also enforces a lightweight per-IP edge rate limit (`100 requests / 60s`).
   - On sign-in, `<SyncUser />` automatically syncs the authenticated Clerk user into the Convex `customers` table (`role: 'customer'`).
   - When an admin approves a seller application, the user's role is elevated to `'seller'` and `/seller-dashboard` unlocks. Admin access is gated by `NEXT_PUBLIC_ADMIN_EMAILS`.

2. **Real-Time Reactive Data (Convex)**:
   - All UI state backed by the database (cart counts, unread notifications, order statuses, live chat messages, inventory stock) updates instantaneously across clients via Convex's reactive `useQuery` subscriptions—no manual polling required.

3. **Multi-Vendor Order Splitting at Checkout**:
   - During checkout, cart items are grouped by `sellerId`.
   - If a customer buys from multiple vendors in one checkout, Nexora generates independent sub-orders per vendor with distinct order numbers (`NXR-...`), computes per-vendor shipping/tax, decrements stock for each purchased item, and clears the cart.

4. **Built-In Messaging & Notification Loop**:
   - Sending a message in `order_messages` (Customer ↔ Seller) or `seller_messages` (Applicant/Seller ↔ Admin) automatically inserts a targeted record into `notifications`, updating the recipient's `NotificationBell` unread badge in real time.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Runtime** | [Next.js 16](https://nextjs.org/) (App Router), [React 19](https://react.dev/), React Compiler (`babel-plugin-react-compiler`) |
| **Backend & Database** | [Convex](https://www.convex.dev/) (Real-time reactive queries/mutations, search indexes, relational document schema) |
| **Authentication** | [Clerk](https://clerk.com/) (`@clerk/nextjs`, `ConvexProviderWithClerk`, JWT auth) |
| **Styling & UI Primitives** | [Tailwind CSS v4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/) (Dialog, Tabs, Select, Dropdown, Accordion, Tooltip, etc.), `clsx`, `tailwind-merge`, `class-variance-authority` |
| **Animations & Visuals** | [Motion](https://motion.dev/), [Lottie](https://lottiefiles.com/) (`lottie-react`, `@lottiefiles/dotlottie-react`), Lordicon, custom Canvas Particle & Cursor Glow effects |
| **Charts & Data Formatting** | [Recharts](https://recharts.org/), `date-fns`, `numeral` |
| **Icons & Feedback** | [Lucide React](https://lucide.dev/), [Iconsax React](https://iconsax-react.pages.dev/), [Sonner](https://sonner.emilkowal.ski/), [next-themes](https://github.com/pacocoursey/next-themes) |

---

## 🗄️ Database Schema (`convex/schema.js`)

Nexora uses **13 indexed Convex tables**:

- **Catalog & Reviews**: `products` (with full-text `search_products` index), `categories`, `reviews`
- **Shopping & Fulfillment**: `cart`, `wishlist`, `orders` (indexed by user, status, order number, seller, created time)
- **Users & Multi-Vendor**: `customers`, `sellers`, `seller_messages`
- **Engagement & Security**: `order_messages`, `notifications` (indexed by unread state), `analytics`, `audit_logs`

---

## 📁 Project Structure

```text
nexora/
├── app/
│   ├── page.jsx                  # Landing page
│   ├── shop/                     # Product catalog with search, filters & sorting
│   ├── products/[id]/            # Product detail, variants & reviews
│   ├── cart/ & wishlist/         # Persistent cart & wishlist pages
│   ├── checkout/                 # 3-step multi-vendor split checkout
│   ├── addresses/                # Saved shipping addresses
│   ├── orders/ & orders/[id]/    # Order history, tracking & customer-seller chat
│   ├── become-seller/            # Seller onboarding application
│   ├── seller-dashboard/         # Seller portal (overview, products, orders, analytics, support)
│   ├── admin/                    # Admin portal (products, orders, sellers, customers, inventory, analytics)
│   └── sign-in/ & sign-up/       # Clerk authentication routes
├── components/
│   ├── animations/               # MagneticButton, MouseGlow, ParticleBackground, ScrollReveal, TiltCard
│   ├── landing/                  # HeroSection, FeaturedProducts, BenefitsSection, AnalyticsPreview, Testimonials, FAQ
│   ├── layout/                   # Navbar, Footer, NotificationBell, ProfileDropdown
│   ├── providers/                # ConvexClientProvider, SyncUser
│   └── SafeImage.jsx             # Safe Next.js image wrapper
├── convex/
│   ├── schema.js                 # 13-table Convex schema & indexes
│   ├── auth.config.js            # Clerk JWT provider config for Convex
│   ├── products.js               # Product queries, mutations & search
│   ├── orders.js                 # Order creation, stock updates, cancellation & analytics
│   ├── wishlistAndCart.js        # Cart & wishlist persistence
│   ├── customers.js              # Customer sync, addresses & analytics
│   ├── sellers.js                # Seller onboarding, status management & support chat
│   ├── order_messages.js         # Order chat & auto-notifications
│   ├── notifications.js          # Real-time user notification feed
│   └── audit.js                  # Security & admin audit logging
├── lib/
│   ├── convex-hooks.js           # Re-exported Convex hooks
│   └── utils.js                  # Currency, dates, categories, order statuses & helpers
└── middleware.js                 # Clerk route protection & edge rate limiting
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js 18+**
- A [Clerk](https://clerk.com/) account & application
- A [Convex](https://www.convex.dev/) account & project

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/Preadtor-OJAS/Nexora.git
cd Nexora
npm install
```

### 2. Configure Environment Variables

Copy `.env.local.example` to `.env.local` and fill in your credentials:

```bash
cp .env.local.example .env.local
```

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
CLERK_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Clerk Redirect URLs
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# Convex Deployment URL (generated by `npx convex dev`)
NEXT_PUBLIC_CONVEX_URL=https://xxxxxxxxxxxxxxxxxxxxxxx.convex.cloud

# Comma-separated list of admin email addresses for /admin access
NEXT_PUBLIC_ADMIN_EMAILS=admin@example.com
```

> **Note:** Also make sure your Clerk JWT Issuer domain in `convex/auth.config.js` matches your Clerk instance's `convex` JWT template.

### 3. Run Convex & Next.js Locally

Open two terminals in the `nexora` directory:

**Terminal 1 — Start Convex backend & schema sync:**
```bash
npx convex dev
```

**Terminal 2 — Start Next.js development server:**
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📜 Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server |
| `npm run build` | Builds the production application |
| `npm run start` | Runs the production server |
| `npm run lint` | Runs ESLint across the codebase |
| `npx convex dev` | Starts Convex local development & deploys schema/functions |
