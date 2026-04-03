# FlipIQ – AI-Powered Multi-Marketplace Seller App
## Full Build Plan (VS Code + Claude Code)

---

## 🧭 Overview
A mobile-first app where users photograph an item, AI identifies it and suggests a competitive price, then automatically lists it across multiple selling platforms.

---

## ⚙️ Recommended Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Mobile App** | React Native (Expo) | Cross-platform iOS + Android, built-in camera access |
| **Web Dashboard** | Next.js | Optional companion dashboard for managing listings |
| **Backend/API** | Node.js + Express (or Python FastAPI) | Fast, great marketplace SDK support |
| **Database** | PostgreSQL (via Supabase) | Free tier, auth built-in, easy to host |
| **AI – Image Recognition** | Claude API (Vision) | Identify item, condition, brand, category |
| **AI – Pricing Engine** | Claude API + eBay Browse API | Analyze comps, suggest price |
| **Image Storage** | Cloudinary or AWS S3 | Store and serve listing photos |
| **Auth** | Supabase Auth | User accounts, OAuth tokens storage |

---

## 🏪 Marketplace API Reality Check

| Marketplace | Public API? | Auto-List? | Notes |
|---|---|---|---|
| **eBay** | ✅ Yes | ✅ Yes | Best API support. Selling + Browse APIs. Start here. |
| **Etsy** | ✅ Yes | ✅ Yes | OAuth required. Listing API available. |
| **Facebook Marketplace** | ❌ No | ⚠️ Workaround | No official API. Use automation tools (e.g., Playwright) or manual deep-link flow. |
| **Depop** | ❌ No | ⚠️ Workaround | No official API. Browser automation only. |
| **Poshmark** | ❌ No | ⚠️ Workaround | Same — unofficial only. |
| **Mercari** | ❌ No | ⚠️ Workaround | No public API. |

> **Strategy:** Build Phase 1 with eBay + Etsy (real APIs). Use browser automation (Playwright/Puppeteer) for FB Marketplace, Depop, etc. in Phase 2 — with clear disclaimers to users about ToS risks.

---

## 🗺️ App Flow (Step by Step)

```
User opens app
    ↓
Takes photo (or uploads image)
    ↓
Image sent to Claude Vision API
    ↓
Claude identifies: item name, brand, category, condition estimate
    ↓
Backend queries eBay Browse API for recently SOLD listings of that item
    ↓
Claude analyzes comps → suggests price range per platform
    ↓
User reviews: item details, description (AI-written), price, platforms to list on
    ↓
User taps "List It" → Backend calls each marketplace API
    ↓
Listings go live → User gets confirmation + links
    ↓
Dashboard shows all active listings, sales, and messages
```

---

## 📁 Project Structure

```
flipiq/
├── mobile/                  # React Native (Expo) app
│   ├── app/
│   │   ├── (tabs)/
│   │   │   ├── camera.tsx       # Take/upload photo
│   │   │   ├── review.tsx       # Review AI results & price
│   │   │   ├── listings.tsx     # Active listings dashboard
│   │   │   └── settings.tsx     # Connected accounts
│   │   └── _layout.tsx
│   └── components/
│
├── backend/                 # Node.js + Express API
│   ├── routes/
│   │   ├── identify.js          # Claude Vision endpoint
│   │   ├── pricing.js           # Price research endpoint
│   │   ├── listings.js          # Create/manage listings
│   │   └── auth.js              # OAuth for marketplaces
│   ├── services/
│   │   ├── claude.js            # Anthropic API calls
│   │   ├── ebay.js              # eBay API integration
│   │   ├── etsy.js              # Etsy API integration
│   │   └── automation.js        # Playwright for other platforms
│   └── index.js
│
├── supabase/                # DB schema & migrations
└── README.md
```

---

## 🔑 API Keys & Accounts You'll Need

1. **Anthropic API** – Claude Vision (image recognition + description writing)
2. **eBay Developer Account** – [developer.ebay.com](https://developer.ebay.com) (free)
3. **Etsy Developer Account** – [developers.etsy.com](https://developers.etsy.com) (free)
4. **Supabase Account** – Free tier for DB + Auth
5. **Cloudinary Account** – Free tier for image hosting

---

## 🏗️ Build Phases

### Phase 1 – Core MVP (Weeks 1–4)
- [ ] Set up Expo React Native project
- [ ] Camera screen: take/upload photo
- [ ] Backend: send image to Claude Vision → get item details
- [ ] Backend: query eBay for sold comps → Claude generates price suggestion
- [ ] Claude auto-writes listing title + description
- [ ] Review screen: edit details, set price, choose platforms
- [ ] eBay listing API integration (post live listing)
- [ ] Supabase: save listing records per user

### Phase 2 – More Marketplaces (Weeks 5–7)
- [ ] Etsy OAuth + listing API
- [ ] Facebook Marketplace via Playwright automation
- [ ] Depop via Playwright automation
- [ ] Error handling + retry logic for failed listings

### Phase 3 – Dashboard & Polish (Weeks 8–10)
- [ ] Listings management screen (edit, relist, delete)
- [ ] Sales notifications (eBay/Etsy webhooks)
- [ ] Pricing analytics ("your item sold 20% faster at $X")
- [ ] Condition detection from photo (AI)
- [ ] Bulk upload mode (multiple items)

---

## ⚡ Claude Code Tips for This Project

Since you're using **Claude Code** in VS Code:

- Start each session with: *"I'm building a React Native + Node.js app. Here's my project structure: [paste tree]. Help me build [specific feature]."*
- Use Claude Code to scaffold entire route files: *"Write an Express route that sends an image to the Anthropic API and returns item name, category, brand, and condition."*
- For eBay API: paste the eBay SDK docs into context and ask Claude to write the integration
- Use Claude Code's file editing to iterate on components quickly
- Let Claude Code write your Supabase schema and generate migration SQL

---

## ⚠️ Key Challenges to Plan For

| Challenge | Solution |
|---|---|
| FB Marketplace/Depop have no API | Use Playwright automation; warn users of ToS risk |
| Image recognition accuracy | Prompt-engineer Claude to ask for clarification when unsure |
| OAuth token management per user per platform | Store encrypted tokens in Supabase |
| Keeping prices competitive | Re-check comps daily, notify user if price is stale |
| App Store approval (if selling automation) | Frame as "listing assistant," not full automation |

---

## 🚀 Where to Start (Day 1)

```bash
# Install tools
npm install -g expo-cli

# Create the app
npx create-expo-app flipiq --template

# Create the backend
mkdir flipiq-backend && cd flipiq-backend
npm init -y
npm install express @anthropic-ai/sdk dotenv cors multer

# Open in VS Code and start Claude Code
code .
```

Then ask Claude Code: *"Help me build an Express endpoint that accepts an image upload, sends it to the Anthropic Vision API, and returns the item name, estimated condition, category, and brand."*
