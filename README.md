# Amazon Clone

A full-stack e-commerce web application built with **Python** and **Django**. It includes a product catalog, category browsing, search, ratings and reviews, a session-backed shopping cart, user accounts, checkout and order tracking, and admin fulfillment dashboards.

## Tech Stack

- **Backend:** Python 3.10+, Django (`>=4.2.0,<5.2.0`), Pillow
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript, Bootstrap 5

## Features

- **Catalog & Search:** Browse products by category, view product details and stock counts, and search by keyword.
- **Ratings & Reviews:** Authenticated users can submit star ratings and written reviews on product pages.
- **Shopping Cart:** Session-based cart supporting add, quantity update, and delete operations for guests and signed-in users.
- **Accounts & Profiles:** Registration, login/logout, password reset flow, and automatic `Profile` and `ShippingAddress` creation on signup.
- **Checkout & Orders:** Multi-step checkout (`/payment/checkout`, `/payment/billing_info`, `/payment/process_order`) storing `Order` and `OrderItem` records.
- **Admin & Fulfillment:** Product/category management views (with CSV/Excel export endpoints) plus shipped/pending order dashboards (`/payment/shipped_dash`, `/payment/not_shipped_dash`) with automatic `date_shipped` timestamping via a `pre_save` signal.

## Project Structure

```text
Amazon/
├── Amazon/              # Project settings, root URLs, WSGI/ASGI config
├── Amazonapp/           # Storefront, auth, profiles, catalog, ratings, reviews, admin views
├── cart/                # Session-backed shopping cart state, context processor, and views
├── payment/             # ShippingAddress, Order, OrderItem, checkout, and dispatch dashboards
├── static/              # CSS, JavaScript, and static images
├── media/               # Uploaded product and category images
├── manage.py
├── requirements.txt
└── .env.example
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/RayaanAlmas-8/Amazon-Clone.git
   cd Amazon-Clone
   ```

2. **Create and activate a virtual environment**
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables (optional, for email)**
   Set `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` in your environment for Gmail SMTP (`smtp.gmail.com:587`). See `.env.example` for the expected variable names.

   > Note: `Amazon/settings.py` reads `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` from `os.environ` directly; `SECRET_KEY` and `DEBUG` are currently defined in `settings.py` and should be changed before deploying to production.

5. **Run database migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create an admin user**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server**
   ```bash
   python manage.py runserver
   ```

Visit `http://127.0.0.1:8000` in your browser.
