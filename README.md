<div align="center">

# ⚡ ZapSpot

### Discover. Navigate. Charge.

A full-stack EV charging discovery and booking platform that helps drivers find charging stations, compare routes, reserve charging slots, and manage payments — while giving station owners tools to monitor chargers and bookings.

<p>
  <a href="https://zapspot.vercel.app/"><strong>🌐 Live Application</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/ajinkya-nit/zapspot"><strong>📦 Repository</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Frontend-React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Build-Vite_5-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Backend-Express_4-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>
<p>
  <img src="https://img.shields.io/badge/Maps-Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Payments-Razorpay-0C2451?style=flat-square" alt="Razorpay" />
  <img src="https://img.shields.io/badge/Routing-TomTom-DF1B12?style=flat-square" alt="TomTom" />
  <img src="https://img.shields.io/badge/Authentication-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

<br />

**An EV charging companion — from station discovery to the final bill.**

</div>

---

## ✨ What is ZapSpot?

Finding a compatible EV charger, planning a route, checking availability, and understanding the cost of a charging session can involve several disconnected services.

**ZapSpot brings these steps into one application.** Drivers can explore charging stations on an interactive map, narrow results using charger and vehicle preferences, compare driving routes, reserve a slot, and complete payment. Station owners can manage charger status and review booking and revenue information.

## 🚀 Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🗺️ Station Discovery</h3>
      - Interactive map powered by Leaflet and React Leaflet<br />
      - Search stations around a geographic location<br />
      - Filter by connector, vehicle type, and charging speed<br />
      - View station details, amenities, operating hours, and charger information
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Route Planning</h3>
      - TomTom Routing API integration through the backend<br />
      - Compare fastest and shortest routes<br />
      - Traffic-aware travel time and delay information<br />
      - Turn-by-turn instructions and toll-road sections
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📅 Booking & Payments</h3>
      - Reserve a station charger for a selected date and time slot<br />
      - Create Razorpay payment orders on the server<br />
      - Verify payment signatures before persisting a paid booking<br />
      - View booking history and cancel eligible upcoming bookings
    </td>
    <td width="50%" valign="top">
      <h3>📈 Dynamic Pricing & Billing</h3>
      - Calculate a booking deposit using charger and vehicle details<br />
      - Apply occupancy, demand, time, calendar, weather, and event factors<br />
      - Generate a final session bill using energy consumed and idle fees<br />
      - Include GST in the final bill breakdown
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏢 Station Owner Tools</h3>
      - Owner dashboard with station and booking summaries<br />
      - Revenue and booking analytics<br />
      - Monitor active and faulty chargers<br />
      - Update individual charger availability and status
    </td>
    <td width="50%" valign="top">
      <h3>🔐 Accounts & Reviews</h3>
      - User registration and login<br />
      - JWT-protected API requests<br />
      - Password hashing with bcrypt<br />
      - Station reviews and ratings
    </td>
  </tr>
</table>

---

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite 5, React Router |
| Maps & Visualization | Leaflet, React Leaflet, Recharts |
| UI Utilities | Lucide React, jsPDF, QRCode |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| Payments | Razorpay Orders API and signature verification |
| Routing | TomTom Routing API |
| Weather | WeatherAPI |
| Scheduled Jobs | node-cron |

---

## 🏗️ System Architecture

ZapSpot uses a React client that communicates with an Express REST API. The backend handles authentication, database operations, bookings, billing, and integrations with external providers.

```mermaid
flowchart TB
    U[Driver / Station Owner]
    FE[React + Vite Client]
    API[Express REST API]
    AUTH[JWT Authentication]
    DB[(MongoDB Atlas / MongoDB)]
    MAP[TomTom Routing API]
    WEATHER[WeatherAPI]
    PAY[Razorpay API]
    CRON[Scheduled Demand Recalculation]

    U --> FE
    FE -->|HTTP requests + Bearer token| API
    API --> AUTH
    API <--> DB
    API -->|Route requests| MAP
    API -->|Weather lookup| WEATHER
    API -->|Create payment order| PAY
    API -->|Verify payment signature| API
    CRON -->|Update station demand scores| DB
```

### Core request flows

**Station discovery**

```mermaid
sequenceDiagram
    autonumber
    participant Driver
    participant Client as React Client
    participant API as Express API
    participant DB as MongoDB

    Driver->>Client: Choose location and filters
    Client->>API: GET /api/stations?lat=...&lng=...
    API->>DB: Geospatial query + filters
    DB-->>API: Matching stations
    API-->>Client: Station details and coordinates
    Client-->>Driver: Render stations on map
```

**Booking and payment**

```mermaid
sequenceDiagram
    autonumber
    participant Driver
    participant Client as React Client
    participant API as Express API
    participant Razorpay
    participant DB as MongoDB

    Driver->>Client: Select station, charger and slot
    Client->>API: Request deposit quote
    API->>DB: Load station and pricing factors
    API-->>Client: Quote and pricing breakdown
    Client->>API: Create Razorpay order
    API->>Razorpay: Create order using server credentials
    Razorpay-->>API: Order details
    API-->>Client: Order details
    Client->>Razorpay: Complete checkout
    Razorpay-->>Client: Payment identifiers and signature
    Client->>API: Submit payment details for verification
    API->>API: Verify HMAC-SHA256 signature
    alt Signature valid
        API->>DB: Create booking
        DB-->>API: Saved booking
        API-->>Client: Booking confirmation
    else Signature invalid
        API-->>Client: Reject verification
    end
```

---

## 💡 How Dynamic Pricing Works

The billing service calculates a deposit quote using a base station rate and a set of pricing factors. The response includes the effective rate, surge multiplier, and a breakdown explaining the contributing factors.

| Pricing factor | How it is considered |
|---|---|
| Charger power | Applies a premium to chargers above the configured power threshold |
| Station occupancy | Higher occupancy can increase the multiplier |
| Time of day | Applies configured off-peak, solar-hour, and evening-peak adjustments |
| Day / public holiday | Applies a weekend or holiday multiplier |
| Weather | Uses WeatherAPI conditions when an API key is configured |
| Local events | Considers configured events near the station and their surge multiplier |
| Rolling demand | Uses a station demand score recalculated by a nightly scheduled job |

The surge components are combined and bounded by a configured floor and ceiling. The resulting rate is used to calculate the booking deposit.

At session completion, the billing service calculates:

```text
Energy subtotal = Units consumed × Effective rate
GST             = Energy subtotal × 18%
Total bill      = Energy subtotal + GST + Idle fees
Amount due      = Total bill − Deposit already paid
```

> **Note:** This is the application's implemented pricing model. Actual electricity tariffs, tax treatment, charging-network availability, and idle-fee policies depend on the operator and applicable local rules.

---

## 📁 Repository Structure

```text
zapspot/
│
├── client/                     # React + Vite frontend
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Application pages and views
│   │   ├── services/           # API client
│   │   └── ...
│   ├── package.json
│   └── vite.config.js
│
├── server/                     # Express backend
│   ├── middleware/             # JWT authentication middleware
│   ├── models/                 # Mongoose models
│   ├── routes/                 # Auth, stations, bookings, billing, etc.
│   ├── seed/                   # Demo database seeding
│   ├── services/               # Billing and scheduled job logic
│   ├── package.json
│   └── server.js
│
├── razorpay-logic/             # Payment verification / simulation utilities
│
└── README.md
```

---

## ⚙️ Getting Started

Follow these steps to run ZapSpot locally.

### Prerequisites

- Node.js **18 or later**
- npm
- MongoDB local instance or MongoDB Atlas database
- API credentials for the integrations you want to use (TomTom, Razorpay, and optionally WeatherAPI)

### 1. Clone the repository

```bash
git clone https://github.com/ajinkya-nit/zapspot.git
cd zapspot
```

### 2. Configure the backend

```bash
cd server
npm install
```

Create a `.env` file inside the `server/` directory:

```env
# Server
PORT=5000
CLIENT_URL=http://localhost:5173

# Database and authentication
MONGODB_URI=mongodb://127.0.0.1:27017/zapspot
JWT_SECRET=replace_with_a_long_random_secret

# TomTom routing
TOMTOM_API_KEY=your_tomtom_api_key

# Razorpay payments
RZP_KEY_ID=rzp_test_your_key_id
RZP_KEY_SECRET=your_razorpay_test_secret

# Weather-based pricing (optional)
WEATHER_API_KEY=your_weatherapi_key
```

**Environment variable notes**

| Variable | Required for | Notes |
|---|---|---|
| `MONGODB_URI` | Database-backed features | MongoDB connection string |
| `JWT_SECRET` | Authentication | Use a long, private random value |
| `PORT` | Server | Optional; defaults to `5000` |
| `CLIENT_URL` | Cross-origin deployment | Frontend origin allowed by the backend CORS configuration |
| `TOMTOM_API_KEY` | Route planning | Keep the key on the backend |
| `RZP_KEY_ID` | Payment order creation | Use Razorpay test credentials during development |
| `RZP_KEY_SECRET` | Payment order creation and verification | Never expose this value to the frontend |
| `WEATHER_API_KEY` | Weather-based pricing factor | Optional; pricing uses a neutral weather multiplier if unavailable |

Start the backend:

```bash
npm run dev
```

The API starts at `http://localhost:5000` by default. You can check it at:

```text
http://localhost:5000/api/health
```

### 3. Configure and start the frontend

Open a second terminal from the repository root:

```bash
cd client
npm install
npm run dev
```

Open the Vite URL printed in the terminal (usually `http://localhost:5173`). The Vite development server proxies `/api` requests to `http://localhost:5000`.

The frontend API client defaults to `/api`. For a separately hosted backend, set `VITE_API_URL` in `client/.env` to the backend API base URL, including the `/api` path, for example:

```env
VITE_API_URL=https://your-backend-domain.com/api
```

### 4. (Optional) Seed demo data

To load the sample owner, user, and charging stations, run this from the `server/` directory:

```bash
npm run seed
```

The seed script creates demo users and sample stations. It also **deletes existing users and stations** in the MongoDB database specified by `MONGODB_URI` before inserting the sample records. Use this command only with a disposable development database — never point it at production data.

Demo accounts after seeding:

| Role | Email | Password |
|---|---|---|
| Station owner | `owner@zapspot.in` | `owner123` |
| Driver | `harpreet@email.com` | `user123` |

These credentials are for local demonstration only. Do not use them in a deployed environment.

---

## 📜 Available Scripts

### Frontend (`client/`)

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production frontend bundle |
| `npm run preview` | Preview the production build locally |

### Backend (`server/`)

| Command | Description |
|---|---|
| `npm run dev` | Start the API with Node's watch mode |
| `npm start` | Start the API server |
| `npm run seed` | Reset and populate users and stations with demo data |

### Razorpay utilities (`razorpay-logic/`)

| Command | Description |
|---|---|
| `npm run check` | Run the Razorpay verification utility |
| `npm run simulate` | Run the payment simulation utility |
| `npm run serve` | Start the payment demo server |

---

## 🔌 API Reference

All backend endpoints are prefixed with `/api`. Protected endpoints require a bearer token:

```http
Authorization: Bearer <jwt_token>
```

### Health & Authentication

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/health` | API health check | No |
| `POST` | `/auth/register` | Register a user | No |
| `POST` | `/auth/login` | Authenticate and receive a JWT | No |
| `GET` | `/auth/me` | Get the authenticated user's profile | Yes |

### Stations

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/stations` | List stations; supports charger, vehicle, speed, and location filters | No |
| `GET` | `/stations/:id` | Get station details | No |
| `POST` | `/stations` | Create a station for the authenticated user | Yes |
| `PATCH` | `/stations/:id` | Update an owned station | Yes |

Location search accepts `lat`, `lng`, and optional `radius` (in kilometres). The backend uses a MongoDB geospatial query when coordinates are supplied. Additional filters include `chargerType`, `vehicleType`, and `speed`.

### Bookings & Payments

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/bookings` | Create a booking | Yes |
| `GET` | `/bookings/my` | List the current user's bookings | Yes |
| `PATCH` | `/bookings/:id/cancel` | Cancel an eligible upcoming booking | Yes |
| `GET` | `/bookings/station/:stationId` | Get bookings for a station | Yes |
| `POST` | `/bookings/razorpay/order` | Create a Razorpay order | Yes |
| `POST` | `/bookings/razorpay/verify` | Verify payment and create the booking | Yes |

### Billing & Routing

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/billing/quote` | Calculate a deposit quote and pricing breakdown | Yes |
| `POST` | `/billing/session/end` | Calculate the final charging-session bill | Yes |
| `POST` | `/route` | Request a TomTom route between two coordinates | No |

Example route request:

```json
{
  "origin": [31.6200, 74.8765],
  "destination": [31.6367, 74.8591],
  "routeType": "fastest"
}
```

`routeType` accepts `fastest` or `shortest`. The response includes route geometry, distance, travel time, traffic delays, turn-by-turn instructions, and toll sections.

### Owner & Reviews

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/owner/dashboard` | Get owner dashboard summary | Yes |
| `GET` | `/owner/analytics` | Get booking analytics | Yes |
| `PATCH` | `/owner/station/:stationId/charger/:chargerId` | Update a charger status | Yes |
| `GET` | `/reviews/station/:stationId` | List reviews for a station | No |
| `POST` | `/reviews` | Add a station review | Yes |

---

## 🔒 Security & Configuration

- Passwords are hashed with `bcryptjs` before being stored.
- Protected API routes validate JWTs using backend middleware.
- Razorpay credentials remain on the server; payment signatures are checked server-side with HMAC-SHA256 before the verified booking is saved.
- TomTom requests are proxied through the backend so the routing API key is not required in the browser.
- Configure CORS using `CLIENT_URL` when deploying the frontend and backend on separate origins.
- Keep `.env` files and all private API credentials out of version control.

---

## 🧪 Demo Data & Integration Notes

- The seed script supplies sample station records and demo accounts for local exploration.
- Weather-based pricing is optional and falls back to a neutral weather multiplier when the WeatherAPI key is not configured or the lookup fails.
- Route planning requires a valid TomTom API key.
- Razorpay order creation and payment verification require valid Razorpay credentials. Use test-mode credentials while developing.
- Station records and charger availability are managed by this application. A connection to physical charging equipment or a live charge-point operator (CPO) network requires a separate hardware/network integration.

---

## 🛣️ Possible Next Steps

- Integrate live charger status through a charging-network or OCPP-compatible provider.
- Add stronger reservation conflict checks for simultaneous booking attempts.
- Expand station-owner permissions and validation around station and booking management.
- Add automated API and payment-flow tests.
- Introduce booking notifications and richer charging-session history.

---

## 🤝 Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch and open a pull request.

For larger changes, open an issue first to discuss the proposed approach.

---

## 🙌 Project Provenance

This repository is a fork of [harsukhsingh887-wq/zapspot](https://github.com/harsukhsingh887-wq/zapspot). Please retain the upstream attribution and review the commit history when distinguishing original work from changes made in this fork.

---

## 📄 License

No license is currently specified in this repository. Add a `LICENSE` file before distributing or reusing the project under open-source terms.

---

<div align="center">

### ⚡ Find a spot. Plan the drive. Power the journey.

Built to make EV charging discovery and booking simpler.

[Live Application](https://zapspot.vercel.app/) · [GitHub Repository](https://github.com/ajinkya-nit/zapspot)

</div>
