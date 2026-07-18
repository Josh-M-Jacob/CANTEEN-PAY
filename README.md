# 🍽️ Smart Canteen Menu & Order Tracker

A lightweight, serverless web application designed to display a dynamic canteen menu, showcase meal combos, and track daily transactions. This project leverages **Google Sheets as a backend database**, allowing canteen admins to update prices and items in real-time without needing to edit any code.

---

## ✨ Features

* **Live Menu Synchronization:** Fetches item names, numbers, and prices directly from a Google Sheet in real-time.
* **Smart Categorization:** Users can filter the menu by specific cuisines or categories (e.g., Veg, Non-Veg, Snacks) with instant UI updates.
* **Combo Meals Display:** A dedicated section for special meal combos, featuring image background support, descriptions, and dynamic pricing.
* **Live Transaction Tracking:** A transaction ledger that parses raw timestamps into a clean, readable format (Month, Day, Time) and displays order details.
* **Bestsellers Toggle:** A quick-view button to reveal the most popular items.
* **End-of-Day Processing:** Integrated with Google Apps Script to securely finalize daily logs and insert visual dividers in the transaction history.
* **Admin Quick-Edit:** A built-in "Edit DB" button that securely redirects authorized admins straight to the Google Sheet.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Database:** Google Sheets
* **API / Data Fetching:** Google Visualization API (GViz) & Fetch API
* **Backend Logic:** Google Apps Script (for End Day automations)

---

## ⚙️ How It Works (Architecture)

This project avoids expensive database hosting by using Google Sheets as a headless CMS. The database consists of three main sheets:

1. **ITEMS_DB:** Stores individual menu items, their categories, and prices.
2. **COMBOS_DB:** Stores combo names, descriptions, prices, and image URLs.
3. **TRANSACTIONS_DB:** Logs active orders, amounts, and exact timestamps.

The frontend uses the `gviz/tq` endpoint to securely fetch this data as a JSON object, parses it using standard JavaScript, and injects it dynamically into the DOM.

**🚀 Live Demo:** [Click here to view the live app!] https://canteen-pay.onrender.com

A lightweight, serverless web application designed to display a dynamic canteen menu, showcase meal combos, and track daily transactions. This project leverages **Google Sheets as a backend database**, allowing canteen admins to update prices and items in real-time without needing to edit any code.

---

## ✨ Features
