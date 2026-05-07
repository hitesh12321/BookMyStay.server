# Book My Stay 🏨

Book My Stay is a full-stack stay booking platform where users can explore listings, book stays, and manage their profiles. Hosts can create and manage property listings easily.

---

## 🚀 Live Demo

🌐 Vercel Deployment:  
https://book-my-stay-six.vercel.app/

---

## ✨ Features

- User Authentication using JWT
- User Profile Management
- Create & Manage Listings
- Booking System
- Host & User Roles
- Protected Routes
- MongoDB Database Integration
- REST API Backend
- Vercel Deployment

---

## 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs
- Vercel

---

## 📂 Project Structure

```bash
├── models
│   ├── User.js
│   ├── Profile.js
│   ├── Listing.js
│   └── Booking.js
│
├── routes
│   ├── auth.js
│   ├── profile.js
│   ├── listing.js
│   └── bookings.js
│
├── middleware
│   └── auth.js
│
├── server.js
├── vercel.json
└── package.json
```

---

## ⚙️ Installation

```bash
git clone <your-repo-link>

cd project-folder

npm install
```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory:

```env
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
```

---

## ▶️ Run Locally

```bash
npm run dev
```

Server runs on:

```bash
http://localhost:5000
```

---

## 📦 API Routes

### Auth Routes

- `POST /api/auth/register`
- `POST /api/auth/login`

### Profile Routes

- `GET /api/profile`
- `PUT /api/profile`

### Listings Routes

- `GET /api/listings`
- `POST /api/listings`

### Booking Routes

- `POST /api/bookings`
- `GET /api/bookings/my-bookings`

---

## ☁️ Deployment

Configured for Vercel deployment using `vercel.json`.

Live URL:  
https://book-my-stay-six.vercel.app/

---

## 📜 Available Scripts

```bash
npm start
npm run dev
```

---

## 👨‍💻 Developer

Developed by **Hitesh Saini** 🚀

---