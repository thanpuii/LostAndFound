# PESCE Campus Lost & Found

Campus Lost & Found Help Desk web application for **P.E.S. College of Engineering (PESCE), Mandya**.

## Features

- **Report Lost or Found Items**: Submit lost or found listings with item category, 12 PESCE campus zones, specific room/spot, date, description/identifying marks, optional compressed photo upload, and reporter contact details.
- **Search & Filtering**: Filter by status (`All`, `Lost`, `Found`, `Reunited`), category pills, campus zone, search query, and newest/oldest sort order.
- **Item Details & Status Updates**: View full details and photos, copy reporter contact info, mark items as reunited (or reopen them), and delete listings.
- **Client-Side Persistence**: Stores listings locally in the browser using `localStorage` (`pesce_lf_items_v1`) with zero backend dependencies.
- **One-Time Logo Setup & Export**: Optionally swap the header logo and export a standalone HTML file (`pesce-lost-and-found.html`).

## Running Locally

Open `index.html` directly in any modern web browser.

## Deploying to Vercel

1. Push this repository to GitHub (`https://github.com/thanpuii/LostAndFound.git`).
2. Import the repository on [Vercel](https://vercel.com/new) with default static settings (no build command or output directory override required).
