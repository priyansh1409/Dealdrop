# DealDrop – Price Drop Alert Platform

DealDrop is a full-stack **price tracking web application** that helps users monitor product prices and receive alerts when prices drop below a desired threshold. It automates tracking across e-commerce platforms and ensures users never miss a deal.

## 🚀 Features

- 🔔 **Price Drop Alerts** – Get notified instantly when product prices fall below your target.
- 🔐 **Secure Authentication** – User login/signup with Supabase Auth.
- 📊 **Real-Time Price Monitoring** – Automated scraping of product prices from e-commerce websites.
- ⏰ **Scheduled Background Jobs** – Cron jobs run periodic checks for updated prices.
- 🎨 **Modern Responsive UI** – Clean and fast interface built with Next.js + Tailwind CSS.
- ☁️ **Deployment Ready** – Hosted on Vercel for performance and scalability.

## 🛠️ Tech Stack

- **Frontend:** Next.js, Tailwind CSS
- **Backend:** Supabase
- **Database:** PostgreSQL (via Supabase)
- **Authentication:** Supabase Auth
- **Automation:** Cron Jobs
- **Web Scraping:** Firecrawl
- **Deployment:** Vercel

## 📂 Project Structure

```bash
DealDrop/
│── app/
│── components/
│── lib/
│── public/
│── styles/
│── utils/
│── package.json
│── README.md
