# Vola Order Desk

Phone order-entry app for the Vola Global sales team.

Live app: https://ecom-vola.github.io/vola-orders/

Salespeople sign in, search a SKU, see a limited available quantity, and place
an order. Real warehouse stock is held in a separate, admin-only table in
Supabase and is never sent to a salesperson's phone.

`index.html` is the whole app — a single file, no build step.
The Supabase URL and publishable key inside it are safe to be public; access is
controlled by row-level security policies and the login.
