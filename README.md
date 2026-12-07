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

The **complete WordPress site**: WordPress core, the theme, every plugin, all uploaded images and locally hosted fonts, plus `database/full-site.sql`.

For privacy, the database export has **no** admin password hash, login sessions, security keys, chatbot log, payment settings, orders or form submissions. `wp-config.php` is not included either (it holds database settings and secret keys); use the `wp-config-sample.php` that comes with WordPress.

## Run it locally (XAMPP)

1. Clone this repo into `C:\xampp\htdocs\8-Landing-Page-2`.
2. Create a MySQL database in phpMyAdmin and import `database/full-site.sql`.
3. Copy `wp-config-sample.php` to `wp-config.php` and fill in the database name, user and password. Add fresh keys from https://api.wordpress.org/secret-key/1.1/salt/
4. If you use a different folder or domain, run `wp search-replace 'http://localhost/8-Landing-Page-2' 'http://YOUR-SITE' --all-tables`.
5. Set an admin password: `wp user update admin --user_pass=NEW-PASSWORD`.
6. Go to Settings > Permalinks and click Save, then open the site.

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
