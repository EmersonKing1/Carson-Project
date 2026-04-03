# FlipIQ MVP Design Spec

## Overview

FlipIQ is a mobile app where users photograph an item, AI identifies it and suggests a competitive price based on eBay sold comps, then lists it on eBay with an AI-written title and description. This spec covers the bare minimum MVP — a single marketplace (eBay), four core screens, and the essential photo-to-listing flow.

## Architecture

```
[Expo React Native App]
        |
        | REST API calls
        v
[Next.js API Routes on Vercel]
        |
        +---> Claude API (Vision + text generation)
        +---> eBay APIs (Browse + Sell)
        +---> Supabase (PostgreSQL + Auth)
        +---> Cloudinary (image hosting)
```

**Mobile App**: React Native with Expo (Expo Router for file-based navigation). Builds for both iOS and Android from a single codebase.

**Backend API**: Next.js API routes deployed as serverless functions on Vercel. No dedicated server to manage. Scales to zero when idle, scales up under load.

**Database & Auth**: Supabase provides PostgreSQL and built-in auth (email/password for MVP).

**AI**: Anthropic Claude API — Vision for item identification, text generation for pricing analysis and listing copy.

**Image Hosting**: Cloudinary. eBay listing API requires a public image URL; Cloudinary provides that with a generous free tier.

**Marketplace**: eBay only (Browse API for sold comps, Sell API for posting listings).

## Screens

### 1. Auth Screen
- Email/password sign up and log in via Supabase Auth
- Simple form with app branding
- On success, navigate to Camera tab

### 2. Camera Screen (Home Tab)
- Full-screen camera viewfinder using Expo Camera
- "Take Photo" shutter button
- "Upload from Gallery" button (Expo ImagePicker)
- After capture/selection, navigate to Review screen with the image

### 3. Review Screen
- Displays the captured image
- Shows AI-identified details: item name, brand, category
- User selects condition from a dropdown (New, Like New, Good, Fair, Poor)
- AI-generated listing title and description (editable text fields)
- Suggested price with price range from eBay comps (editable)
- "List on eBay" button — posts the listing and navigates to Listings tab
- Loading states while AI processes

### 4. Listings Screen (Tab)
- List of all user's listings
- Each card shows: image thumbnail, title, price, status (active/sold/ended), eBay link
- Pull-to-refresh

### 5. Settings Screen (Tab)
- Connect/disconnect eBay account (OAuth flow)
- eBay connection status indicator
- Log out button

## API Endpoints

### `POST /api/identify`
- **Input**: Image file (multipart form data)
- **Process**: Upload image to Cloudinary, send URL to Claude Vision API
- **Output**: `{ name, brand, category, suggestedCondition, imageUrl }`

### `POST /api/price`
- **Input**: `{ name, brand, category }`
- **Process**: Query eBay Browse API for recently sold items matching the query. Send comp data to Claude to analyze and suggest a price range.
- **Output**: `{ suggestedPrice, priceRange: { low, high }, compsCount }`

### `POST /api/generate-listing`
- **Input**: `{ name, brand, category, condition }`
- **Process**: Claude generates an optimized listing title (max 80 chars) and description
- **Output**: `{ title, description }`

### `POST /api/list/ebay`
- **Input**: `{ title, description, price, condition, category, imageUrl, userId }`
- **Process**: Use stored eBay OAuth token to call eBay Inventory API (the modern RESTful approach — create inventory item, then create offer, then publish). Save listing record to Supabase.
- **Output**: `{ listingId, ebayUrl, status }`

### `GET /api/listings`
- **Input**: userId (from auth header)
- **Process**: Query Supabase for user's listings
- **Output**: `[{ id, title, price, status, imageUrl, ebayUrl, createdAt }]`

### `GET /api/auth/ebay` + `GET /api/auth/ebay/callback`
- OAuth 2.0 authorization code flow with eBay
- Stores encrypted access/refresh tokens in Supabase

## Database Schema

### `listings` table
| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key, default gen_random_uuid() |
| user_id | uuid | FK to auth.users |
| title | text | Listing title |
| description | text | Listing description |
| price | decimal(10,2) | Listed price |
| category | text | Item category |
| condition | text | New, Like New, Good, Fair, Poor |
| brand | text | Nullable |
| image_url | text | Cloudinary URL |
| ebay_listing_id | text | Nullable, set after listing posted |
| ebay_url | text | Nullable, link to live listing |
| status | text | draft, active, sold, ended |
| created_at | timestamptz | Default now() |

### `ebay_tokens` table
| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| user_id | uuid | FK to auth.users, unique |
| access_token | text | Encrypted |
| refresh_token | text | Encrypted |
| expires_at | timestamptz | Token expiry |
| created_at | timestamptz | Default now() |

## UI Design Direction

- Clean, modern mobile UI — dark or light mode with strong card-based layout
- Use 21st.dev Magic MCP components for polished buttons, cards, inputs, and loading states
- Bottom tab navigation: Camera (home), Listings, Settings
- Primary accent color: bold blue or teal (conveys trust for a selling app)
- Large touch targets, minimal text, image-forward design

## Error Handling

- Network errors: show retry button with error message
- AI identification failure: allow user to manually enter item details
- eBay listing failure: save as "draft" status, let user retry
- eBay token expired: prompt user to re-authenticate in Settings

## Security Considerations

- eBay OAuth tokens encrypted at rest in Supabase
- API routes validate Supabase JWT auth token on every request
- Image uploads validated for file type and size (max 10MB)
- No secrets stored on the mobile client — all API keys live in Vercel env vars

## Out of Scope (Phase 2+)

- Additional marketplaces (Etsy, Facebook, Depop, Poshmark)
- Sales notifications and webhooks
- Pricing analytics
- AI condition detection from photos
- Bulk upload mode
- Web dashboard
- Push notifications
