<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>


# Laravel 12 Filament Starter

A clean and minimal **Laravel 12 fullstack starter** with **Filament Admin Panel**, designed to help developers quickly bootstrap internal tools, admin dashboards, or MVP backends without unnecessary complexity.

This project focuses on **clarity, simplicity, and fast setup**, not feature overload.


## Features

* Laravel 12
* Authentication (login & logout)
* Simple role system (`admin`, `user`)
* Filament Admin Panel
* Post management (CRUD)
* Database seeders (admin user)
* Clean and understandable structure


## Tech Stack

* PHP 8.2+
* Laravel 12
* Filament
* MySQL



## Installation

1. Clone the repository
2. Install dependencies
3. Copy environment file and configure database
4. Run migrations and seeders
5. Start the local server

After installation, the application should be ready to use.


## Admin Access

An admin account is created automatically using database seeders.
The admin panel is intended for internal or trusted use only.


## Role System (Important Note)

This project includes a **simple role column** in the users table.

Currently:

* Role-based authorization is **not enforced at every route or action**
* The role system is intentionally minimal

This starter is meant to be **extended** based on your project needs.

If you require:

* Fine-grained permissions
* Policies and gates
* Advanced access control

You are encouraged to implement them on top of this foundation.

---

## Posts Module

The `Post` model is used as the main example resource.

Fields:

* Title
* Slug
* Content
* Status (draft / published)

This module demonstrates how to structure CRUD features using Filament.


## Intended Use Cases

* Admin dashboards
* Internal tools
* MVP backends
* Learning Filament + Laravel 12
* Starter for freelance or personal projects

This project is **not** intended to be a full CMS or SaaS out of the box.


## Customization

You are free to:

* Rename models
* Add new modules
* Extend authorization
* Modify UI and styling

Think of this repository as a **starting point**, not a final product.


## Support & Contribution

If this project saves you time or helps you build something useful, you may support it via donation.

Contribution, issues, and pull requests are welcome.


## License

This project is open-source and available under the MIT License.

You are free to use it for personal or commercial projects.

