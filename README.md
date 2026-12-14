# E-SHOP

Small e-commerce website built in **PHP and MySQL** as a learning project (2023). Customers browse a product catalogue, create an account and order products into a shopping cart. An administrator manages the shop from a back-office.

<!-- Add a screenshot of the home page: ![Home page](docs/home.png) -->

## Features

### Customer side
- **Product catalogue**: products shown as cards with image, name and description
- **Search**: find products by name
- **Product page**: details, price, category and an order form with quantity
- **Registration and login** with PHP sessions, and logout
- **Shopping cart**: list of ordered products, line totals, global total, and delete a line
- **User profile page** (only for logged-in users)
- Success and error messages with SweetAlert2

### Admin back-office
- Separate admin login
- Dashboard with side menu: categories, products, customers, stock reports, profile
- **Products**: list, add (with image upload, category and initial stock), edit and delete
- **Categories**: list and edit
- **Stock** follow-up for each product

## Tech stack

| Layer    | Technologies |
|----------|--------------|
| Backend  | PHP (PDO) |
| Database | MySQL (phpMyAdmin) |
| Frontend | HTML, CSS, Bootstrap 5.3, SweetAlert2 |

## Database

7 tables: `produits` (products), `categories`, `stocks`, `paniers` (carts), `commandes` (order lines), `visiteurs` (customers) and `administrateur`.

## Getting started

1. Install a local PHP/MySQL server: **XAMPP**, **WAMP** or **MAMP**.
2. Copy the project into the server folder (`htdocs` for XAMPP, `www` for WAMP).
3. In phpMyAdmin, create a database called `e-shop` and import `e-shop.sql`.
4. The database connection is in the `connect()` function of `inc/functions.php`. By default it uses `localhost`, user `root` and an empty password (XAMPP/WAMP default). Change them if your setup is different.
5. Open `http://localhost/e-shop/` in your browser.

## Project structure

```
e-shop/
├── index.php          # Catalogue and search
├── produit.php        # Product details and order form
├── panier.php         # Shopping cart
├── inscription.php    # Registration
├── connexion.php      # Login
├── deconnexion.php    # Logout
├── profile.php        # User profile
├── actions/           # Order and delete-order scripts
├── admin/             # Back-office: login, dashboard, products, categories, stocks, customers
├── inc/               # Header, footer and database functions
├── images/            # Product pictures
└── e-shop.sql         # Database dump
```

## What I learned

- Building a dynamic website with PHP and MySQL
- Connecting to a database with PDO
- Managing users with sessions (login, logout, protected pages)
- Building a shopping cart: orders, quantities and totals
- Building a back-office with CRUD operations and image upload
- Making a responsive interface with Bootstrap

## What I would improve today

This is one of my first projects. With what I have learned since (Spring Security, JWT, BCrypt in my final-year project [T€chno-Bank](https://github.com/Abdel2222/banking-app)), I would:

- hash passwords with `password_hash()` / `password_verify()` instead of MD5
- escape every value displayed in the page with `htmlspecialchars()` to prevent XSS
- use prepared statements everywhere to prevent SQL injection
- add CSRF tokens to the forms
- stop storing the password in the session
- protect every admin page with a session check, and store the admin account in the database instead of in the code
- validate uploaded images (type and size)

## Author

**Abdelbaki Bendahou**: Full-stack developer (Java / Spring Boot / Angular), Brussels
- LinkedIn: [abdelbaki-bendahou](https://www.linkedin.com/in/abdelbaki-bendahou-30b954254/)
- GitHub: [Abdel2222](https://github.com/Abdel2222)
