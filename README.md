# Shopfinity

A full-stack e-commerce application developed as a team project for COMPSCI 520 at the University of Massachusetts Amherst. Shopfinity brings customer shopping and seller product-management workflows together in a single web application, with a focus on product discovery and sale notifications.

## User interface

Original application screenshots from the project's final report.

| Sign in | Product catalog |
| :---: | :---: |
| <img src="docs/images/login.jpg" width="420" alt="Shopfinity sign-in interface"> | <img src="docs/images/product-catalog.jpg" width="420" alt="Shopfinity product catalog and categories"> |
| **Shopping cart** | **Seller dashboard** |
| <img src="docs/images/cart.jpg" width="420" alt="Shopping cart and order summary"> | <img src="docs/images/seller-dashboard.jpg" width="420" alt="Seller product management dashboard"> |

## Features

**Customers**
- Account registration and login
- Product browsing, keyword search, and category filters
- Product details and image galleries
- Shopping cart and item-quantity controls
- Sale notifications when a product in the cart goes on sale

**Sellers**
- Seller registration and product dashboard
- Add products, including descriptions, categories, prices, and images
- Edit existing product information
- Manage discounts and sale status

## System architecture

![Shopfinity client, Angular frontend, Flask backend and MongoDB architecture](docs/images/architecture.png)

The frontend communicates with a Flask REST API. The backend follows a modular Model–View–Controller structure, separating HTTP routes, business logic, and MongoDB data access.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Angular 16, TypeScript, HTML, CSS |
| Backend | Python, Flask, Flask-CORS |
| Database | MongoDB, PyMongo |
| Testing | Python unittest, Angular testing tools |

## API overview

The active Flask routes are defined in `Backend/views.py`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/login` | Account authentication |
| POST | `/signup` | Register a customer or seller |
| GET | `/product/all-products` | List products |
| POST | `/category` | Filter products by category |
| POST | `/search` | Search products by keyword |
| POST | `/cart` | Add a product to the cart |
| GET | `/orders` | Retrieve order/cart details |
| POST | `/seller/add-product` | Create a product listing |
| POST | `/editproduct` | Update a product |
| GET | `/sale-notification` | Retrieve sale notifications |

## Local setup

Prerequisites: Python 3, Node.js and npm compatible with Angular 16, and a MongoDB instance.

```bash
git clone https://github.com/vybhavinaga/Shopfinity.git
cd Shopfinity
```

### Backend

```bash
cd Backend
python -m pip install -r requirements.txt cryptography
python -m flask --app views run
```

Before running the backend, configure a MongoDB instance you own or are authorized to use. The archived project does not provide an environment-based connection configuration, so the database setup must be adapted locally. Do not commit database credentials.

### Frontend

In a separate terminal, from the repository root:

```bash
cd Frontend/shopfinity
npm ci
npm start
```

Open `http://localhost:4200`. The frontend is configured to reach the Flask API at `http://127.0.0.1:5000`.

## Repository layout

```text
Shopfinity/
├── Backend/
│   ├── views.py           # Flask routes
│   ├── controller.py      # Business logic
│   ├── Models.py          # MongoDB data access
│   ├── test_app.py        # API tests
│   ├── app.py             # Archived earlier implementation
│   └── requirements.txt
├── Frontend/shopfinity/   # Angular application
└── docs/images/           # Original project visuals
```

## Testing and limitations

The project includes backend test cases for signup, login, product creation, and catalog retrieval. The original report also documents browser performance analysis and identifies session persistence as future work.

Shopfinity is an academic prototype. Production deployment would require strengthened password storage, authorization, session handling, database configuration, and further security and integration testing. The documented backend does not include payment processing.
