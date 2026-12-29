# 🍛 RasSetu

**A hackathon prototype for a smart kitchen app that finds recipes and is designed to adapt them to dietary, allergen, and regional preferences using flavor data and AI.**

> Built by a team during a hackathon (February 2026). This repository is a fork of the original team repository.

---

## 🎥 Demo Video

[▶️ Watch the demo video](https://drive.google.com/file/d/1SPA9UfUe5ImPSvVSVmt23SrGwsaXaAEw/view?usp=sharing)

*The video was recorded during the hackathon and shows the app as it was built: signup, the Smart Kitchen input, and the recipe page.*

---

## 📌 Overview

Most recipe apps stop at "here's a recipe." RasSetu explores a different idea: start from a real recipe, take the user's constraints (for example *vegan*, *nut allergy*, *North Indian*, *under 500 calories*), and use flavor data plus an LLM to adapt the dish so it stays close to the original taste.

During the hackathon we built the full-stack app, the recipe retrieval layer, and the supporting modules for constraint extraction, flavor pairing, and LLM refinement.

---

## ✨ Highlights

- 🔐 **Authentication:** sign up and log in with JWT, with user accounts stored in MongoDB
- 🍳 **Smart Kitchen input:** enter a dish, pick a cuisine region, and add dietary constraints, allergies, and available ingredients
- 📖 **Recipe retrieval with fallback:** Spoonacular as the primary source and Foodoscope as an automatic fallback
- 🧱 **Modular backend:** one service module per external API, so sources can be added or swapped easily
- 📱 **Dashboard and profile pages** for a personalized experience

---

## 🏗️ Architecture

```
┌──────────────────────┐
│   User (Browser)     │
│ dish + diet/allergy  │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│   React Frontend     │
└──────────┬───────────┘
           │  request + JWT
           ▼
┌──────────────────────┐        ┌──────────────┐
│ Express Backend      │◄──────►│   MongoDB    │
│ (auth middleware)    │        │ user accounts│
└──────────┬───────────┘        └──────────────┘
           ▼
┌──────────────────────┐
│ NLP Extraction       │  dish name, constraints,
│ (nlpExtract.js)      │  calorie limit, region
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Spoonacular API      │  primary recipe source
└──────────┬───────────┘
           │ fails / no result
           ▼
┌──────────────────────┐
│ Foodoscope API       │  fallback recipe source
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ FlavorDB API         │  flavor pairings
│ (optional)           │  (skipped if it fails)
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Gemini API           │  rewrites ingredients and
│ (optional)           │  steps under constraints
└──────────┬───────────┘
           │ if Gemini fails: return the plain recipe
           ▼
┌──────────────────────┐
│ Final recipe JSON    │
│ → back to React      │
└──────────────────────┘
```

### Design notes

- **Auth first:** every recipe request carries a JWT that the Express middleware verifies.
- **NLP extraction:** a rule-based module turns free text like *"butter chicken, no dairy, under 500 calories"* into dish name, constraints, calorie limit, and region.
- **Two recipe sources:** Foodoscope's recipe coverage was limited, so Spoonacular became the primary source, with Foodoscope kept as a fallback.
- **Optional enrichment:** FlavorDB and Gemini are designed as optional stages, so the app still returns a valid recipe if either one is unavailable.

---

## 🛠️ Tech Stack

**Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Hook Form, Zod, TanStack React Query
**Backend:** Node.js, Express.js (JavaScript)
**Database:** MongoDB
**Authentication:** JWT
**External APIs:** Spoonacular, Foodoscope (RecipeDB2), FlavorDB, Google Gemini

---

## 👩‍💻 My Contribution

- Built the backend API integration layer: separate service modules for Spoonacular, Foodoscope, FlavorDB, and Gemini.
- Added Spoonacular as the primary recipe source after finding Foodoscope's recipe coverage too small, keeping Foodoscope as an automatic fallback.
- Designed each integration to fail gracefully, so an outage in an optional service doesn't break recipe generation.

---

## 📁 Project Structure

```
rassetu/
├── frontend/                    # React application
│   └── src/
│       ├── components/
│       ├── pages/               # Auth, Dashboard, Recipe, Profile, and more
│       ├── hooks/
│       └── lib/
└── backend/
    ├── routes/
    │   └── recipe.js            # Recipe route: Spoonacular → Foodoscope fallback
    ├── services/
    │   ├── spoonacularService.js
    │   ├── foodoscopeService.js
    │   ├── flavorDbService.js
    │   ├── geminiService.js
    │   └── nlpExtract.js
    ├── middleware/              # JWT auth
    ├── models/                  # Mongoose schemas
    ├── config/
    └── server.js
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Log in and receive a JWT |
| POST | `/api/recipe/generate` | Fetch a recipe for a dish (auth required) |
| GET | `/api/recipe/search/:id` | Get a Foodoscope recipe by ID |
| GET | `/api/recipe/cuisine/:region` | Browse recipes by cuisine |
| GET | `/api/recipe/instructions/:id` | Get cooking steps for a recipe |
| GET | `/api/health` | Server status |

---

## 🚀 Running Locally

### Prerequisites

- Node.js 18 or newer
- MongoDB (local or cloud)
- API keys for Spoonacular, Foodoscope, FlavorDB, and Gemini

### Setup

```bash
# 1. Clone the repository
git clone <your-fork-url>
cd rassetu

# 2. Install dependencies
npm install
cd backend && npm install && cd ..

# 3. Create backend/.env (see below)

# 4. Start the backend (Terminal 1)
cd backend
npm start

# 5. Start the frontend (Terminal 2)
npm run dev
```

### Environment variables

Create `backend/.env`. **Never commit this file.**

```dotenv
PORT=5001
MONGO_URI=mongodb://localhost:27017/recipes-db
JWT_SECRET=a-long-random-string

SPOONACULAR_API_KEY=your-spoonacular-key

FOODOSCOPE_BASE_URL=http://cosylab.iiitd.edu.in:6969
FOODOSCOPE_API_KEY=your-foodoscope-key

FLAVORDB_BASE_URL=http://cosylab.iiitd.edu.in:6969/flavordb2
FLAVORDB_API_KEY=your-flavordb-key

GEMINI_API_KEY=your-gemini-key
```

---

## 🔮 Future Scope

- Connect the NLP extraction, FlavorDB, and Gemini modules end to end in the recipe route
- Add a rule-based allergen check on the final ingredient list
- Search recipes by title in the Foodoscope fallback
- Cache repeated recipe searches
- Pantry-based suggestions using the available-ingredients input
- Personal health profiles, such as diabetic-friendly or calorie-tracked recipes

---
