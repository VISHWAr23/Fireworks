# Selvaganapathy Traders — Storefront & Admin Catalog

Web storefront and admin product catalog application built with **React**, **Vite**, and **Tailwind CSS**.

- **Live Storefront:** https://selvaganapathytraders.in/
- **Backend Repository:** [`VISHWAr23/Fireworks-Server`](https://github.com/VISHWAr23/Fireworks-Server)

---

## Features

- **Customer Storefront:** Browse product catalogs and categories and export/print order estimates as PDFs.
- **Admin Dashboard (`/_admin`):** Authenticated CRUD management (`FireworksProductsCRUD`) for managing products and catalog listings.

---

## Tech Stack

- **Frontend:** React 19, Vite 6, React Router, Tailwind CSS, Lucide React
- **Integrations & Exports:** Axios, Firebase, EmailJS, `jspdf`, `jspdf-autotable`, `pdfkit`, `pdfmake`

---

## Local Development

```bash
cd frontend
npm install
npm run dev
```

Available scripts inside `frontend/`:

- `npm run dev` — Start the development server
- `npm run build` — Build for production
- `npm run preview` — Preview the production build
- `npm run lint` — Run ESLint
