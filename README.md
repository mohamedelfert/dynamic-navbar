# Dynamic Navbar

A small plain **PHP/MySQL (PDO)** example that builds a **navigation bar dynamically from the database**: top-level menu items come from a `menu` table, and each item's dropdown links come from a `submenu` table.

## How it works

- `index.php` connects to MySQL with PDO, fetches all rows from `menu` ordered by ID, and for each item queries `submenu` where `cat_id` matches the menu item.
- The menu and its submenus are rendered as a nested HTML list, styled by `style.css` (dropdown on hover).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP with PDO |
| Frontend | HTML, CSS |
| Database | MySQL — database `navbar` with `menu` and `submenu` tables |

## Getting started

### Requirements

- PHP with the PDO MySQL extension
- MySQL
- A web server (Apache/XAMPP or PHP's built-in server)

### Installation

```bash
git clone https://github.com/mohamedelfert/dynamic-navbar.git
cd dynamic-navbar
```

1. Create a MySQL database named `navbar` with `menu` (`id`, `name`) and `submenu` (`id`, `name`, `cat_id`) tables, and insert a few rows.
2. If your local MySQL credentials differ from the defaults in `index.php`, update the DSN/user/password there — and never commit real credentials to a public repository.
3. Serve the project root:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` to see the database-driven navbar.
