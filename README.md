# musical-instruments
# 🎵 Musical Instruments Online Store

## 📌 Project Overview

This project is a **React-based online store for musical instruments**.

The application allows users to:

* Browse musical instrument products
* Add products to a shopping cart
* Manage items in the cart
* Complete a checkout process

This project demonstrates **React component structure, Redux state management, and responsive UI design**.

---

# 🧭 Application Pages

## 🏠 Home Page

The **Home Page** introduces the store and provides general information.

Features:

* Store name and tagline
* General description of the store
* Navigation bar (Navbar)
* Links to main pages:

  * Home
  * Products
  * Cart

---

## 🎸 Products Page

The **Products Page** displays the available musical instruments.

Features:

* Products displayed in categories
* Each product includes:

  * Image
  * Product name
  * Price
  * Short description

Additional functionality:

* **Add to Cart button**
* **Product Details Modal**

When clicking a product, a modal opens displaying:

* Larger product image
* Full description
* Additional price details

Products are stored in a **React state**.

---

## 🛒 Shopping Cart Page

The **Shopping Cart Page** shows all items added by the user.

Features:

* List of selected products
* Display product information
* Calculate **total cart price**
* Ability to:

  * Remove products from the cart
  * Change product quantities

---

## 💳 Checkout Page

The **Checkout Page** allows users to complete the purchase.

Features:

* Payment form including:

  * Full name
  * Address
  * Credit card information
* **Confirm payment button**

After a successful checkout:

* A confirmation message is displayed.

---

## 🧭 Navbar

A navigation bar appears on **every page**.

The Navbar includes links to:

* Home
* Products
* Cart

---

# 🎨 Design

The application focuses on a **clean and modern user interface**.

Design goals:

* Clean interface
* Modern layout
* User-friendly experience
* Responsive design across devices

---

# ⚙️ State Management

This project uses **Redux** to manage global state across the application.

Redux is responsible for managing:

* Shopping cart data
* Product selections
* User information

---

# 🧑‍💻 Code Quality

The project follows good development practices:

* Consistent naming conventions
* Clean and readable code
* Proper folder structure
* Meaningful variable and function names
* Clear comments where necessary

The application is **modular and well-structured**.
Each page has its own component, and reusable UI elements are placed in separate components.

---

# 🛠 Technologies Used

* React
* Redux
* JavaScript
* HTML
* CSS

---

# 📚 Project Purpose

This project was created as part of a **web development assignment** to demonstrate the ability to build a full frontend application using modern web technologies.
