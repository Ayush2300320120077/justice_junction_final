# ⚖ Justice Junction 24/7

> A full-stack legal services platform — connect clients with verified lawyers, with transparent pricing, virtual consultations, and real-time case tracking.

---

## 🗂 Project Structure

```
justice-junction/
├── public/                   ← Frontend (deployed to Netlify)
│   ├── index.html            ← Homepage
│   ├── css/style.css         ← Shared styles
│   ├── js/api.js             ← Frontend API helper
│   └── pages/
│       ├── login.html        ← Login & Register
│       ├── search.html       ← Search lawyers
│       ├── book.html         ← Book a consultation
│       └── dashboard.html    ← Client & Lawyer dashboard
│
├── netlify/functions/        ← Backend (Netlify Serverless Functions)
│   ├── auth.js               ← Register, Login, Profile
│   ├── lawyers.js            ← Search, List, Review lawyers
│   ├── bookings.js           ← Create & manage bookings
│   └── cases.js              ← Case updates (lawyer posts, client reads)
│
├── models/                   ← MongoDB Mongoose schemas
│   ├── User.js
│   ├── Lawyer.js
│   ├── Booking.js
│   └── CaseUpdate.js
│
├── middleware/
│   ├── db.js                 ← MongoDB connection (cached)
│   └── auth.js               ← JWT auth middleware
│
├── netlify.toml              ← Netlify config (redirects, functions)
├── package.json
└── .env.example              ← Copy to .env and fill in values
```

---

## 🚀 Setup in VS Code

### Step 1 — Install Dependencies

Open this folder in VS Code, then open the terminal:

```bash
npm install
```

### Step 2 — Set Up MongoDB Atlas (Free)

1. Go to https://www.mongodb.com/atlas and create a FREE account
2. Create a **free cluster** (M0 — free tier)
3. Click **Connect** → **Connect your application**
4. Copy the connection string — it looks like:
   ```
   mongodb+srv://yourname:yourpassword@cluster0.xxxxx.mongodb.net/
   ```

### Step 3 — Create Your .env File

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Then open `.env` and fill in:

```env
MONGODB_URI=mongodb+srv://yourname:yourpassword@cluster0.xxxxx.mongodb.net/justicejunction?retryWrites=true&w=majority
JWT_SECRET=justice_junction_secret_key_change_me_2025
NODE_ENV=development
```

### Step 4 — Install Netlify CLI

```bash
npm install -g netlify-cli
```

### Step 5 — Run Locally

```bash
netlify dev
```

Then open: **http://localhost:8888**

---

## 🌐 Deploy to Netlify (Free Hosting)

### Method 1 — Netlify CLI (Recommended)

```bash
# Login to Netlify
netlify login

# Deploy (first time sets up the site)
netlify deploy --prod
```

### Method 2 — GitHub + Netlify (Auto-deploy)

1. Push this project to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Justice Junction 24/7 initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/justice-junction.git
   git push -u origin main
   ```

2. Go to https://app.netlify.com → **Add new site** → **Import from GitHub**
3. Select your repository
4. Set **Publish directory** to: `public`
5. Set **Functions directory** to: `netlify/functions`
6. Click **Deploy site**

### Step 6 — Add Environment Variables on Netlify

1. Go to your Netlify site dashboard
2. Click **Site settings** → **Environment variables**
3. Add these two variables:
   - `MONGODB_URI` = your MongoDB Atlas connection string
   - `JWT_SECRET` = any long random string

---

## 🌱 Seed Demo Lawyers

After deploying, seed the demo lawyer data so the search page works:

Visit this URL in your browser (or use Postman):

```
POST https://your-site.netlify.app/api/lawyers/seed/demo
```

Or run in browser console on your site:
```javascript
fetch('/api/lawyers/seed/demo', { method: 'POST' }).then(r=>r.json()).then(console.log)
```

---

## 🔌 API Endpoints

All endpoints are at `/api/...` which maps to `/.netlify/functions/...`

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register client or lawyer |
| POST | /api/auth/login | Login |
| GET  | /api/auth/me | Get logged-in user |
| GET  | /api/lawyers | Search/list lawyers |
| GET  | /api/lawyers/:id | Get single lawyer |
| POST | /api/lawyers/:id/review | Add review |
| PUT  | /api/lawyers/profile/update | Update lawyer profile |
| POST | /api/bookings | Create booking |
| GET  | /api/bookings/my | Get my bookings |
| PUT  | /api/bookings/:id/status | Update booking status |
| POST | /api/cases | Post case update (lawyer) |
| GET  | /api/cases/booking/:id | Get updates for a booking |
| GET  | /api/cases/my | Get all my case updates |

---

## 👤 User Roles

### Client
- Register/login
- Search lawyers by city, specialization, fee
- Book consultations
- View booking status and meeting links
- Track real-time case updates from lawyer

### Lawyer
- Register with bar registration number
- Profile goes live after admin verification
- View & confirm/complete client bookings
- Post case updates for each client

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, Vanilla JS |
| Backend | Node.js + Express |
| Database | MongoDB Atlas (Mongoose) |
| Auth | JWT (JSON Web Tokens) |
| Hosting | Netlify (frontend + serverless functions) |
| Video Calls | Jit.si (free, no setup needed) |

---

## 📝 Next Steps to Add

- [ ] Payment integration (Razorpay / Stripe)
- [ ] Admin panel to verify lawyers
- [ ] Email notifications (Nodemailer / SendGrid)
- [ ] Document upload (Cloudinary)
- [ ] Real-time chat (Socket.io or Pusher)
- [ ] Mobile app (React Native)

---

## 🆘 Common Issues

**"Cannot connect to MongoDB"**
→ Check your `MONGODB_URI` in `.env`. Make sure your IP is whitelisted in MongoDB Atlas (Network Access → Add IP → Allow from anywhere: `0.0.0.0/0`)

**"Function not found"**
→ Make sure `netlify dev` is running and `netlify.toml` has the correct paths

**"No lawyers showing"**
→ Run the seed endpoint: `POST /api/lawyers/seed/demo`

**"Token expired"**
→ Log out and log back in

---

Built with ❤ for Justice Junction 24/7
