# FlipIQ — AI-Powered eBay Listing App

## What This Project Is

FlipIQ is a mobile app (iOS + Android) where users photograph an item, AI identifies it and suggests a competitive price from eBay comps, then automatically lists it on eBay with AI-written title and description.

**Current phase:** MVP — single marketplace (eBay), core photo-to-listing flow only.

## Architecture

```
[Expo React Native App]  →  [Next.js API Routes on Vercel]  →  Claude API / eBay APIs / Supabase / Cloudinary
```

- **`flipiq-mobile/`** — React Native app built with Expo + Expo Router (file-based routing, tab navigation)
- **`flipiq-api/`** — Next.js API-only backend deployed as serverless functions on Vercel

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile App | React Native (Expo, Expo Router) |
| Backend API | Next.js API routes (Vercel) |
| Database + Auth | Supabase (PostgreSQL + email/password auth) |
| AI | Claude API — Sonnet 4.5 (Vision for item ID, text for pricing + listing copy) |
| Image Hosting | Cloudinary |
| Marketplace | eBay (Browse API for comps, Inventory API for listing, OAuth for user auth) |

## Core User Flow

1. User logs in (Supabase Auth)
2. Takes photo or picks from gallery (Expo ImagePicker)
3. Image uploaded to Cloudinary, sent to Claude Vision → identifies item
4. eBay Browse API finds comparable active listings → Claude suggests price
5. Claude writes listing title + description
6. User reviews/edits everything on Review screen
7. Taps "List on eBay" → eBay Inventory API posts live listing
8. Listing saved to Supabase, visible on Listings screen

## Key Files

### Mobile (`flipiq-mobile/`)
- `app/_layout.tsx` — Root layout with auth gate (redirects to login or tabs)
- `app/(auth)/login.tsx` — Email/password login + signup
- `app/(tabs)/_layout.tsx` — Tab bar: Camera, Listings, Settings
- `app/(tabs)/index.tsx` — Camera screen (take photo / pick from gallery)
- `app/review.tsx` — AI pipeline: identify → price → generate listing → edit → list
- `app/(tabs)/listings.tsx` — User's listings with pull-to-refresh
- `app/(tabs)/settings.tsx` — Connect eBay, logout
- `lib/supabase.ts` — Supabase client with SecureStore for session persistence
- `lib/api.ts` — Typed fetch wrapper for all API calls

### Backend (`flipiq-api/`)
- `app/api/identify/route.ts` — POST: image → Cloudinary → Claude Vision
- `app/api/price/route.ts` — POST: eBay comps → Claude pricing
- `app/api/generate-listing/route.ts` — POST: Claude writes title + description
- `app/api/list/ebay/route.ts` — POST: 3-step eBay Inventory API listing
- `app/api/listings/route.ts` — GET: user's listings from Supabase
- `app/api/auth/ebay/route.ts` — GET: redirect to eBay OAuth consent
- `app/api/auth/ebay/callback/route.ts` — GET: exchange code, store encrypted tokens
- `lib/auth.ts` — Supabase JWT verification (JWKS via jose)
- `lib/claude.ts` — Anthropic SDK wrapper (identify, price, generate)
- `lib/ebay.ts` — eBay API client (OAuth, Browse, Inventory)
- `lib/cloudinary.ts` — Cloudinary upload helper
- `lib/crypto.ts` — AES-256-GCM encrypt/decrypt for eBay tokens
- `lib/supabase-admin.ts` — Supabase service-role client

### Database (Supabase)
- `listings` table — id, user_id, title, description, price, category, condition, brand, image_url, ebay_listing_id, ebay_url, status, created_at
- `ebay_tokens` table — id, user_id, access_token_encrypted, refresh_token_encrypted, expires_at (no RLS = service-role only)

## Important Design Decisions

- **No `expo-camera`**: MVP uses `expo-image-picker` only (system camera UI is simpler)
- **eBay sold comps gated**: Marketplace Insights API requires eBay approval. MVP uses active listing prices from Browse API as a proxy. Claude adjusts for this (active prices ~10-20% above sold).
- **eBay listing requires seller policies**: fulfillmentPolicyId, paymentPolicyId, returnPolicyId must exist in the seller's eBay account before listing via Inventory API.
- **Token encryption**: eBay OAuth tokens encrypted with AES-256-GCM at rest. Key in EBAY_TOKEN_ENCRYPTION_KEY env var.
- **Auth**: JWKS-based JWT verification (jose library), not legacy HS256 secret.
- **Dark theme**: All mobile screens use dark backgrounds (#000000) with iOS-style design language.

## Environment Variables

### Mobile (`flipiq-mobile/.env`)
- `EXPO_PUBLIC_SUPABASE_URL`
- `EXPO_PUBLIC_SUPABASE_ANON_KEY`
- `EXPO_PUBLIC_API_URL`

### Backend (`flipiq-api/.env.local`)
- `ANTHROPIC_API_KEY`
- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_PROJECT_ID`
- `EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET`, `EBAY_REDIRECT_URI`, `EBAY_ENVIRONMENT`
- `CLOUDINARY_URL`
- `EBAY_TOKEN_ENCRYPTION_KEY`

## Reference Documents

- **Design spec**: `docs/superpowers/specs/2026-04-03-flipiq-mvp-design.md`
- **Implementation plan**: `docs/superpowers/plans/2026-04-03-flipiq-mvp.md`
- **Session handoff**: `HANDOFF.md` (read this to know where work left off)

## Conventions

- TypeScript everywhere
- Dark UI theme (#000000 background, #1C1C1E cards, #0A84FF accent, #30D158 success)
- Expo Router file-based routing
- Next.js App Router API routes (not Pages Router)
- Supabase RLS on listings table; no RLS on ebay_tokens (service-role only)
- All API routes use `withAuth()` wrapper from `lib/auth.ts`
