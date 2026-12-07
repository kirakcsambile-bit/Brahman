# Campus Bites

Cafeteria ordering kiosk and staff panel for Richwell Colleges (school project).

## Run it
Needs **Node.js 22.13 or newer** (uses the built-in SQLite). No `npm install` needed.

```
npm start
```
Open http://localhost:3000

- Student kiosk: `/student/menu.html`
- Staff panel: `/staff/login.html`
- "Now Serving" TV screen: `/staff/display.html`

## Demo logins (local demo only)
| Username | Password | Role |
|---|---|---|
| manager | manager123 | Manager |
| staff1 | staff1123 | Staff |
| staff2 | staff2123 | Staff |

Set `NODE_ENV=production` to get random passwords instead, or choose your own with
`MANAGER_PASSWORD`, `STAFF1_PASSWORD`, `STAFF2_PASSWORD`.

Demo student IDs: 211690, 260075, 260159, 260220 (sample data only).

## How it works
1. Student enters their Student ID (must be in the school records and Enrolled), or continues as a Guest.
2. Chooses Dine-in or Take-out, picks items, places the order and gets an order number.
3. Pays at the counter. Staff search the order number and press Enter to mark it paid.
4. Kitchen marks it Ready; the number shows on the TV screen; staff mark it Completed.

Unpaid orders are cancelled automatically (stock returned): students after 30 min, guests after 10 min.
Up to 10 different guests (by name) can have an unpaid order at the same time, one unpaid order each. There is no item limit per guest order.
Change these at the top of `server/server.js`. Start with `GUEST_ORDERS=off` to turn guests off.

Data is stored in `storage/campus-bites.db` (not committed to git).
