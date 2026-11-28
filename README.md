# Nova Digital — Digital Storefront Demo

A responsive, dark premium demo storefront for digital products, built with vanilla HTML, CSS and JavaScript. No build step is required.


## Run it
Open `index.html` in a modern browser, or serve the folder locally (recommended):

```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.

## Demo features
- Responsive storefront / landing page
- Product catalog, categories, search and sort
- Wishlist toggling
- Cart and subtotal
- Demo checkout (creates a local order only)
- User orders list
- Admin demo product CRUD (add/edit/delete)
- Admin demo orders list
- Data persistence using browser localStorage

## Important limitations
This is a runnable frontend demo, not a production commerce platform. It does **not** include server/database/authentication, real payment gateway, payment webhook verification, real file delivery, email, user accounts, or production security. Demo admin is not authenticated and should never be used to manage real products or transactions. Checkout does not charge a customer.


## Production next steps
1. Migrate demo state from `localStorage` to a server database.
2. Add authentication and server-side role permissions.
3. Integrate a payment provider in sandbox, then production; verify signed webhooks server-side.
4. Store digital files in private storage and generate expiring authorized download links.
5. Add email notifications, order receipts, refunds/support workflows, rate limiting, audit logs, and tests.

## Reset demo state
Clear this site's browser storage (localStorage keys beginning `nova_`) to restore the default products and empty cart/orders.
