# QuickAITools-SaaS (Architectural & Learning Study)

A modern, production-grade AI-powered Software-as-a-Service (SaaS) utility platform. This application integrates multiple AI generation tools with an isolated multi-tenant architecture, robust API route optimization, and an automated Stripe subscription ecosystem.

> 💡 **Commit Author Note:** This repository was built and developed entirely by me (**Mohd Faiz Reza**). Due to a shared local development environment and global Git configuration on my machine, initial commits were pushed under my brother's GitHub author name (**"Shadow-Coder-888"**).
> 
> 🎓 **Learning & Development Note:** This project was developed as a guided architectural study to master full-stack production workflows, cloud deployments, and third-party API integrations.

---

## 🚀 Key Architectural Implementations

### 1. Multi-Tenant Data & Session Isolation
- Engineered using **Clerk Authentication** to manage multi-tenant user sessions securely.
- Configured logical access boundaries ensuring user data, API generation logs, and usage metrics are strictly isolated within the database tier.

### 2. High-Performance API Routing & Rate Limiting
- Designed custom Next.js serverless API route handlers (`app/api/`) optimized for minimal response latency.
- Built an internal API limiting middleware system backed by Prisma to track and cap free-tier generation credits before requiring a paid upgrade.

### 3. Asynchronous Stripe Webhook Pipeline
- Implemented real-time **Stripe Webhooks** to asynchronously handle and process complex global billing events (successful subscriptions, failed payments, renewals, and cancellations).
- Synced incoming stripe event payloads directly with the user’s subscription state inside the PostgreSQL database via Prisma.

---

## 🛠️ Tech Stack Matrix

- **Frontend & Core Framework:** Next.js (App Router) & React
- **Styling & UI Elements:** Tailwind CSS & Shadcn/ui component architectures
- **Authentication Gateway:** Clerk Auth
- **Database ORM Layer:** Prisma ORM interacting with a PostgreSQL instance
- **AI Processing Engines:** OpenAI API (Text and Image generation configurations)
- **Payment Processing Engine:** Stripe API & Stripe Webhooks

---

## 💡 Engineering Purpose & Portfolio Takeaways

This application was structured as a deep educational build to go far beyond simple template code and understand the structural complexities of enterprise software development. Key engineering concepts mastered during this learning journey include:
- Handling race conditions between frontend operations and raw external payment gateways using server webhooks.
- Efficient server-side data fetching directly through database transactions inside Next.js Server Components, entirely bypassing client-side fetch bottlenecks.
- Designing scalable relational schemas using Prisma to cleanly map transactional profiles, credit allocations, and subscription statuses.

---

## ⚙️ Local Development & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd QuickAITools-SaaS
   ```

2. **Install node dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables (`.env`):**
   Create a `.env` file in your root folder and add your specific credentials:
   ```env
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_key
   CLERK_SECRET_KEY=your_clerk_secret
   DATABASE_URL=your_postgresql_prisma_connection_string
   OPENAI_API_KEY=your_openai_secret_key
   STRIPE_API_KEY=your_stripe_secret_key
   STRIPE_WEBHOOK_SECRET=your_stripe_webhook_signing_secret
   ```

4. **Synchronize Schema with Database:**
   ```bash
   npx prisma db push
   ```

5. **Boot the local development engine:**
   ```bash
   npm run dev
   ```
