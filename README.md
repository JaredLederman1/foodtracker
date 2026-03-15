# Pantry Tracker

A static single-page web application for tracking kitchen inventory, monitoring expiration dates, and logging meals. Runs entirely in the browser with no backend — all data is stored in `localStorage`.

## Features

- **Inventory Management** — Add, edit, and delete pantry items with name, category, quantity, unit, and expiration date
- **Expiration Warnings** — Color-coded alerts for items expiring soon (yellow within 7 days, red within 3 days, strikethrough when expired)
- **Meal Logger** — Select ingredients from your inventory, set quantities used, and automatically deduct stock
- **Meal History** — Browse a log of all past meals with ingredients and dates
- **Quick Add** — Pinned bottom bar for rapidly adding items with one tap
- **Search & Filter** — Find items by name, filter by category, sort by expiration/name/category/date added
- **CSV Export** — Download your full inventory as a CSV file
- **Mobile-Responsive** — Designed for one-handed use on a phone in the kitchen

## How to Deploy on GitHub Pages

1. **Fork** this repository (or push these files to a new GitHub repo)
2. Go to your repo's **Settings → Pages**
3. Under **Source**, select the branch (usually `main`) and root folder (`/`)
4. Click **Save**
5. Your app will be live at `https://<your-username>.github.io/<repo-name>/`

That's it — no build step required.

## How to Use

1. **Add items** via the "Add Item" tab or the quick-add bar at the bottom
2. **Monitor your pantry** on the Inventory tab — items are color-coded by expiration status
3. **Log a meal** from the "Log Meal" tab — select ingredients, enter quantities used, and confirm to auto-deduct stock
4. **View meal history** on the History tab
5. **Export** your inventory as CSV from the Inventory tab

## Tech Stack

- Pure HTML, CSS, and vanilla JavaScript
- No build tools, no frameworks, no dependencies
- Data persisted in browser `localStorage`
