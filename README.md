# 📚 Nova Bookshop

An online bookstore with a customer storefront and an admin panel, built with Angular 18, NgRx and Tailwind CSS.

> **Status:** Frontend complete, running on a mock backend (json-server).
> **Next:** Rebuilding the backend with ASP.NET Core Web API + SQL Server. See the [Roadmap](#-roadmap).

---

## ✨ Features

### Customer storefront
- Browse books with category filters, title/author search, sorting and pagination
- Product details with image gallery, hover zoom and similar books
- Cart and wishlist with quantity limits based on stock
- Checkout with saved addresses (add, edit, delete, default) and payment method choice (COD, Card, UPI)
- Order history with a tracking stepper (Placed → Processing → Shipped → Delivered)
- Cancel an order with a reason while it is still Placed or Processing
- Sign up with email OTP verification, login, and a forgot-password flow
- Profile page with saved addresses and a cropped profile photo
- Guest "pending action": add to cart or wishlist while logged out, sign in, and the action completes automatically

### Admin panel
- Dashboard with revenue, orders, products and users, plus low-stock and pending-order alerts
- Four Chart.js charts: revenue (last 7 days), order status, sales by category, payment methods
- Product management (add, edit, delete) with validation
- Order management: search, filter, forward-only status workflow, cancel with a required reason
- User management: activate or deactivate accounts and view each user's orders and total spent
- Role-based access: admins sign in through the same login page and are redirected to `/admin`

---

## 🛠 Tech Stack

| Area | Technology |
|---|---|
| Framework | Angular 18 (standalone components, built-in control flow `@if` / `@for`) |
| State management | NgRx Store + Effects |
| Styling | Tailwind CSS |
| Forms | Reactive Forms with custom validators |
| Charts | Chart.js |
| Email OTP | EmailJS (`@emailjs/browser`) |
| Mock backend | json-server (`db.json`) |
| Storage | localStorage (session, cart, wishlist) |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18 or later
- Angular CLI: `npm install -g @angular/cli`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Fathimathulmufeeda/bookwebsite.git
cd bookwebsite

# 2. Install dependencies
npm install

# 3. Start the mock API (port 3000)
npx json-server@0.17.4 --watch db.json --port 3000

# 4. In a second terminal, start the app
ng serve
```

Open **http://localhost:4200**.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Customer | `fathi@gmail.com` | `Fathi@12` |
| Admin | `admin@gmail.com` | `admin@123` |
> These are demo accounts for local use only. Log in as the admin on the same login page and you will be redirected to `/admin`.

### EmailJS setup (optional)

Sign-up uses EmailJS to send the OTP. To enable it, create a free EmailJS account and add your own service ID, template ID and public key where the OTP email is sent in the auth service. Without it, the registration OTP email will not be delivered.

---

## 📁 Project Structure

```
src/app/
├── core/
│   ├── Models/        Product, User, Order, CartItem, SavedAddress
│   ├── services/      auth, product, order, address, cart, wishlist
│   └── guards/        auth.guard, admin.guard
├── shared/
│   ├── components/    header, footer, toast, confirm-dialog, pagination, image-cropper
│   ├── services/      toast, confirm-dialog (signal based)
│   ├── validators/    custom validators (name, password, phone, pincode)
│   └── utils/         category.util (normalizeCategory)
├── store/             NgRx slices: cart, wishlist, product, orders
├── feature/
│   ├── auth/          login/register, forgot-password, verify-otp
│   ├── home/ books/ product-details/
│   ├── cart/ wishlist/ checkout/ order-history/ order-success/ profile/
│   └── admin/         layout, dashboard, product, orders, users
├── app.routes.ts      lazy-loaded routes + guards
└── app.config.ts      providers, store registration, HttpClient
```

---

## 🧠 Key Design Decisions

- **Standalone components + lazy loading:** every page uses `loadComponent`, so its code downloads only when first visited.
- **NgRx for shared state:** cart, wishlist, products and orders are read by several unrelated components at once (header badge, product cards, cart page). Effects handle localStorage and HTTP calls, and memoized selectors derive the cart count and total.
- **Local state stays local:** form values, modal flags, toasts and dialogs do not go into the store. Books filters live in the URL query string so a filtered view can be shared.
- **Per-user storage keys:** `cart_<userId>` and `wishlist_<userId>` stop two accounts on one browser from sharing data.
- **Category normalization:** `normalizeCategory` makes "Self Help", "Self-Help" and "self help" match everywhere.

---

## ⚠️ Known Limitations

This version uses a mock backend, so some rules only exist in the UI:

- Passwords are stored in plain text in `db.json`, and login is checked in the browser
- Route guards control only what the UI shows; there is no server-side authorization
- The OTP is generated and checked in the browser
- Stock is checked on the client, so two buyers could race for the last copy
- Cancelling an order does not restore stock
- Order status rules are enforced in the UI, not on the server
- A deactivated user is blocked only at the next login
- The cart stores the full product object, so price changes appear only after the item is re-added

---

## 🗺 Roadmap

- [x] Customer storefront and admin panel (Angular)
- [x] NgRx state management
- [ ] ASP.NET Core Web API with SQL Server and Entity Framework Core
- [ ] Hashed passwords and JWT authentication
- [ ] Role-based authorization (`[Authorize(Roles = "Admin")]`)
- [ ] Server-side OTP, order validation and status rules
- [ ] Database transactions for stock, with stock restored on cancellation
- [ ] Cart stored on the server per user
- [ ] Shared product-card component, OnPush / signals, unit tests
- [ ] Deployment (API, database and frontend)

---

## 👩‍💻 Author

**Fathimathul Mufeeda**
BCA graduate and aspiring .NET developer, based in Kannur, Kerala

- LinkedIn: https://www.linkedin.com/in/fathimathul-mufeeda-a929b4363/
- GitHub: https://github.com/Fathimathulmufeeda

---

⭐ If you find this project useful, feel free to star the repo. Feedback on the code structure is very welcome.
