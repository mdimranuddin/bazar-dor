# 🛒 বাজার দর (BazarDor): Daily Market Price Tracker

> প্রয়োজনীয় পণ্যের দাম এক নজরে। Essential prices at a glance.

![Next.js](https://img.shields.io/badge/Next.js-App_Router-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![DaisyUI](https://img.shields.io/badge/DaisyUI-5A0EF8?style=flat-square&logo=daisyui&logoColor=white)
![BetterAuth](https://img.shields.io/badge/BetterAuth-111827?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

<p align="center">
  <img src="public/bazar-hero.png" alt="BazarDor hero" width="280" />
</p>

## 🌐 Live Links

| | Link |
|---|---|
| 🚀 Live Site | https://bazar-dor-alpha-ten.vercel.app |
| 📦 Repository | https://github.com/mdimranuddin/bazar-dor |

## 🎯 Purpose

BazarDor is a price tracking website for everyday essentials in Bangladesh, such as rice, lentils, vegetables, fish, meat, eggs and spices. It shows which prices rose or fell today, lets you browse by category, and gives signed-in users a market-by-market price comparison. The goal is to make daily market prices clear and easy to check.

## ✨ Key Features

### 🏠 Home Page
- Hero banner with a button that scrolls to the all-products section
- Scrolling price ticker with emoji, price per unit and a ▲/▼ change
- Top 6 products whose prices rose and top 6 whose prices fell today
- Responsive grid of all products with Bengali-digit prices

### 🗂️ Categories and Sorting
- Category links with an active highlight
- Category page with title, icon and a skeleton loader while loading
- Sort by default, price low to high, or price high to low, using real numbers, not Bengali text
- Friendly empty state with a button back to the home page

### 🔐 Authentication
- Sign up and sign in with name, email and password
- Google and GitHub social login
- Toast messages for success, errors, sign out and protected-route redirects
- Same-email accounts are linked automatically for trusted social providers

### 🛡️ Product Details (Protected)
- Only logged-in users can open it, others are redirected to sign in
- Minimum, maximum and average price
- Price history: yesterday, last week and last month
- Market-by-market price table that scrolls sideways on small screens

### 👤 Profile
- View your name, email and photo
- Update your name from a separate page

### 🧱 Reliability
- Data is cached for 5 minutes and retried on errors
- A second API address is tried if the first one fails
- A saved copy of the data is used if the API is rate-limited

### 🎨 UI and UX
- Fully responsive: mobile, tablet and desktop
- Bengali font, Bengali digits and a Bangla date in the navbar
- Skeleton loaders, toasts and a friendly 404 page

## 👥 Access

| Visitor | Access |
|---|---|
| 🌍 Guest | Home, categories, sign in, sign up |
| 🙋 Logged-in user | Everything above plus product details, profile and name update |

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, DaisyUI |
| Auth | BetterAuth (email/password, Google, GitHub), MongoDB adapter |
| Database | MongoDB Atlas |
| Notifications | react-hot-toast |
| Data | Public BazarDor price API with a saved fallback copy |
| Hosting | Vercel |

## 📦 npm Packages Used

| Package | Purpose |
|---|---|
| `next` | React framework (App Router) |
| `react` and `react-dom` | UI library and renderer |
| `better-auth` | Authentication (email and password, social login, sessions) |
| `mongodb` | MongoDB driver used by the auth adapter |
| `react-hot-toast` | Toast notifications |
| `tailwindcss` | Utility-first styling |
| `daisyui` | UI component library for Tailwind CSS |
| `typescript` | Type safety |

## 🔑 Environment Variables

Create a `.env.local` file in the project root (values are never committed):

```
MONGODB_URI=your_mongodb_connection_string
BETTER_AUTH_SECRET=your_random_secret
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Optional: social login
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
```

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | Your MongoDB Atlas connection string |
| `BETTER_AUTH_SECRET` | A long random string used to sign sessions |
| `BETTER_AUTH_URL` and `NEXT_PUBLIC_APP_URL` | The site address (localhost or your live URL) |
| `GOOGLE_*` and `GITHUB_*` | OAuth keys, only needed for social login |

Social login callback URLs (use your own domain in production):

```
http://localhost:3000/api/auth/callback/google
http://localhost:3000/api/auth/callback/github
```

## 🚀 Run Locally

```bash
git clone https://github.com/mdimranuddin/bazar-dor.git
cd bazar-dor
npm install
npm run dev
```

Open http://localhost:3000. For a production build, run `npm run build` and then `npm start`.

## 🗂️ Project Structure

```
bazar-dor/
├── public/                  # hero and logo images
├── src/
│   ├── app/                 # pages and routes (App Router)
│   │   ├── api/auth/        # BetterAuth route
│   │   ├── category/[slug]/ # category pages
│   │   ├── product/[slug]/  # protected product details
│   │   ├── profile/         # profile and name update
│   │   ├── signin/  signup/ # auth pages
│   │   └── layout.tsx  page.tsx  loading.tsx  not-found.tsx
│   ├── components/          # navbar, ticker, hero, cards, forms
│   ├── data/                # saved fallback copy of the data
│   └── lib/                 # api, auth, Bengali helpers, types
└── README.md
```

## 📡 Data Source

Product and category data come from a public BazarDor price API. The app caches the data, retries on errors, tries a second API address, and falls back to a saved copy in `src/data/products.json` if the API is rate-limited.

## 👨‍💻 Author

**Mohammad Imran Uddin**                           

🐙 [GitHub](https://github.com/mdimranuddin) · 💼 [LinkedIn](https://www.linkedin.com/in/mohammadimranuddin) · 🌐 [Portfolio](https://mdimranuddin.vercel.app)
