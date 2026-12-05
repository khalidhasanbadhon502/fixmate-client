# FixMate Client 🛠️

Frontend application for **FixMate**, a modern and responsive home service repair booking platform built with Next.js (React), Tailwind CSS, Framer Motion, and Stripe integration.

- **Live Site:** https://fixmate-woad.vercel.app/
- **Backend Repository:** https://github.com/khalidhasanbadhon502/fixmate-server

---

## 🚀 Tech Stack

- **Framework:** Next.js / React.js
- **Styling & UI:** Tailwind CSS, DaisyUI / ShadCN UI
- **Animations:** Framer Motion
- **Payment Processing:** Stripe SDK (@stripe/stripe-js)
- **State & Data Fetching:** React Hooks / Axios

---

## 🛠️ Features

- **Responsive Landing Page:** Highlighting modern hero sections, key features, and service collections.
- **Service Catalog & Filtering:** Browse repair services with category-based filtering.
- **Dynamic Booking System:** Interactive booking form with date, time, and address selection.
- **Stripe Checkout Payment:** Secure and seamless Stripe payment gateway integration.
- **Role-Based Dashboards:**
  - **Customer Dashboard:** Track live booking statuses and payment history.
  - **Technician Dashboard:** Manage assigned repair jobs and update statuses (`in_progress`, `completed`).
  - **Admin Dashboard:** Approve/reject service listings and oversee platform management.

---

## 📁 Project Structure

```text
fixmate-client/
├── app/
│   ├── (auth)/
│   ├── dashboard/
│   ├── payment/
│   ├── services/
│   ├── layout.js
│   └── page.js
├── components/
│   ├── shared/
│   └── ui/
├── public/
├── .env.local
├── package.json
└── README.md
