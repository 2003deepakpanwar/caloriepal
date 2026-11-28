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

### 2. AI quota is atomic
Users get **20 photo uploads per day**. The `AIUsage` collection has a unique compound index on `(userId, date)`. The check-and-increment is a single `findOneAndUpdate` with upsert, so two simultaneous requests can't both pass the limit — the second one hits duplicate-key error 11000 and returns HTTP 429.

### 3. Delete is optimistic with rollback
Render's free dyno sleeps after 15 min idle. First request after a cold start can take 20+ seconds. If we waited for the server to confirm a delete, the UI would feel broken. So we drop the row from state immediately and roll back if the API returns a real error (ignoring 404s, which just mean someone double-clicked).

### 4. Auto-fill respects user's portion
When the user types "chapati" with Qty = 3, we pass `?quantity=3&unit=pieces` to the AI. The AI scales calories to that portion. The frontend only overwrites calories + macros — it keeps the user's quantity and unit so they stay in control.

### 5. 6 PM dinner = cron-job.org + in-process node-cron (belt and braces)
Render's free dyno can sleep through an internal cron. cron-job.org hits our `/api/dinner/cron` endpoint (secured with a bearer secret) at 18:00 Asia/Kolkata — this wakes the dyno AND fires the recommendation generation. A secondary in-process `node-cron` is there as a backup.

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

---

## Deployment (free tier end-to-end)

1. **MongoDB Atlas** — create M0 cluster, add DB user, allow IP `0.0.0.0/0`.
2. **Render** — New → Blueprint → pick repo (reads `render.yaml`). Fill env vars.
3. **Vercel** — Import repo, **set Root Directory to `frontend`**, add `NEXT_PUBLIC_API_URL`.
4. **Resend** — verify sender (or use `onboarding@resend.dev`), paste API key into Render.
5. **cron-job.org** — add job, URL = `<render-url>/api/dinner/cron`, header `Authorization: Bearer <CRON_SECRET>`, schedule `0 18 * * *`, timezone Asia/Kolkata.

CI: GitHub Actions runs backend typecheck + frontend build on every PR (`.github/workflows/ci.yml`).

---

## Interview cheat sheet

**One-sentence pitch:**
> CaloriePal is an AI calorie tracker — users log food by photo or text, get a daily summary, and receive a 6 PM dinner suggestion by email based on what's left of their budget.

**Why these choices:**
- **MongoDB over Postgres** — food items have varying shapes (macros optional), and flexible schema wins over strict relations for this domain.
- **Groq over OpenAI/Gemini** — generous free tier, sub-second latency, OpenAI-compatible SDK means we can swap providers with one env var.
- **JWT over sessions** — stateless, no Redis needed, works across a free-tier Render dyno that cold-starts.
- **Deterministic math for BMR/TDEE** — AI is unpredictable; nutrition math is a formula. Use AI where it adds value (image understanding, portion estimation) and plain code where it doesn't.
- **External cron over in-process** — Render's free dyno sleeps. An external HTTP ping both wakes it and triggers the job.

**Things I would do next:**
- Add USDA FoodData Central lookup as a first pass before falling to AI (cheaper, more accurate for standard foods).
- Cache daily summaries in `dailysummaries` so dashboard loads don't re-aggregate.
- Replace the hand-curated dinner catalogue with user-specific history ("meals you've eaten that fit this budget").
- Add refresh tokens (JWT currently expires in 7 days with no rotation).
- Move image uploads to Cloudinary so users can revisit their photo logs.
