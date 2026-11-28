# CaloriePal

An AI-powered calorie tracker. Users log food by uploading a photo (AI reads the plate) or by typing a name and letting an AI auto-fill the calories. The app shows a live daily summary, and at 6 PM every day it emails each user a dinner suggestion that fits their remaining calorie budget.

**Live app:** https://caloriepal.vercel.app
**API:** https://caloriepal-backend.onrender.com

---

## What it does

1. User registers and fills a profile (age, gender, height, weight, activity level, goal).
2. The backend computes their daily calorie target using the **Mifflin-St Jeor** formula (not AI — plain math).
3. Through the day they log food three ways:
   - **Photo** — upload a meal photo; a vision AI returns the items with estimated calories and macros.
   - **Auto** — type a food name + quantity; a text AI returns calories scaled to that portion.
   - **Manual** — type everything yourself.
4. Dashboard shows a calorie ring, meal breakdown, macros (protein / carbs / fats) and a food log.
5. At **6:00 PM IST** a cron job generates a dinner recommendation per user (based on remaining calories) and emails it.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 15 (App Router) + React 19 + TypeScript + Tailwind v4 | Fast dev loop, free hosting on Vercel |
| Backend | Node.js + Express 4 + TypeScript + Mongoose 8 | Simple, JSON-first, works great with MongoDB |
| Database | MongoDB Atlas (free M0) | Flexible schema for food items with varying macros |
| Auth | JWT (jsonwebtoken) + bcryptjs | Stateless, no session store needed |
| AI | Groq (OpenAI-compatible SDK) | Free tier, sub-second latency, two models |
| Email | Resend | 100 free emails/day, clean HTML API |
| Cron | cron-job.org | Free external HTTP cron, wakes the Render dyno |
| Hosting | Render (backend) + Vercel (frontend) | Both free tier, auto-deploy on git push |

### AI models used

| Model | Type | Used for |
|---|---|---|
| `qwen/qwen3.8-27b` | Vision | Reading food photos |
| `openai/gpt-oss-20b` | Text | Auto-fill calorie lookup, custom dinner suggestions |

Both are called with `temperature: 0`, `response_format: json_object`, Zod-validated on the backend, and retried on 429 / 503.

---

## Key design decisions

### 1. Calorie target is deterministic, not AI
Formula in `backend/src/utils/calorieCalculator.ts`:

```
BMR = 10×weight(kg) + 6.25×height(cm) − 5×age + (5 if male else −161)
TDEE = BMR × activity factor (1.2 to 1.9)
Target = TDEE + goal delta (−500 / 0 / +300)
```

Same inputs always give the same answer. No AI call for something that's pure math.

### 2. Each user can only upload 20 photos a day
We keep a small counter per user per day in the `AIUsage` collection. Before every photo analysis we try to add 1 to that counter — but only if it's still below 20. If it is, the upload goes through. If it isn't, we send back an error saying the limit is reached.

The check and the increment happen in a single database call (not "read the number, then write it back"), so even if someone clicks upload twice at the exact same moment, only one of them gets counted. The second one gets the 429 error right away (429 = "Too Many Requests" — the standard HTTP code servers use to tell a client it has hit a rate limit).

### 3. 6 PM dinner uses an external cron
cron-job.org pings our `/api/dinner/cron` endpoint at 18:00 IST every day with a bearer secret. This triggers the recommendation + email for every user.

---

## Project structure

```
CalorieD/
├── backend/
│   └── src/
│       ├── server.ts              # Express entry
│       ├── config/env.ts          # All env vars, typed defaults
│       ├── routes/                # auth, profile, food, calories, dinner
│       ├── controllers/           # thin HTTP handlers
│       ├── services/              # business logic
│       │   ├── aiService.ts       # Groq calls (vision + text)
│       │   ├── aiUsageService.ts  # atomic 20/day quota
│       │   ├── foodService.ts     # log CRUD + daily aggregation
│       │   ├── calorieService.ts  # daily summary (target vs consumed)
│       │   ├── dinnerService.ts   # recommendation ranking + email trigger
│       │   └── emailService.ts    # Resend wrapper with HTML template
│       ├── models/                # Mongoose schemas
│       ├── middleware/            # requireAuth, errorHandler, multer upload
│       ├── utils/calorieCalculator.ts   # Mifflin-St Jeor math
│       ├── data/mealCatalogue.ts        # 16 hand-curated dinner options
│       └── jobs/dinnerScheduler.ts      # in-process node-cron backup
├── frontend/
│   └── app/
│       ├── register/              # signup
│       ├── login/
│       ├── onboarding/            # profile form
│       └── (app)/                 # protected shell (sidebar + back link)
│           ├── dashboard/         # calorie ring + food log
│           ├── food-tracker/      # photo upload + manual items + Auto
│           └── dinner-planner/    # today's rec + custom dialog
└── render.yaml                    # Render blueprint for backend
```

---

## Database (5 collections)

| Collection | Stores | Notable |
|---|---|---|
| `users` | email, passwordHash, profile, calorieGoals, timezone | Unique index on email |
| `foodlogs` | items[], totalCalories, source (AI/MANUAL), date 'YYYY-MM-DD' | Index on (userId, date) |
| `aiusages` | requestCount per day per user | **Unique** on (userId, date) — enforces 20/day atomically |
| `dinnerrecommendations` | target, consumed, remaining, suggestions, preferences | **Unique** on (userId, date) |
| `dailysummaries` | computed on-demand today, model reserved for caching | Not actively written |

---

## API reference (short)

```
POST   /api/auth/register         { name, email, password } → { token, user }
POST   /api/auth/login            { email, password }       → { token, user }
GET    /api/auth/me               → { user }

PUT    /api/profile               { age, gender, heightCm, ... } → { profile, calorieGoals, bmi }

POST   /api/food/analyze          multipart image            → { items[], aiUsage }
GET    /api/food/lookup?q=&quantity=&unit=                    → { foodName, calories, protein, carbs, fats }
GET    /api/food/ai-usage         → { used, limit, remaining }
POST   /api/food/manual           { mealType, items, source } → { foodLog, daily }
GET    /api/food/daily            → { logs[] }
DELETE /api/food/:id              → 204

GET    /api/calories/summary      → { date, calorieTarget, consumedCalories, remaining, percentOfTarget, mealBreakdown, macros }

GET    /api/dinner/recommendation?vegetarianOnly=&highProteinOnly=   → DinnerRecommendation
POST   /api/dinner/generate       { preferences } → DinnerRecommendation
POST   /api/dinner/custom         { request, preferences } → CustomDinnerResponse
POST   /api/dinner/cron           header: Authorization Bearer <CRON_SECRET>  → fires for all users
```

---

## Running locally

### Prerequisites
- Node.js 20+
- MongoDB (local or free Atlas M0)
- A Groq API key (free: https://console.groq.com)
- A Resend API key (free: https://resend.com)

### Backend

```bash
cd backend
cp .env.example .env
# Fill: MONGODB_URI, JWT_SECRET, GROQ_API_KEY, RESEND_API_KEY, CRON_SECRET
npm install
npm run dev
```

Health check: http://localhost:4000/api/health → `{"status":"ok"}`

### Frontend

```bash
cd frontend
echo "NEXT_PUBLIC_API_URL=http://localhost:4000" > .env.local
npm install
npm run dev
```

Open: http://localhost:3000
