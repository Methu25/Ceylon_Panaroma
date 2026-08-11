# 🌴 Ceylon Panorama (Ceylon_Panaroma)

> **A Comprehensive Tourism & E-Commerce Web Platform for Exploring Sri Lanka**

---

## 📌 Project Overview

**Ceylon Panorama** is an all-in-one web portal designed to promote Sri Lankan tourism and local products. It provides immersive travel discovery, booking services (hotels, medicare, transport, tour guides), souvenir and local product shopping, secure checkout simulations, and an administrative dashboard for real-time inventory and package management.

---

## 👑 Project Leadership & Key Contributors

### 🚀 Lead Developer & Team Leader
**Yohan Methusael** ([@Methu25](https://github.com/Methu25))
* **Leadership & Strategy:** Spearheaded the project architecture, database design, repository coordination, full-stack workflow integration, and UI design standards.
* **Core Technical Delivery:** Built core database integrations (`db.php`), E-commerce store engine (`products.php`), logout/auth session flows, main homepage (`home.php`), and centralized asset management.

### ⭐ Key Developer & Core Coder
**MTR Mathota / Rashvini** ([@coder-chetto](https://github.com/coder-chetto))
* **Service & Cart Architecture:** Built the primary Shopping Cart system (`cart.php`, `cart.js`), Hotel Booking system (`hotel.php`, `hotel.js`), Transport system (`transport.php`, `transport.js`), and Service Payment engine (`fakepaymentservices.php`).

---

### 👥 Full Development Team & Contributions

| Role | Contributor | Key Modules & Areas |
| :--- | :--- | :--- |
| 👑 **Project Lead & Core Dev** | **Yohan Methusael** ([@Methu25](https://github.com/Methu25)) | Overall Leadership, DB Architecture, Products Engine, Cart Mechanics, Home Page & UI Integration |
| ⭐ **Lead Coder / Key Dev** | **MTR Mathota / Rashvini** ([@coder-chetto](https://github.com/coder-chetto)) | Shopping Cart System, Hotel & Transport Booking Modules, Service Payment Logic |
| 🛠️ **Admin & Backend Lead** | **K. Rakshan** ([@Rakshan200417](https://github.com/Rakshan200417)) | Dynamic Admin Dashboard (`admin_dashboard.php`), Package & Product CRUD APIs |
| 🎨 **Module Developers** | **P. Rejishanth** ([@Rejishanth](https://github.com/Rejishanth)) | Nature Module (`nature.php`, `nature.js`, `nature.css`) |
| | **Sandil Ranmeth** ([@rwsrrajasekara](https://github.com/rwsrrajasekara)) | Medicare Module & Payment Success simulation |
| | **Mohamed Dhilshan** ([@Dhilshan02](https://github.com/Dhilshan02)) | Media Gallery (`gallery.php`) & Theme styling |
| | **Yashara Gamage** ([@YasharaGamage](https://github.com/YasharaGamage)) | Auth CSS, Cart UI updates & Test modules |
| | **Deesara Lakmal** ([@DeesaraLakmal](https://github.com/DeesaraLakmal)) | Sign-up logic & Admin signup flows |
| | **Thamilini Gobalakrishnan** ([@gthamilini](https://github.com/gthamilini)) | Adventure module (`adventure.php`) & Service pages |
| | **Sanith Sathnidu** ([@SanithSathnidu](https://github.com/SanithSathnidu)) | Product UI styling & layout components |

---

## ✨ Key Features & Capabilities

### 🧳 Tourism & Exploration Themes
* **Nature Exploration:** Discover Sri Lankan waterfalls, rainforests, and wildlife sanctuaries (`nature.php`).
* **Culture & Heritage:** Experience ancient ruins, temples, and cultural festivals (`culture.php`).
* **Adventure & Activities:** Hiking, surfing, water sports, and safaris (`adventure.php`).
* **Interactive Media Gallery:** Photo showcases for Sri Lankan attractions (`gallery.php`).

### 🛠️ Tourism Services & Bookings
* **Hotel Reservations:** Browse and select hotels (`hotel.php`, `hotel.js`).
* **Travel & Transport:** Vehicle rentals and chauffeur bookings (`transport.php`, `transport.js`).
* **Medicare & Wellness:** Medical tourism and emergency contacts (`medicare.php`, `medicare.js`).
* **Tour Guides:** Hire experienced local guides (`service.php`).

### 🛒 E-Commerce & Shopping Cart
* **Souvenir & Product Catalog:** Browse authentic Sri Lankan crafts, tea, spices, and clothing (`products.php`).
* **Dynamic Shopping Cart:** Persistent cart management, quantity manipulation, total calculation (`cart.php`, `cart.js`, `AddProductToCart.php`).
* **Payment Simulation:** Secure mock checkout for goods & services (`FakePayment.php`, `payment_success.php`).

### 🔑 Authentication & Admin Portal
* **User Authentication:** Secure Sign Up and Sign In for customers (`signup.php`, `signin.php`).
* **Admin Management Portal:** Dedicated backend dashboard to add, update, and remove products and travel packages dynamically (`admin_dashboard.php`).

---

## 🛠️ Tech Stack & Architecture

* **Frontend:** HTML5, CSS3 (Custom Responsive CSS & Bootstrap 4), JavaScript (ES6 AJAX/Fetch API)
* **Backend:** PHP 8.x
* **Database:** MySQL / MariaDB (`ceylon_panaroma`)
* **Development Environment:** XAMPP / WAMP / MAMP

---

## 🚀 Setup & Installation Guide

### Prerequisites
1. Install **XAMPP** (or any local PHP & MySQL web server environment).
2. Install **Git**.

### Installation Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Methu25/Ceylon_Panaroma.git
   ```

2. **Move Project to Local Web Server Directory:**
   Copy the `Ceylon_Panaroma` folder into your server's root web directory:
   * **XAMPP:** `C:\xampp\htdocs\Ceylon_Panaroma`
   * **WAMP:** `C:\wamp64\www\Ceylon_Panaroma`

3. **Database Setup:**
   * Start **Apache** and **MySQL** in XAMPP Control Panel.
   * Open `http://localhost/phpmyadmin` in your web browser.
   * Create a new database named `ceylon_panaroma`.
   * Ensure database credentials in `BackEnd/db.php` match your local environment:
     ```php
     $servername = "localhost";
     $username = "root";
     $password = "";
     $dbname = "ceylon_panaroma";
     ```

4. **Run the Application:**
   * Open your browser and navigate to:
     ```text
     http://localhost/Ceylon_Panaroma/BackEnd/home.php
     ```
   * Access the Admin Dashboard at:
     ```text
     http://localhost/Ceylon_Panaroma/BackEnd/admin_dashboard.php
     ```

---

## 📁 Repository Directory Structure

```text
Ceylon_Panaroma/
├── BackEnd/                    # PHP backend logic, APIs & master pages
│   ├── db.php                  # Database connection configuration
│   ├── home.php                # Homepage entry point
│   ├── products.php            # E-commerce store page
│   ├── cart.php & cart.js      # Shopping cart backend & logic
│   ├── hotel.php & hotel.js    # Hotel booking module
│   ├── transport.php & .js     # Transport booking module
│   ├── medicare.php & .js      # Medicare service module
│   ├── admin_dashboard.php     # Admin control panel
│   ├── FakePayment.php         # Payment processing simulation
│   └── images/                 # Assets & destination media
├── FrondEnd/                   # Frontend assets, stylesheets & secondary templates
│   ├── css/                    # Custom CSS styling files
│   ├── js/                     # Client-side JavaScript helpers
│   └── images/                 # Theme gallery & promotional banners
└── README.md                   # Project documentation
```

---

## 📜 License & Credits

Developed by the **Ceylon Panorama Team** under the project leadership of **Yohan Methusael** ([@Methu25](https://github.com/Methu25)) with key engineering contributions by **MTR Mathota / Rashvini** ([@coder-chetto](https://github.com/coder-chetto)).