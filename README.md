# ⚡ URL Shortener - Link Management & Analytics

<div align="center">

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![MongoDB](https://img.shields.io/badge/MongoDB-13AA52?style=for-the-badge&logo=mongodb&logoColor=white)](https://mongodb.com)

**Turn long URLs into shareable short links.** Built with full-stack tech for speed and reliability.

[🌐 Try it](https://url-shortener-demo.vercel.app) • [Setup](#installation) • [Features](#features)

</div>

---

## ✨ Features

✅ **Instant URL Shortening** - Convert long URLs to short, shareable links  
✅ **Click Analytics** - Track clicks, views, and referrer sources  
✅ **Custom Aliases** - Create branded short URLs  
✅ **QR Code Generation** - Auto-generated QR codes for links  
✅ **Real-time Dashboard** - Monitor link performance  
✅ **Expiring Links** - Set link expiration dates  
✅ **Link Management** - Edit, delete, and organize links  
✅ **API Ready** - RESTful API for developers  

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/townhall9rushid-gif/url-shortener-app.git
cd url-shortener-app

# Backend
cd backend
npm install
cp .env.example .env
npm run dev

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

---

## 🛠 Tech Stack

**Frontend:**
- React + Vite
- Tailwind CSS
- Chart.js for analytics
- QRCode.react

**Backend:**
- Node.js + Express
- MongoDB (Mongoose)
- JWT Authentication
- Shortid library

**Deploy:**
- Vercel (Frontend)
- Heroku/Railway (Backend)

---

## 🏗 How It Works

1. **Paste URL** - Enter your long URL in the input field
2. **Shorten** - Click to generate a short code
3. **Copy** - Copy the shortened URL or get QR code
4. **Share** - Share the short link anywhere
5. **Track** - View analytics on your dashboard

---

## 📋 Project Structure

```
url-shortener-app/
├── backend/
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   └── middleware/
├── frontend/
│   ├── src/
│   ├── components/
│   └── pages/
└── README.md
```

---

## 🔑 API Endpoints

```bash
# Create short URL
POST /api/shorten
Body: { originalUrl: "https://example.com/long-url" }

# Get analytics
GET /api/links/:id/analytics

# Delete link
DELETE /api/links/:id
```

---

## 🚢 Deploy to Vercel

```bash
vercel --prod
```

---

## 📖 Learn More

- [Express Guide](https://expressjs.com)
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- [React Docs](https://react.dev)
- [Vercel Deployment](https://vercel.com/docs)

---

## 📝 License

MIT License - Use freely!

---

<div align="center">

**Built with ❤️ by [Ritvik](https://github.com/townhall9rushid-gif)**

</div>
