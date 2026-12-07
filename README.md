# SurjoGrid: Landing Page 2 (WordPress)

Lab project 8 of 9 · **Live:** https://surjogrid.masumaflow.com

A second landing page project developed in a local WordPress environment, "SurjoGrid" presents an innovation idea: a smart plug-and-play solar kit with a battery and a Bangla mobile app for rural homes and shops in Bangladesh. To experiment with different structures, it uses a new dark green and sun-yellow style and a different set of Elementor blocks, including image hotspots, tabs, progress bars, price tables, flip boxes, a review carousel and an FAQ accordion. An interactive savings calculator lets visitors move a slider and see their monthly savings, payback time and CO2 saved, and a two-step pre-order form completes the page. This project highlights the flexibility of WordPress for building and refining engaging, idea-focused pages.

## Built with

WordPress 7.1.5, on a local XAMPP server, now hosted at https://surjogrid.masumaflow.com

**Theme**

- Hello Elementor 3.5.2

**Plugins**

- All-in-One WP Migration and Backup 7.114
- Elementor 4.4.2
- PRO Elements 4.4.2

## What is in this repo

- `wp-content/uploads/`: images and logos used on the site (Unsplash photos), plus locally hosted fonts
- `database/content.sql`: pages, Elementor layouts, menus, products and settings. It has **no** user accounts, passwords, API keys, orders, logs or form entries.

WordPress core and the third-party theme and plugins listed above are not included. Install them from wordpress.org (Pro Elements from its GitHub releases).

## Restore locally

1. Install WordPress and create an admin user.
2. Install and activate the theme and plugins listed above.
3. Copy this repo's `wp-content` folder over the site's `wp-content`.
4. Import `database/content.sql` with phpMyAdmin or `mysql`.
5. Run `wp search-replace 'http://localhost/8-Landing-Page-2' 'http://YOUR-SITE' --all-tables`, then `wp elementor flush-css`.

## Screenshots

**Hero**

![Hero](screenshots/8-hero.jpg)

**Savings calculator**

![Savings calculator](screenshots/r8-calc.jpg)

**Impact goals**

![Impact goals](screenshots/r8-calc2.jpg)

**Packages & flip boxes**

![Packages & flip boxes](screenshots/8-price.jpg)

---

Made by **Masuma Shikder** for the Web Engineering Lab (0613-228), Department of Multimedia and Creative Technology, Daffodil International University, Summer 2026.
