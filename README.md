<div align="center">

# 🛒 AmarShop — Modern Responsive E-Commerce Web Application

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-4f46e5?style=for-the-badge&logo=githubpages&logoColor=white)](https://riajol-islam.github.io/amarshop-ecommerce/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

**A complete, single-page responsive E-Commerce web application built for the Web Engineering Lab Assignment.**

[View Live Demo](https://riajol-islam.github.io/amarshop-ecommerce/) · [Report Bug](https://github.com/riajol-islam/amarshop-ecommerce/issues) · [Request Feature](https://github.com/riajol-islam/amarshop-ecommerce/issues)

</div>

---

## 📌 Project Overview

**AmarShop** is a modern, interactive front-end e-commerce storefront designed with clean UI/UX principles, localized currency formatting (**BDT / ৳**), real-time search & filtering, persistent shopping cart management using browser `localStorage`, and a simulated multi-step checkout workflow.

---

## ✨ Key Features

- **🔍 Real-Time Search & Filtering:** Instant keyword search with clear button, synchronized category dropdown & filter pills (`All`, `Electronics`, `Fashion`, `Books`, `Accessories`), and dynamic price sorting.
- **👁️ Product Quick View Modal:** Interactive modal displaying high-resolution product images, ratings, descriptions, and custom quantity selectors.
- **🛍️ Persistent Slide-Over Cart:** Add, update, or remove cart items with automatic state persistence across page reloads via `localStorage`.
- **🎟️ Promo Code Engine:** Built-in coupon validation supporting the `STUDENT10` promo code for a **10% instant discount**.
- **💳 Multi-Method Checkout & Receipt:** Complete order placement form supporting **Cash on Delivery (COD)**, **bKash**, and **Card Payment**, generating an itemized order confirmation receipt.
- **📱 Fully Responsive Design:** Seamless layout across mobile phones, tablets, and desktop screens.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic page structure and accessible modal/drawer dialogs |
| **Tailwind CSS (CDN)** | Utility-first responsive styling, modern cards, and transitions |
| **Vanilla JavaScript (ES6+)** | DOM manipulation, state management, filtering, and `localStorage` sync |
| **Lucide / FontAwesome Icons** | Clean vector UI icons |

---

## 📂 Project Structure

```text
amarshop-ecommerce/
│
├── index.html          # Complete single-page application (HTML, Tailwind CSS & JS)
└── README.md           # Project documentation
