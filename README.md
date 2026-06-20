# Bantu POS — Point-of-Sale System

A complete Point-of-Sale (POS) system built with **Bantu v1.2.2**,
**vanilla HTML/CSS/JavaScript**, and **PostgreSQL**.

No frameworks. No build step. No `npm install`. Just `bantu run server.b`
and you're open for business.

![Stack](https://img.shields.io/badge/stack-Bantu%20%2B%20PostgreSQL%20%2B%20vanilla%20JS-blue)
![Version](https://img.shields.io/badge/version-1.2.2-green)
![License](https://img.shields.io/badge/license-MIT-purple)

---

## What is this?

This is a real, working point-of-sale system — the kind a small shop,
cafe, or kiosk would use to ring up sales. It demonstrates that
[Bantu](https://github.com/AsseySilivestir/Bantu) is production-capable,
not a toy language:

- A **4-page web UI** (Checkout, Products, Sales, Dashboard)
- An **11-route HTTP API** serving JSON
- A **PostgreSQL data layer** with 4 tables, foreign keys, and 20 seeded
  products across 7 categories
- **Server-side checkout** that computes totals, VAT per line, decrements
  stock, and produces a printable receipt
- **4 payment methods**: cash (with change calculation), card, M-Pesa,
  mobile money
- A **dashboard** with today/week/month metrics and a 7-day sales chart
- A **barcode scanner** using the browser's native `BarcodeDetector` API
  (with manual fallback)
- **Mobile-responsive** CSS — works on a phone, tablet, or laptop
- **Currency configurable** (TZS default; USD/KES/UGX supported)

## Stack

| Layer       | Technology                                              |
| ----------- | ------------------------------------------------------- |
| Language    | [Bantu v1.2.2](https://github.com/AsseySilivestir/Bantu) |
| Backend     | Bantu built-in HTTP server (`sua.server.*`)             |
| Database    | PostgreSQL 12+ (real libpq OR stub mode)                |
| Frontend    | Vanilla HTML5, CSS3, JavaScript ES2020+                 |
| Build tools | None. Zip and ship.                                     |

## Quick start

### 1. Get the Bantu binary

You need the `bantu` interpreter on your PATH. Grab it from the
[Bantu v1.2.2 release](https://github.com/AsseySilivestir/Bantu/releases/tag/v1.2.2):

- **Linux x86-64**: `Bantu-v1.2.2-linux-x64.zip`
- **Windows x86-64**: `Bantu-v1.2.2-windows-x64.zip`
- **macOS**: build from source (see release notes)
- **All-in-one zip (POS + Linux bantu)**: `Bantu-POS-v1.2.2.zip`

Or, if you'd rather not leave this repo: clone
[Bantu](https://github.com/AsseySilivestir/Bantu), then build with a C++17
compiler:

```bash
cd Bantu/bantu-src
g++ -std=c++17 -O2 -o bantu compiler/src/*.cpp -lcurl -lsqlite3 -lpthread
```

### 2. Run the POS

```bash
git clone https://github.com/AsseySilivestir/pos.git
cd pos
bantu run server.b
```

Open <http://localhost:4000> in your browser. The checkout page will
load, the product grid will populate, and you can ring up a sale.

By default the system runs in **stub mode**: the data layer returns
simulated data so you can explore the UI without setting up PostgreSQL.

### 3. (Optional) Connect real PostgreSQL

For real persistence:

```bash
# Install PostgreSQL if you don't have it
createdb bantu_pos
psql bantu_pos -f schema.sql        # creates 4 tables + 20 sample products

# Tell Bantu where to find it
export DATABASE_URL="postgresql://user:pass@localhost:5432/bantu_pos"

# Rebuild bantu with PostgreSQL support
cd /path/to/Bantu/bantu-src
g++ -std=c++17 -O2 -DBANTU_POSTGRES=ON -DHAS_LIBPQ \
    -o bantu compiler/src/*.cpp -lcurl -lsqlite3 -lpq -lpthread

# Start the POS — now backed by real PostgreSQL
bantu run server.b
```

## Project layout

```
pos/
├── README.md            ← you are here
├── POS.md               ← detailed feature & API reference
├── bantu.json           ← project config
├── server.b             ← HTTP server entry point (port 4000)
├── routes.b             ← 11 API route handlers
├── db.b                 ← PostgreSQL data layer
├── schema.sql           ← 4 tables + 20 sample products
├── .gitignore
└── public/              ← frontend (served as static files)
    ├── index.html       ← Checkout page (/)
    ├── products.html    ← Product management (/products.html)
    ├── sales.html       ← Sales history (/sales.html)
    ├── dashboard.html   ← Dashboard (/dashboard.html)
    ├── css/
    │   └── style.css    ← All styling (Dracula-inspired palette)
    └── js/
        ├── app.js       ← Shared helpers (API client, currency, etc.)
        ├── pos.js       ← Checkout page logic
        ├── products.js  ← Products page logic
        ├── sales.js     ← Sales page logic
        └── dashboard.js ← Dashboard page logic
```

## API reference

| Method | Endpoint                       | Description                          |
| ------ | ------------------------------ | ------------------------------------ |
| GET    | `/api/health`                  | Service health check                 |
| GET    | `/api/products?q=`             | List/search products                 |
| GET    | `/api/products/:id`            | Get one product                      |
| GET    | `/api/products/lookup/:code`   | Lookup by barcode or SKU             |
| POST   | `/api/products`                | Create product                       |
| PUT    | `/api/products/:id`            | Update product                       |
| DELETE | `/api/products/:id`            | Soft-delete product                  |
| GET    | `/api/sales?limit=`            | List recent sales                    |
| GET    | `/api/sales/:id`               | Get one sale (with line items)       |
| POST   | `/api/checkout`                | Create a sale (computes totals, etc.)|
| GET    | `/api/dashboard`               | Dashboard metrics + 7-day chart      |

See `POS.md` for full request/response schemas.

## Keyboard shortcuts (Checkout page)

| Key   | Action                |
| ----- | --------------------- |
| `F2`  | Focus search box      |
| `F9`  | Open checkout modal   |
| `Esc` | Close any modal       |

## Why Bantu?

Bantu is a small, fast, embeddable programming language with a built-in
HTTP server, PostgreSQL/MySQL drivers, WebRTC relay, and a single-file
statically-linked binary. It's designed for building web backends
without the overhead of Node.js or the GIL of Python.

This POS system is a proof-of-concept that Bantu can power a real
application end-to-end: HTTP routing, JSON serialization, SQL queries,
template rendering, and static file serving — all from a 660 KB binary.

## License

MIT — same as Bantu itself.

## Related

- [Bantu language & compiler](https://github.com/AsseySilivestir/Bantu)
- [Bantu v1.2.2 release](https://github.com/AsseySilivestir/Bantu/releases/tag/v1.2.2)
- [Bantu documentation (PDF)](https://github.com/AsseySilivestir/Bantu/releases/download/v1.2.2/Bantu-Programming-Language-v1.2.2.pdf)
