# BrickWorks Inventory & Operations Manager

A web-based inventory and operations management prototype (living BRD) designed for brickworks (brick kilns / *bhatta*) to replace pen-and-paper registers.

**Live Demo:** https://manavgoyal111.github.io/brickworks-inventory/

## Roles & Demo Accounts
- **Super Admin (`manav@brickworks.com` / `super123`)**:
  - **Dashboard**: App-wide aggregate KPIs (Total Bhattas, Total Ready Bricks, Total Pending Due, Total Users).
  - **Bhattas**: Visual breakdown of ready bricks per Bhatta + **+ Add Bhatta** modal.
  - **Users & Roles**: Create new Manager/Viewer accounts, assign Bhattas, and promote/demote roles with confirmation.
  - **Audit Log**: Track user actions with timestamps.
  - **Reset Demo Data**: Clear all `localStorage` data and restore defaults.
- **Manager (`sashi@brickworks.com` / `manager123`)**:
  - Locked to their assigned Bhatta (e.g. *Forbesganj Bhatta*, *Matihari Bhatta*, *Bathnaha Bhatta*).
  - Full access to log **Production & Kiln**, **Supplies & Fuel** (including **Kiln Chamber Coal Tracker**), **Workers & Pay** (with **+ Peshgi** advances), **Sales & Dispatch** (partial *Udhaar* payments, **Customer Ledger**, **WhatsApp** receipts), and **Expenses & Cash**.
  - **Export CSV (Excel)** and **Print Register** from the **⚙️** Options menu.
- **Viewer (`user@brickworks.com` / `viewer123`)**:
  - Read-only access to their assigned Bhatta's registers.

## UI & UX Features
- **Bilingual (English / हिंदी)**: Instant language toggle across navigation, KPIs, tables, modals, and hover tooltips (persisted in `localStorage`).
- **Dark / Light Mode**: Theme toggle persisted in `localStorage`.
- **Responsive**: Collapsible icon-first sidebar on desktop and full-width mobile navigation.
- **Local Persistence**: All entries, users, Bhattas, and audit logs are saved in `localStorage`.

## Running Locally
Open `index.html` directly in any desktop or mobile browser.
