<div align="center">

# 🏞️ Land Auction Platform

**A full-stack, real-time marketplace for buying and selling land in India through transparent online auctions.**

Live bidding · AI price estimates · document trust scores · group bidding · location alerts

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-realtime-010101?logo=socketdotio&logoColor=white)
![Groq](https://img.shields.io/badge/AI-Llama%203.3%2070B%20on%20Groq-F55036)

</div>

---

## 💡 Why

Buying land in India usually means brokers, unclear prices and paperwork you can't easily check. This platform puts the whole process online:

- **Sellers** list land with documents and get an AI price estimate.
- **Admins** check the documents and approve listings.
- **Buyers** bid live and can see how well-documented a plot is before bidding.

## ✨ Features

| Feature | What it does |
|---|---|
| ⚡ **Real-time bidding** | Bids reach every viewer instantly through Socket.IO auction rooms. Each bid is checked on the server (auction is live, bid is above the current price). Reserve-price alerts fire the moment the reserve is met. |
| 🤖 **AI land valuation** | Llama 3.3 70B on Groq estimates a fair price range and price per unit, with a confidence level, positive and negative factors, and the market trend. It uses location, area, land type, facing, road access, water and electricity. |
| 🛡️ **Document trust score** | Sellers upload Patta, Encumbrance Certificate, Survey Record and Sale Deed. Each document type adds to a 0–100 trust score shown to buyers, and admins verify documents one by one. |
| 🤝 **Consortium (group) bidding** | 2–10 buyers can pool money to bid together on a plot. Each member's ownership percentage is worked out automatically, and the group can bid once its target amount is raised. |
| 📍 **Nearby buyer alerts** | When a new plot is listed, buyers within **50 km** get an email alert (distance calculated with the Haversine formula). |
| 🔊 **Voice announcements** | Optional spoken bid updates during live auctions using the Web Speech API, with an Indian English voice where available. |
| 🔐 **Secure auth** | Register and log in with email OTP verification, password reset by OTP, bcrypt password hashing, and JWT stored in a server-side session kept in MongoDB. |
| 💳 **Payments and ownership transfer** | The seller pays a listing fee and the winner pays by UPI, both confirmed with the transaction ID (UTR). An admin verifies the payment and transfers ownership, and both sides are notified by email. |
| 🧑‍💼 **Role-based dashboards** | Separate views for buyers, sellers and admins. The admin dashboard covers approvals, users, roles and stats. |
| ⏱️ **Automatic auction lifecycle** | A scheduler moves auctions from `upcoming` to `live` to `ended` based on their start and end times. |

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Client["Next.js 16 client (React 19 + Tailwind)"]
        UI[Pages: auctions · dashboard · seller · admin]
        WS[socket.io-client]
        V[Voice announcer]
    end

    subgraph Server["Express 5 API"]
        R[REST routes<br/>auth · lands · auctions · consortiums · payments · admin]
        IO[Socket.IO auction rooms]
        S[Auction status scheduler]
    end

    DB[(MongoDB)]
    G[Groq · Llama 3.3 70B]
    E[Resend email]

    UI -->|axios + session cookie| R
    WS <-->|newBid · paymentReceived| IO
    R --> DB
    S --> DB
    R --> G
    R --> E
```

### Auction flow

```mermaid
sequenceDiagram
    participant Seller
    participant Admin
    participant Buyer
    participant API
    Seller->>API: List land + documents + listing fee UTR
    API-->>Seller: AI valuation + trust score
    Admin->>API: Verify documents, approve listing
    API->>Buyer: Email alert (if within 50 km)
    Buyer->>API: Place bid (alone or with a consortium)
    API-->>Buyer: newBid broadcast to everyone in the room
    API->>API: Auction ends at endTime
    Buyer->>API: Submit payment UTR
    Admin->>API: Confirm payment
    API-->>Buyer: Ownership transferred (email to buyer and seller)
```

## 🗂️ Project structure

```
Land-auction/
├── server.js                 # Express app, sessions, routes, auction scheduler
├── src/
│   ├── config/               # MongoDB, Passport, Socket.IO
│   ├── models/               # User, Land, Auction, Bid, Consortium
│   ├── controllers/          # auth, land, auction, bid, consortium, payment, admin
│   ├── routes/               # REST endpoints under /api/*
│   ├── services/             # valuation (Groq), email (Resend), auction, bid
│   ├── middleware/           # auth guards (protect / adminOnly / sellerOnly), uploads, errors
│   └── utils/                # Haversine distance, validators
└── client/                   # Next.js app (TypeScript)
    ├── app/                  # auctions, auctions/[id], payment, dashboard, seller, admin, auth pages
    ├── components/           # TrustScore, ValuationCard, ConsortiumPanel, DocumentUpload, Navbar
    ├── context/              # AuthContext
    └── lib/                  # API client, useAuctionVoice hook
```

## 🔌 API overview

| Area | Base route | Examples |
|---|---|---|
| Auth | `/api/auth` | register, login, verify OTP, resend OTP, forgot or reset password, me, logout |
| Lands | `/api/lands` | create listing, list approved lands, my lands, upload or verify documents |
| Auctions | `/api/auctions` | list, details, create, place bid, update status |
| Consortiums | `/api/consortiums` | create, join, list for auction, place group bid, my consortiums |
| Payments | `/api/payments` | submit UTR, admin confirm ownership, payment status |
| Admin | `/api/admin` | dashboard stats, approve or reject lands, users, change roles |

## 🚀 Getting started

**Prerequisites:** Node.js 18+, MongoDB (local or Atlas), a free [Groq API key](https://console.groq.com) and a [Resend](https://resend.com) API key for email.

```bash
git clone https://github.com/praveen8978-ux/Land-auction.git
cd Land-auction

# 1. Backend
npm install
cp .env.example .env        # then fill in the values below
npm run dev                 # http://localhost:5000

# 2. Frontend (new terminal)
cd client
npm install
npm run dev                 # http://localhost:3000
```

### Environment variables

| Variable | Purpose |
|---|---|
| `PORT` | API port (default `5000`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` / `SESSION_SECRET` | Secrets for signing tokens and sessions |
| `GROQ_API_KEY` | AI land valuation |
| `RESEND_API_KEY` / `EMAIL_FROM` | OTP, alert and payment emails |
| `CLIENT_URL` | Frontend origin allowed by CORS (default `http://localhost:3000`) |

Health check: `GET http://localhost:5000/api/health`

## 🧭 Roadmap

- Payment gateway integration in place of manual UTR checks
- Map view of listings with filters by district and price
- Automated tests and CI
- Deployment with Docker

## 👤 Author

**Praveen Reddy** · B.Tech CSE, VIT-AP
[LinkedIn](https://www.linkedin.com/in/praveen-beeram-2a9276298/) · [GitHub](https://github.com/praveen8978-ux)

> AI valuations are estimates for reference only and are not a substitute for a professional land valuation or a legal check of title documents.
