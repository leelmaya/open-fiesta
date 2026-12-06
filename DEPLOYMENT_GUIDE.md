# 🚀 Open Fiesta Deployment Guide

This guide provides step-by-step instructions for deploying Open Fiesta both locally and to a production environment.

## 📋 Prerequisites

- **Node.js**: v20 or later
- **pnpm**: `npm install -g pnpm`
- **PostgreSQL**: A running instance or a cloud-managed service (e.g., Neon, Railway, Supabase)
- **AI API Keys**: Obtain keys from [AIMLAPI](https://aimlapi.com/), [OpenRouter](https://openrouter.ai/), or [OpenAI](https://platform.openai.com/)

---

## 💻 Local Deployment

### 1. Clone and Install
```bash
git clone <repository-url>
cd open-fiesta
pnpm install
```

### 2. Environment Setup
Create a `.env` file in the root directory:
```bash
cp .env.example .env
```
Edit `.env` and fill in the required values:
- `NEXT_PUBLIC_BASE_URL=http://localhost:3000`
- `BETTER_AUTH_SECRET=a_random_32_character_string`
- `BETTER_AUTH_URL=http://localhost:3000`
- `DATABASE_URL=postgresql://postgres:password@localhost:5432/postgres`
- `AIMLAPI_API_KEY=your_key` (or other AI keys)

### 3. Database Migration
If you are using the included `docker-compose.yml`:
```bash
docker-compose up -d
```
Then run migrations:
```bash
pnpm drizzle-kit generate
pnpm drizzle-kit migrate
```

### 4. Run Development Server
```bash
pnpm dev
```
Visit `http://localhost:3000`

---

## 🌐 Production Deployment (Vercel + Managed DB)

### 1. Database Setup
1. Create a PostgreSQL database on [Neon](https://neon.tech/), [Railway](https://railway.app/), or [Supabase](https://supabase.com/).
2. Copy the **Connection String (DATABASE_URL)**.

### 2. Deploy to Vercel
1. Push your code to a GitHub/GitLab/Bitbucket repository.
2. Import the project into [Vercel](https://vercel.com/).
3. In the **Environment Variables** section, add all keys from your `.env` file.
   - **Important**: Set `NEXT_PUBLIC_BASE_URL` and `BETTER_AUTH_URL` to your production domain (e.g., `https://open-fiesta.vercel.app`).
4. Set the **Build Command**: `pnpm build`
5. Set the **Install Command**: `pnpm install`
6. Click **Deploy**.

### 3. Run Production Migrations
After deployment, you need to apply the database schema to your production database. You can do this from your local machine:
```bash
DATABASE_URL=your_production_db_url pnpm drizzle-kit migrate
```

---

## 🔑 Required Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_BASE_URL` | The public URL of your app | Yes |
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `BETTER_AUTH_SECRET` | Secret for session signing | Yes |
| `BETTER_AUTH_URL` | Same as public URL | Yes |
| `AIMLAPI_API_KEY` | API Key for AIMLAPI | Optional* |
| `OPENROUTER_API_KEY` | API Key for OpenRouter | Optional* |
| `OPENAI_API_KEY` | API Key for OpenAI | Optional* |

*\*At least one AI provider key must be provided for the chat functionality to work.*

---

## 🛠 Troubleshooting
- **Auth Issues**: Ensure `BETTER_AUTH_URL` matches your deployment URL exactly.
- **Database Connection**: Verify your database allows connections from your deployment IP (Vercel).
- **AI Streaming**: If streaming fails, check if your AI API keys have sufficient credits.
