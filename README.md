# 🎬 Movie Magic: Smart Movie Ticket Booking

A full-stack BookMyShow-style app.

## Features
- Movies, genres, search, city selector, mood-based smart picks
- Showtimes across theatres with peak-hour (⚡) pricing
- Seat map with server-side **atomic seat holds** (two people can never book the same seat)
- Live seat updates (map refreshes every 3 s), 5-minute hold timer
- **AI seat picker**: finds the best block of seats for your group size
- Offer codes validated on the server (`MAGIC50`, `FIRST100`, `WEEKEND20`)
- **Razorpay** payments with HMAC signature verification (mock mode if no keys)
- Idempotent payment verification (no double bookings on retries)
- **Real QR tickets** signed with HMAC, so they can't be forged
- **Gate scanner API**: validates a ticket and blocks re-entry
- **Split the bill**: friends pay equal shares
- **Admin dashboard** (key-protected): revenue, occupancy, revenue-by-movie, 7-day forecast, bookings

## Run it (2 minutes)
1. Install Node.js 18 or newer.
2. In this folder:
   ```bash
   npm install
   npm start
   ```
3. Open http://localhost:3000
4. Admin dashboard: click **Admin**, enter `dev-admin-key` (or your `ADMIN_KEY`).

Without Razorpay keys the app runs in **demo mode**: payments are simulated and nothing is charged.

## Enable real Razorpay test payments
1. Create a free account at razorpay.com and switch to **Test Mode**.
2. Copy your Test Key ID and Key Secret.
3. Run with them:
   ```bash
   RAZORPAY_KEY_ID=rzp_test_xxx RAZORPAY_KEY_SECRET=xxx ADMIN_KEY=choose-a-secret npm start
   ```
4. Pay with Razorpay's test card `4111 1111 1111 1111`, any future expiry, any CVV, and OTP `1234` if asked.

## Project layout
```
server.js          Express API: catalogue, seats, holds, orders, payments, tickets, gate, splits, admin
public/index.html  Single-page frontend (no build step)
data.json          Created automatically; stores bookings and orders
```

## API overview
| Method | Path | Purpose |
|---|---|---|
| GET | /api/config | Mode (mock/live), offers |
| GET | /api/movies | Catalogue |
| GET | /api/shows?movieId&date | Showtimes (encoded show IDs) |
| GET | /api/shows/:id/seats | Seat map with free / held / sold status |
| POST | /api/shows/:id/hold | Atomically hold seats for 5 min |
| POST | /api/shows/:id/release | Release your held seats |
| POST | /api/orders | Server computes price, creates Razorpay order |
| POST | /api/payments/verify | Verifies signature, issues ticket + QR |
| GET | /api/bookings/:id | Ticket details |
| POST | /api/gate/check | Entry-gate QR validation (one-time use) |
| POST | /api/splits | Create a split-bill |
| POST | /api/splits/:code/pay | Mark a share as paid |
| GET | /api/admin/stats | Admin metrics (requires `x-admin-key`) |

## Security notes built in
- Prices are calculated on the server. The browser never sends an amount.
- Razorpay payments are verified with HMAC-SHA256 and `timingSafeEqual`.
- Ticket QR codes are HMAC-signed with `TICKET_SECRET`.
- Input validation on seats, show IDs, dates, and group sizes.

## Production checklist (what to say to judges as "next steps")
- Replace `data.json` with PostgreSQL or MongoDB, and move holds into Redis with TTL.
- Add a Razorpay **webhook** (`payment.captured`) as a backup if the browser closes after paying.
- Auto-refund when a seat is sold during payment (the code already marks this spot).
- Real auth (OTP login) and per-user booking history.
- Split bills: create one Razorpay order per share.
- Use HTTPS, rate limiting, and a secret manager for keys.
- Deploy on Render, Railway, or a VPS.
