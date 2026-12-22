# Web Stok Management

Inventory management web app for a food business (central kitchen + branches):
ingredients, recipes, stock movements, sales, and weekly/monthly reports.

## Modules

- **Master data** — products, product categories, ingredients, units, measures (takaran), recipes
- **Stock** — central stock, branch stock, damaged stock, stock drops to branches, stock requests
- **Usage & sales** — ingredient usage and sales entries
- **Reports** — weekly and monthly reports for stock drops, usage, sales and stock checks
- **Schedules**, news, user management and role-based access

## Run locally

1. Put the project in your web root (e.g. `htdocs/web-stok-management`).
2. Create a MySQL database and set the credentials in `application/config/database.php`.
3. Set `base_url` in `application/config/config.php`.
4. Open it in the browser.

> The database schema is not included in this repository.

## Stack

PHP · CodeIgniter 3 · MySQL · Bootstrap
