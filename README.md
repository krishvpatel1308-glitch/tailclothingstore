# 🛍️ Tail Clothing Store - Full-Stack E-Commerce Web Application

[![Python Version](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue.svg)](https://www.python.org/)
[![Django Version](https://img.shields.io/badge/django-6.0%2B-green.svg)](https://www.djangoproject.com/)
[![Database](https://img.shields.io/badge/database-PostgreSQL-336791.svg)](https://www.postgresql.org/)
[![Frontend](https://img.shields.io/badge/styling-TailwindCSS%20%2B%20Swiper.js-38B2AC.svg)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/license-MIT-purple.svg)](LICENSE)

> A modern, responsive, full-featured clothing and fashion e-commerce platform built with **Django**, **PostgreSQL**, and **Tailwind CSS**. Designed for seamless customer shopping journeys, dynamic cart interactions, and robust user authentication.

---

## 🌟 Live Demo & Preview

<p align="center">
  <img src="demo/tail_clothing_store_demo.gif" alt="Tail Clothing Store Demo Walkthrough" width="850">
</p>

- **🎬 Full HD Video Demo:** Included in [`demo/tail_clothing_store_demo.mp4`](demo/tail_clothing_store_demo.mp4)
- **🚀 LinkedIn Launch Guide:** Complete post templates & video scripts in [`demo/LINKEDIN_DEMO_GUIDE.md`](demo/LINKEDIN_DEMO_GUIDE.md)
- **🌐 Live Hosted Demo:** [https://tailclothingstore.onrender.com](https://tailclothingstore.onrender.com) *(or your deployed URL)*

---

## 🚀 Key Features

### 🛒 Customer Experience & Shopping
- **Interactive Home Page:** Engaging hero sliders, trending collections, category highlights, and promotional banners.
- **Filterable Product Catalog (`/shop.html`):** Multi-facet filtering by category (T-Shirts, Hoodies, Accessories), size (S, M, L), and color with dynamic sorting (Latest, Popularity, Alphabetical).
- **Product Details Page (`/single-product-page.html`):** High-resolution image zoom, thumbnail gallery, size & quantity selectors, and product reviews.
- **Dynamic Shopping Cart (`/cart.html`):** Real-time client-side calculation for quantity increment/decrement, item removal, coupon discounts, shipping rates, and subtotal.
- **Streamlined Checkout Flow (`/checkout.html`):** Clean billing address input, shipping toggle, order summary preview, and payment method selection.

### 🔐 Backend & Security
- **Django Authentication (`/register.html` & `/login.html`):** Secure user registration, credential hashing, session management, and "Remember Me" persistence.
- **PostgreSQL Database:** Scalable relational models for products, categories, user profiles, and orders.
- **Django Admin Dashboard (`/admin/`):** Full administrative control to manage products, categories, users, and store inventory.
- **Production-Ready Architecture:** Configured for cloud deployments (Render, Railway, Heroku) with WhiteNoise static file handling and environment variable management.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend Framework** | Django 6.0 (Python 3.13) |
| **Database** | PostgreSQL / SQLite (Development) |
| **Frontend Styling** | Tailwind CSS, FontAwesome 6 |
| **Interactivity & Sliders** | Vanilla JavaScript (ES6+), Swiper.js 11, Alpine.js |
| **Static & Media Serving** | WhiteNoise, Django Staticfiles |
| **Production Server** | Gunicorn WSGI |

---

## 📂 Project Structure

```text
Tailclothingstore6037/
│
├── app3/                        # Core Store Application
│   ├── migrations/              # Database schema migrations
│   ├── static/assets/           # CSS, JavaScript (script.js), Images, Fonts
│   ├── templates/               # Django HTML Templates
│   │   ├── index.html           # Homepage & Hero Showcase
│   │   ├── shop.html            # Product Catalog with Filters
│   │   ├── single-product-page.html # Product View & Gallery
│   │   ├── cart.html            # Shopping Cart & Calculations
│   │   ├── checkout.html        # Checkout & Address Form
│   │   ├── register.html        # Login & Signup Form
│   │   └── 404.html             # Custom 404 Error Page
│   ├── admin.py                 # Django Admin model registrations
│   ├── models.py                # Database models (Product, User profile)
│   ├── urls.py                  # App URL routing
│   └── views.py                 # View controllers & Authentication logic
│
├── pro3/                        # Django Project Configuration
│   ├── settings.py              # Settings (DB, Static, Security, WhiteNoise)
│   ├── urls.py                  # Root URL configuration
│   └── wsgi.py                  # WSGI entry point for web servers
│
├── .env.example                 # Environment variable templates
├── .gitignore                   # Git ignore rules for clean commits
├── manage.py                    # Django CLI utility
├── Procfile                     # Process manager for cloud hosting (Render/Railway)
├── requirements.txt             # Pinned project dependencies
└── README.md                    # Project documentation
```

---

## ⚡ Quick Start (Local Setup)

### 1. Clone the repository
```bash
git clone https://github.com/your-username/tailclothingstore.git
cd tailclothingstore
```

### 2. Create and activate a virtual environment
```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Copy `.env.example` to `.env` and update credentials:
```bash
cp .env.example .env
```

### 5. Apply Migrations & Create Superuser
```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Run the Development Server
```bash
python manage.py runserver
```
Visit **`http://127.0.0.1:8000/`** in your browser! 🎉

---

## ☁️ Deployment Guide (Render / Railway)

1. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit of Tail Clothing Store"
   git branch -M main
   git remote add origin https://github.com/your-username/tailclothingstore.git
   git push -u origin main
   ```
2. **Deploy on Render (Free):**
   - Create a new **Web Service** connected to your GitHub repo.
   - **Environment:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt && python manage.py collectstatic --no-input && python manage.py migrate`
   - **Start Command:** `gunicorn pro3.wsgi:application`
   - Add environment variables (`DATABASE_URL`, `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS=*`).

---

## 📬 Contact & Connect

- **Author:** Krima Patel
- **LinkedIn:** [Connect on LinkedIn](https://www.linkedin.com/)
- **Project Repo:** [GitHub Repository](https://github.com/)
