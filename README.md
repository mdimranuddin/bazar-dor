<div align="center">

# 🛒 বাজার দর (BazarDor)

### Today's essential grocery prices in Bangladesh, at a glance 🇧🇩

বাংলাদেশের নিত্যপ্রয়োজনীয় পণ্যের দৈনিক বাজার দর এক নজরে দেখার একটি ওয়েবসাইট।

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-16a34a?style=for-the-badge&logo=vercel&logoColor=white)](https://bazar-dor-alpha-ten.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![DaisyUI](https://img.shields.io/badge/DaisyUI-5A0EF8?style=flat-square&logo=daisyui&logoColor=white)
![BetterAuth](https://img.shields.io/badge/BetterAuth-111827?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

<img src="public/bazar-hero.png" alt="BazarDor hero" width="300" />

</div>

---

## 📖 About

**BazarDor** shows the daily prices of everyday essentials such as rice, lentils, vegetables, fish, meat, eggs and spices. You can see which prices rose or fell today, browse by category, and (after signing in) compare prices market by market.

- 🔗 **Live:** https://bazar-dor-alpha-ten.vercel.app
- 📦 **Repository:** https://github.com/mdimranuddin/bazar-dor

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📈 | **Live price ticker** | A scrolling strip with emoji, name, price per unit and a ▲/▼ change |
| 🃏 | **Product cards** | Bengali-digit prices with green (up), red (down) and gray (flat) badges |
| 🔥 | **Top risers and fallers** | The 6 biggest price increases and the 6 biggest drops today |
| 🗂️ | **Category pages** | Filter by category, with a skeleton loader and a friendly empty state |
| ↕️ | **Numeric sorting** | Low to high or high to low, sorted by real numbers, not Bengali text |
| 🔐 | **Authentication** | Email and password, Google and GitHub login, with toast messages |
| 🛡️ | **Protected details page** | Logged-in users see minimum, maximum and average prices plus a market table |
| 👤 | **Profile** | View your profile and update your name |
| 📱 | **Responsive** | Works on mobile, tablet and desktop |
| 🧱 | **Resilient data** | Retries, caching and a saved copy of the data if the API is rate-limited |

---

## 🧭 Pages

| Route | What it does | Access |
|---|---|---|
| `/` | Hero, top risers, top fallers, all products | Public |
| `/category/[slug]` | Products of one category with sorting | Public |
| `/product/[slug]` | Price summary and market-by-market table | 🔒 Login required |
| `/signin` · `/signup` | Email login and registration, Google and GitHub | Public |
| `/profile` | Your name, email and photo | 🔒 Login required |
| `/profile/update` | Change your name | 🔒 Login required |
| Any other route | Friendly 404 page | Public |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router) + TypeScript |
| Styling | Tailwind CSS + DaisyUI |
| Authentication | BetterAuth (email/password, Google, GitHub) |
| Database | MongoDB Atlas (users and sessions) |
| Notifications | react-hot-toast |
| Hosting | Vercel |

---

## 🗂️ Project Structure

```
bazar-dor/
├── public/                  # hero and logo images
├── src/
│   ├── app/                 # pages (App Router)
│   │   ├── api/auth/[...all]/   # BetterAuth route
│   │   ├── category/[slug]/
│   │   ├── product/[slug]/
│   │   ├── profile/ (+ update/)
│   │   ├── signin/  signup/
│   │   ├── layout.tsx  page.tsx  loading.tsx  not-found.tsx
│   ├── components/          # Navbar, Ticker, Hero, ProductCard, ...
│   ├── data/products.json   # saved fallback copy of the data
│   └── lib/                 # api, auth, auth-client, bn (Bengali helpers), types
└── README.md
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/mdimranuddin/bazar-dor.git
cd bazar-dor
npm install
```

Create a `.env.local` file in the project root:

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
| `BETTER_AUTH_URL` and `NEXT_PUBLIC_APP_URL` | The address of the site (localhost or your live URL) |
| `GOOGLE_*` and `GITHUB_*` | OAuth keys, only needed for social login |

Run the app:

```bash
npm run dev      # development at http://localhost:3000
npm run build    # production build
npm start        # run the production build
```

### 🔑 Social login callback URLs

Add these in your Google and GitHub OAuth settings (use your own domain in production):

```
http://localhost:3000/api/auth/callback/google
http://localhost:3000/api/auth/callback/github
```

---

## 📡 Data Source

Product and category data come from a public BazarDor price API. The app caches the data for 5 minutes, retries on errors, tries a second API address, and falls back to a saved copy in `src/data/products.json` if the API is rate-limited.

---

## ✅LINE=$(grep -n "^## .*Author" README.md | head -1 | cut -d: -f1)
if [ -z "$LINE" ]; then
  echo "Author section not found. Stop here and tell me."
else
  tail -n +"$LINE" README.md > /tmp/author_section.md
  cat > /tmp/readme_top.md << 'EOF'
<div align="center">

# 🛒 বাজার দর (BazarDor)

### Today's essential grocery prices in Bangladesh, at a glance 🇧🇩

বাংলাদেশের নিত্যপ্রয়োজনীয় পণ্যের দৈনিক বাজার দর এক নজরে দেখার একটি ওয়েবসাইট।

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-16a34a?style=for-the-badge&logo=vercel&logoColor=white)](https://bazar-dor-alpha-ten.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![DaisyUI](https://img.shields.io/badge/DaisyUI-5A0EF8?style=flat-square&logo=daisyui&logoColor=white)
![BetterAuth](https://img.shields.io/badge/BetterAuth-111827?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

<img src="public/bazar-hero.png" alt="BazarDor hero" width="300" />

</div>

---

## 📖 About

**BazarDor** shows the daily prices of everyday essentials such as rice, lentils, vegetables, fish, meat, eggs and spices. You can see which prices rose or fell today, browse by category, and (after signing in) compare prices market by market.

- 🔗 **Live:** https://bazar-dor-alpha-ten.vercel.app
- 📦 **Repository:** https://github.com/mdimranuddin/bazar-dor

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📈 | **Live price ticker** | A scrolling strip with emoji, name, price per unit and a ▲/▼ change |
| 🃏 | **Product cards** | Bengali-digit prices with green (up), red (down) and gray (flat) badges |
| 🔥 | **Top risers and fallers** | The 6 biggest price increases and the 6 biggest drops today |
| 🗂️ | **Category pages** | Filter by category, with a skeleton loader and a friendly empty state |
| ↕️ | **Numeric sorting** | Low to high or high to low, sorted by real numbers, not Bengali text |
| 🔐 | **Authentication** | Email and password, Google and GitHub login, with toast messages |
| 🛡️ | **Protected details page** | Logged-in users see minimum, maximum and average prices plus a market table |
| 👤 | **Profile** | View your profile and update your name |
| 📱 | **Responsive** | Works on mobile, tablet and desktop |
| 🧱 | **Resilient data** | Retries, caching and a saved copy of the data if the API is rate-limited |

---

## 🧭 Pages

| Route | What it does | Access |
|---|---|---|
| `/` | Hero, top risers, top fallers, all products | Public |
| `/category/[slug]` | Products of one category with sorting | Public |
| `/product/[slug]` | Price summary and market-by-market table | 🔒 Login required |
| `/signin` · `/signup` | Email login and registration, Google and GitHub | Public |
| `/profile` | Your name, email and photo | 🔒 Login required |
| `/profile/update` | Change your name | 🔒 Login required |
| Any other route | Friendly 404 page | Public |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router) + TypeScript |
| Styling | Tailwind CSS + DaisyUI |
| Authentication | BetterAuth (email/password, Google, GitHub) |
| Database | MongoDB Atlas (users and sessions) |
| Notifications | react-hot-toast |
| Hosting | Vercel |

---

## 🗂️ Project Structure

```
bazar-dor/
├── public/                  # hero and logo images
├── src/
│   ├── app/                 # pages (App Router)
│   │   ├── api/auth/[...all]/   # BetterAuth route
│   │   ├── category/[slug]/
│   │   ├── product/[slug]/
│   │   ├── profile/ (+ update/)
│   │   ├── signin/  signup/
│   │   ├── layout.tsx  page.tsx  loading.tsx  not-found.tsx
│   ├── components/          # Navbar, Ticker, Hero, ProductCard, ...
│   ├── data/products.json   # saved fallback copy of the data
│   └── lib/                 # api, auth, auth-client, bn (Bengali helpers), types
└── README.md
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/mdimranuddin/bazar-dor.git
cd bazar-dor
npm install
```

Create a `.env.local` file in the project root:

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
| `BETTER_AUTH_URL` and `NEXT_PUBLIC_APP_URL` | The address of the site (localhost or your live URL) |
| `GOOGLE_*` and `GITHUB_*` | OAuth keys, only needed for social login |

Run the app:

```bash
npm run dev      # development at http://localhost:3000
npm run build    # production build
npm start        # run the production build
```

### 🔑 Social login callback URLs

Add these in your Google and GitHub OAuth settings (use your own domain in production):

```
http://localhost:3000/api/auth/callback/google
http://localhost:3000/api/auth/callback/github
```

---

## 📡 Data Source

Product and category data come from a public BazarDor price API. The app caches the data for 5 minutes, retries on errors, tries a second API address, and falls back to a saved copy in `src/data/products.json` if the API is rate-limited.

---

## ✅ Project Checklist

- [x] Navbar with Bangla date, category links, price ticker and auth buttons
- [x] Hero with a button that scrolls to the all-products section
- [x] Top 6 risers, top 6 fallers and all products in a responsive grid
- [x] Protected product details page with price summary and market table
- [x] Category page with sorting, loading state and empty state
- [x] Sign up and sign in with toasts, plus Google and GitHub login
- [x] Footer, 404 page and responsive design
- [x] **Bonus:** numeric sort dropdown, detailed README, profile name update

---

## 👨‍💻 Author

**Mohammad Imran Uddin**                           

🐙 [GitHub](https://github.com/mdimranuddin) · 💼 [LinkedIn](https://www.linkedin.com/in/mohammadimranuddin) · 🌐 [Portfolio](https://mdimranuddin.vercel.app)
