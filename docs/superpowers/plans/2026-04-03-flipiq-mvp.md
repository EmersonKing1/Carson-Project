# FlipIQ MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a mobile app (iOS + Android) where users photograph an item, AI identifies it and suggests a price from eBay comps, then lists it on eBay with AI-written copy.

**Architecture:** Two projects — an Expo React Native app (`flipiq-mobile/`) for the mobile client and a Next.js API-only app (`flipiq-api/`) deployed on Vercel for the backend. Supabase provides auth and database. Claude API handles vision + text. Cloudinary hosts images. eBay Browse + Inventory APIs handle marketplace integration.

**Tech Stack:** Expo (React Native + Expo Router), Next.js API routes (Vercel), Supabase (PostgreSQL + Auth), Claude API (Vision + text), Cloudinary, eBay APIs, TypeScript throughout.

---

## File Structure

### `flipiq-mobile/` (Expo React Native)

```
flipiq-mobile/
  app/
    _layout.tsx                  # Root layout — auth gate
    (auth)/
      _layout.tsx                # Stack layout for auth screens
      login.tsx                  # Email/password login + signup
    (tabs)/
      _layout.tsx                # Tab bar: Camera, Listings, Settings
      index.tsx                  # Camera screen (home tab)
      listings.tsx               # User's listings
      settings.tsx               # eBay connect, logout
    review.tsx                   # Review AI results + list (stack push)
  components/
    ItemCard.tsx                 # Listing card for listings screen
    ConditionPicker.tsx          # Condition dropdown
    LoadingOverlay.tsx           # Full-screen loading spinner
  lib/
    supabase.ts                  # Supabase client init + session management
    api.ts                       # Typed fetch wrapper for Vercel API
  app.json                       # Expo config
  package.json
  tsconfig.json
```

### `flipiq-api/` (Next.js on Vercel)

```
flipiq-api/
  app/
    api/
      identify/
        route.ts                 # POST: image → Cloudinary → Claude Vision
      price/
        route.ts                 # POST: item details → eBay comps → Claude pricing
      generate-listing/
        route.ts                 # POST: item details → Claude title + description
      list/
        ebay/
          route.ts               # POST: 3-step eBay Inventory API listing
      listings/
        route.ts                 # GET: user's listings from Supabase
      auth/
        ebay/
          route.ts               # GET: redirect to eBay OAuth consent
          callback/
            route.ts             # GET: exchange code, store tokens
  lib/
    auth.ts                      # Supabase JWT verification
    claude.ts                    # Anthropic SDK wrapper
    cloudinary.ts                # Cloudinary upload helper
    ebay.ts                      # eBay API client (Browse, Inventory, OAuth)
    crypto.ts                    # AES-256-GCM encrypt/decrypt for tokens
    supabase-admin.ts            # Supabase service-role client
  next.config.ts
  package.json
  tsconfig.json
```

---

## Task 1: Scaffold Expo Mobile App

**Files:**
- Create: `flipiq-mobile/` (entire scaffolded project)
- Modify: `flipiq-mobile/app.json`, `flipiq-mobile/package.json`

- [ ] **Step 1: Create Expo project**

```bash
cd "c:/Users/emkin/OneDrive/Carson's Project"
npx create-expo-app@latest flipiq-mobile --template tabs
```

- [ ] **Step 2: Install mobile dependencies**

```bash
cd flipiq-mobile
npx expo install expo-image-picker expo-secure-store expo-web-browser @supabase/supabase-js
npm install react-native-url-polyfill
```

- [ ] **Step 3: Update app.json with FlipIQ branding**

Replace the app name and slug in `flipiq-mobile/app.json`:

```json
{
  "expo": {
    "name": "FlipIQ",
    "slug": "flipiq",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "scheme": "flipiq",
    "userInterfaceStyle": "automatic",
    "newArchEnabled": true,
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "com.flipiq.app",
      "infoPlist": {
        "NSCameraUsageDescription": "FlipIQ needs camera access to photograph items for listing",
        "NSPhotoLibraryUsageDescription": "FlipIQ needs photo library access to select items for listing"
      }
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.flipiq.app",
      "permissions": ["android.permission.CAMERA"]
    },
    "plugins": [
      "expo-router",
      [
        "expo-image-picker",
        {
          "photosPermission": "FlipIQ needs photo library access to select items for listing",
          "cameraPermission": "FlipIQ needs camera access to photograph items for listing"
        }
      ],
      "expo-secure-store"
    ]
  }
}
```

- [ ] **Step 4: Verify the app runs**

```bash
npx expo start
```

Press `w` for web preview to verify it boots. Then Ctrl+C.

- [ ] **Step 5: Commit**

```bash
git add flipiq-mobile/
git commit -m "feat: scaffold Expo mobile app with dependencies"
```

---

## Task 2: Scaffold Next.js API Backend

**Files:**
- Create: `flipiq-api/` (entire scaffolded project)

- [ ] **Step 1: Create Next.js project**

```bash
cd "c:/Users/emkin/OneDrive/Carson's Project"
npx create-next-app@latest flipiq-api --ts --eslint --app --src=no --import-alias="@/*" --turbopack
```

When prompted: No to Tailwind (API only), No to src directory.

- [ ] **Step 2: Install API dependencies**

```bash
cd flipiq-api
npm install @anthropic-ai/sdk @supabase/supabase-js cloudinary jose
```

- [ ] **Step 3: Remove unnecessary frontend files**

Delete the default page and layout since this is API-only:

```bash
rm app/page.tsx app/layout.tsx app/globals.css app/favicon.ico 2>/dev/null
```

Create a minimal root layout (required by Next.js even for API-only):

Write `flipiq-api/app/layout.tsx`:
```typescript
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html><body>{children}</body></html>;
}
```

Write `flipiq-api/app/page.tsx`:
```typescript
export default function Home() {
  return <div>FlipIQ API</div>;
}
```

- [ ] **Step 4: Create .env.local template**

Write `flipiq-api/.env.local.example`:
```
ANTHROPIC_API_KEY=
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_PROJECT_ID=
EBAY_CLIENT_ID=
EBAY_CLIENT_SECRET=
EBAY_REDIRECT_URI=
EBAY_ENVIRONMENT=SANDBOX
CLOUDINARY_URL=
EBAY_TOKEN_ENCRYPTION_KEY=
```

- [ ] **Step 5: Verify the API boots**

```bash
cd flipiq-api
npm run dev
```

Verify it starts on localhost:3000. Then Ctrl+C.

- [ ] **Step 6: Commit**

```bash
git add flipiq-api/
git commit -m "feat: scaffold Next.js API backend with dependencies"
```

---

## Task 3: Supabase Database Schema

**Files:**
- Create: `flipiq-api/supabase/schema.sql`

- [ ] **Step 1: Write the schema SQL**

Write `flipiq-api/supabase/schema.sql`:
```sql
-- FlipIQ MVP Database Schema
-- Run this in the Supabase SQL Editor

-- Listings table
CREATE TABLE public.listings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  category TEXT,
  condition TEXT CHECK (condition IN ('New', 'Like New', 'Good', 'Fair', 'Poor')),
  brand TEXT,
  image_url TEXT NOT NULL,
  ebay_listing_id TEXT,
  ebay_url TEXT,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'active', 'sold', 'ended')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Row Level Security for listings
ALTER TABLE public.listings ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own listings"
  ON public.listings FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert their own listings"
  ON public.listings FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own listings"
  ON public.listings FOR UPDATE
  USING (auth.uid() = user_id);

-- eBay OAuth tokens (encrypted, service-role access only)
CREATE TABLE public.ebay_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL UNIQUE REFERENCES auth.users(id) ON DELETE CASCADE,
  access_token_encrypted TEXT NOT NULL,
  refresh_token_encrypted TEXT NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  scopes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- No RLS policies = only service role key can access
ALTER TABLE public.ebay_tokens ENABLE ROW LEVEL SECURITY;

-- Index for fast listing lookups by user
CREATE INDEX idx_listings_user_id ON public.listings(user_id);
CREATE INDEX idx_listings_status ON public.listings(status);
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-api/supabase/
git commit -m "feat: add Supabase database schema for listings and eBay tokens"
```

> **Manual step:** Run this SQL in the Supabase dashboard SQL Editor after creating a Supabase project.

---

## Task 4: API Shared Libraries

**Files:**
- Create: `flipiq-api/lib/auth.ts`
- Create: `flipiq-api/lib/supabase-admin.ts`
- Create: `flipiq-api/lib/claude.ts`
- Create: `flipiq-api/lib/cloudinary.ts`
- Create: `flipiq-api/lib/crypto.ts`
- Create: `flipiq-api/lib/ebay.ts`

- [ ] **Step 1: Write Supabase admin client**

Write `flipiq-api/lib/supabase-admin.ts`:
```typescript
import { createClient } from '@supabase/supabase-js';

export const supabaseAdmin = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
);
```

- [ ] **Step 2: Write auth middleware**

Write `flipiq-api/lib/auth.ts`:
```typescript
import { jwtVerify, createRemoteJWKSet } from 'jose';
import { NextRequest } from 'next/server';

const JWKS = createRemoteJWKSet(
  new URL(
    `${process.env.SUPABASE_URL}/auth/v1/.well-known/jwks.json`
  )
);

export async function withAuth(
  request: NextRequest,
  handler: (req: NextRequest, userId: string) => Promise<Response>
): Promise<Response> {
  const token = request.headers.get('authorization')?.replace('Bearer ', '');
  if (!token) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }
  try {
    const { payload } = await jwtVerify(token, JWKS);
    return handler(request, payload.sub as string);
  } catch {
    return Response.json({ error: 'Invalid token' }, { status: 401 });
  }
}
```

- [ ] **Step 3: Write Claude API wrapper**

Write `flipiq-api/lib/claude.ts`:
```typescript
import Anthropic from '@anthropic-ai/sdk';

export const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY!,
});

export async function identifyItem(imageUrl: string) {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-5-20250514',
    max_tokens: 1024,
    messages: [
      {
        role: 'user',
        content: [
          {
            type: 'image',
            source: { type: 'url', url: imageUrl },
          },
          {
            type: 'text',
            text: `You are an expert product identifier for eBay resale. Analyze this image and identify the item. Be specific about brand, model, size, color, and any distinguishing features. If you cannot confidently identify something, use null.

Return JSON with these fields:
- name: specific item name (e.g. "Nike Air Max 90 White")
- brand: brand name or null
- category: eBay-style category (e.g. "Athletic Shoes")
- suggestedCondition: one of "New", "Like New", "Good", "Fair", "Poor"
- keyFeatures: array of notable features for the listing
- searchKeywords: optimal eBay search query for finding comparable items
- confidence: "high", "medium", or "low"`,
          },
        ],
      },
    ],
  });

  const textBlock = response.content.find((b) => b.type === 'text');
  if (!textBlock || textBlock.type !== 'text') {
    throw new Error('No text response from Claude');
  }

  // Parse JSON from response (Claude may wrap in markdown code block)
  let jsonStr = textBlock.text;
  const match = jsonStr.match(/```(?:json)?\s*([\s\S]*?)```/);
  if (match) jsonStr = match[1];

  return JSON.parse(jsonStr.trim());
}

export async function suggestPrice(
  itemName: string,
  comps: { title: string; price: number }[]
) {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-5-20250514',
    max_tokens: 512,
    messages: [
      {
        role: 'user',
        content: `You are a pricing expert for eBay resale. Based on these current active eBay listings for "${itemName}", suggest a competitive selling price. Note that actual sold prices are typically 10-20% below active listing prices.

Comparable listings:
${comps.map((c) => `- ${c.title}: $${c.price}`).join('\n')}

Return JSON with:
- suggestedPrice: number (your recommended list price in USD)
- priceRange: { low: number, high: number }
- reasoning: one sentence explaining the price`,
      },
    ],
  });

  const textBlock = response.content.find((b) => b.type === 'text');
  if (!textBlock || textBlock.type !== 'text') {
    throw new Error('No text response from Claude');
  }

  let jsonStr = textBlock.text;
  const match = jsonStr.match(/```(?:json)?\s*([\s\S]*?)```/);
  if (match) jsonStr = match[1];

  return JSON.parse(jsonStr.trim());
}

export async function generateListingCopy(
  name: string,
  brand: string | null,
  category: string,
  condition: string,
  keyFeatures: string[]
) {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-5-20250514',
    max_tokens: 1024,
    messages: [
      {
        role: 'user',
        content: `Write an eBay listing for this item:
- Name: ${name}
- Brand: ${brand || 'Unknown'}
- Category: ${category}
- Condition: ${condition}
- Key Features: ${keyFeatures.join(', ')}

Return JSON with:
- title: eBay listing title (max 80 characters, keyword-rich for search)
- description: HTML description for eBay (2-3 paragraphs, professional, highlights key features and condition)`,
      },
    ],
  });

  const textBlock = response.content.find((b) => b.type === 'text');
  if (!textBlock || textBlock.type !== 'text') {
    throw new Error('No text response from Claude');
  }

  let jsonStr = textBlock.text;
  const match = jsonStr.match(/```(?:json)?\s*([\s\S]*?)```/);
  if (match) jsonStr = match[1];

  return JSON.parse(jsonStr.trim());
}
```

- [ ] **Step 4: Write Cloudinary upload helper**

Write `flipiq-api/lib/cloudinary.ts`:
```typescript
import { v2 as cloudinary } from 'cloudinary';

cloudinary.config({ secure: true });

export async function uploadToCloudinary(
  buffer: Buffer,
  filename: string
): Promise<{ url: string; publicId: string }> {
  const result = await new Promise<any>((resolve, reject) => {
    cloudinary.uploader
      .upload_stream(
        {
          folder: 'flipiq/listings',
          public_id: filename,
          resource_type: 'image',
          transformation: [
            { width: 1600, height: 1600, crop: 'limit' },
            { quality: 'auto', fetch_format: 'auto' },
          ],
        },
        (error, result) => {
          if (error) return reject(error);
          resolve(result);
        }
      )
      .end(buffer);
  });

  return {
    url: result.secure_url,
    publicId: result.public_id,
  };
}
```

- [ ] **Step 5: Write token encryption helpers**

Write `flipiq-api/lib/crypto.ts`:
```typescript
import { randomBytes, createCipheriv, createDecipheriv } from 'crypto';

const ALGORITHM = 'aes-256-gcm';

function getKey(): Buffer {
  const key = process.env.EBAY_TOKEN_ENCRYPTION_KEY!;
  return Buffer.from(key, 'hex');
}

export function encrypt(text: string): string {
  const iv = randomBytes(16);
  const cipher = createCipheriv(ALGORITHM, getKey(), iv);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  const authTag = cipher.getAuthTag().toString('hex');
  return `${iv.toString('hex')}:${authTag}:${encrypted}`;
}

export function decrypt(encryptedText: string): string {
  const [ivHex, authTagHex, encrypted] = encryptedText.split(':');
  const iv = Buffer.from(ivHex, 'hex');
  const authTag = Buffer.from(authTagHex, 'hex');
  const decipher = createDecipheriv(ALGORITHM, getKey(), iv);
  decipher.setAuthTag(authTag);
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
}
```

- [ ] **Step 6: Write eBay API client**

Write `flipiq-api/lib/ebay.ts`:
```typescript
import { supabaseAdmin } from './supabase-admin';
import { encrypt, decrypt } from './crypto';

const EBAY_API_BASE =
  process.env.EBAY_ENVIRONMENT === 'PRODUCTION'
    ? 'https://api.ebay.com'
    : 'https://api.sandbox.ebay.com';

const EBAY_AUTH_BASE =
  process.env.EBAY_ENVIRONMENT === 'PRODUCTION'
    ? 'https://auth.ebay.com'
    : 'https://auth.sandbox.ebay.com';

// --- OAuth helpers ---

export function getEbayConsentUrl(state: string): string {
  const scopes = [
    'https://api.ebay.com/oauth/api_scope/sell.inventory',
    'https://api.ebay.com/oauth/api_scope/sell.account',
  ].join(' ');

  const params = new URLSearchParams({
    client_id: process.env.EBAY_CLIENT_ID!,
    redirect_uri: process.env.EBAY_REDIRECT_URI!,
    response_type: 'code',
    scope: scopes,
    state,
  });

  return `${EBAY_AUTH_BASE}/oauth2/authorize?${params}`;
}

export async function exchangeCodeForTokens(code: string) {
  const credentials = Buffer.from(
    `${process.env.EBAY_CLIENT_ID}:${process.env.EBAY_CLIENT_SECRET}`
  ).toString('base64');

  const response = await fetch(
    `${EBAY_API_BASE}/identity/v1/oauth2/token`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        Authorization: `Basic ${credentials}`,
      },
      body: new URLSearchParams({
        grant_type: 'authorization_code',
        code,
        redirect_uri: process.env.EBAY_REDIRECT_URI!,
      }),
    }
  );

  if (!response.ok) {
    const err = await response.text();
    throw new Error(`eBay token exchange failed: ${err}`);
  }

  return response.json();
}

export async function refreshEbayToken(refreshToken: string) {
  const credentials = Buffer.from(
    `${process.env.EBAY_CLIENT_ID}:${process.env.EBAY_CLIENT_SECRET}`
  ).toString('base64');

  const scopes = [
    'https://api.ebay.com/oauth/api_scope/sell.inventory',
    'https://api.ebay.com/oauth/api_scope/sell.account',
  ].join(' ');

  const response = await fetch(
    `${EBAY_API_BASE}/identity/v1/oauth2/token`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        Authorization: `Basic ${credentials}`,
      },
      body: new URLSearchParams({
        grant_type: 'refresh_token',
        refresh_token: refreshToken,
        scope: scopes,
      }),
    }
  );

  if (!response.ok) {
    throw new Error('eBay token refresh failed');
  }

  return response.json();
}

// --- Store/retrieve tokens ---

export async function storeEbayTokens(
  userId: string,
  accessToken: string,
  refreshToken: string,
  expiresIn: number
) {
  const expiresAt = new Date(Date.now() + expiresIn * 1000).toISOString();

  const { error } = await supabaseAdmin
    .from('ebay_tokens')
    .upsert({
      user_id: userId,
      access_token_encrypted: encrypt(accessToken),
      refresh_token_encrypted: encrypt(refreshToken),
      expires_at: expiresAt,
      updated_at: new Date().toISOString(),
    }, { onConflict: 'user_id' });

  if (error) throw error;
}

export async function getEbayAccessToken(userId: string): Promise<string> {
  const { data, error } = await supabaseAdmin
    .from('ebay_tokens')
    .select('*')
    .eq('user_id', userId)
    .single();

  if (error || !data) throw new Error('eBay account not connected');

  // Check if token is expired (with 5 min buffer)
  if (new Date(data.expires_at) < new Date(Date.now() + 5 * 60 * 1000)) {
    const refreshToken = decrypt(data.refresh_token_encrypted);
    const tokens = await refreshEbayToken(refreshToken);
    await storeEbayTokens(userId, tokens.access_token, tokens.refresh_token, tokens.expires_in);
    return tokens.access_token;
  }

  return decrypt(data.access_token_encrypted);
}

// --- Application token for Browse API ---

let appToken: { token: string; expires: number } | null = null;

export async function getEbayAppToken(): Promise<string> {
  if (appToken && appToken.expires > Date.now()) {
    return appToken.token;
  }

  const credentials = Buffer.from(
    `${process.env.EBAY_CLIENT_ID}:${process.env.EBAY_CLIENT_SECRET}`
  ).toString('base64');

  const response = await fetch(
    `${EBAY_API_BASE}/identity/v1/oauth2/token`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        Authorization: `Basic ${credentials}`,
      },
      body: new URLSearchParams({
        grant_type: 'client_credentials',
        scope: 'https://api.ebay.com/oauth/api_scope',
      }),
    }
  );

  if (!response.ok) throw new Error('Failed to get eBay app token');

  const data = await response.json();
  appToken = {
    token: data.access_token,
    expires: Date.now() + data.expires_in * 1000 - 60000,
  };
  return appToken.token;
}

// --- Browse API ---

export async function searchEbayComps(
  keywords: string
): Promise<{ title: string; price: number }[]> {
  const token = await getEbayAppToken();

  const params = new URLSearchParams({
    q: keywords,
    limit: '20',
    sort: 'newlyListed',
  });

  const response = await fetch(
    `${EBAY_API_BASE}/buy/browse/v1/item_summary/search?${params}`,
    {
      headers: {
        Authorization: `Bearer ${token}`,
        'X-EBAY-C-MARKETPLACE-ID': 'EBAY_US',
      },
    }
  );

  if (!response.ok) {
    const err = await response.text();
    throw new Error(`eBay search failed: ${err}`);
  }

  const data = await response.json();
  if (!data.itemSummaries) return [];

  return data.itemSummaries.map((item: any) => ({
    title: item.title,
    price: parseFloat(item.price?.value || '0'),
  }));
}

// --- Inventory API (3-step listing) ---

export async function createEbayListing(
  userId: string,
  listing: {
    title: string;
    description: string;
    price: number;
    condition: string;
    imageUrl: string;
    brand: string | null;
    category: string;
  }
): Promise<{ listingId: string; ebayUrl: string }> {
  const token = await getEbayAccessToken(userId);
  const sku = `FLIPIQ-${Date.now()}`;

  const conditionMap: Record<string, string> = {
    'New': 'NEW',
    'Like New': 'LIKE_NEW',
    'Good': 'USED_GOOD',
    'Fair': 'USED_ACCEPTABLE',
    'Poor': 'FOR_PARTS_OR_NOT_WORKING',
  };

  // Step 1: Create inventory item
  const inventoryRes = await fetch(
    `${EBAY_API_BASE}/sell/inventory/v1/inventory_item/${sku}`,
    {
      method: 'PUT',
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json',
        'Content-Language': 'en-US',
      },
      body: JSON.stringify({
        product: {
          title: listing.title,
          description: listing.description,
          imageUrls: [listing.imageUrl],
          aspects: listing.brand ? { Brand: [listing.brand] } : undefined,
        },
        condition: conditionMap[listing.condition] || 'USED_GOOD',
        availability: {
          shipToLocationAvailability: { quantity: 1 },
        },
      }),
    }
  );

  if (!inventoryRes.ok) {
    const err = await inventoryRes.text();
    throw new Error(`eBay inventory item creation failed: ${err}`);
  }

  // Step 2: Create offer
  // Note: categoryId and listing policies need to be configured per seller
  // For MVP, we use a generic category. In production, use eBay's taxonomy API.
  const offerRes = await fetch(
    `${EBAY_API_BASE}/sell/inventory/v1/offer`,
    {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json',
        'Content-Language': 'en-US',
      },
      body: JSON.stringify({
        sku,
        marketplaceId: 'EBAY_US',
        format: 'FIXED_PRICE',
        availableQuantity: 1,
        pricingSummary: {
          price: { currency: 'USD', value: listing.price.toFixed(2) },
        },
      }),
    }
  );

  if (!offerRes.ok) {
    const err = await offerRes.text();
    throw new Error(`eBay offer creation failed: ${err}`);
  }

  const offerData = await offerRes.json();
  const offerId = offerData.offerId;

  // Step 3: Publish offer
  const publishRes = await fetch(
    `${EBAY_API_BASE}/sell/inventory/v1/offer/${offerId}/publish`,
    {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json',
      },
    }
  );

  if (!publishRes.ok) {
    const err = await publishRes.text();
    throw new Error(`eBay publish failed: ${err}`);
  }

  const publishData = await publishRes.json();
  const listingId = publishData.listingId;
  const ebayUrl =
    process.env.EBAY_ENVIRONMENT === 'PRODUCTION'
      ? `https://www.ebay.com/itm/${listingId}`
      : `https://sandbox.ebay.com/itm/${listingId}`;

  return { listingId, ebayUrl };
}
```

- [ ] **Step 7: Commit**

```bash
git add flipiq-api/lib/
git commit -m "feat: add shared API libraries (auth, claude, cloudinary, ebay, crypto)"
```

---

## Task 5: API Route — Identify Item

**Files:**
- Create: `flipiq-api/app/api/identify/route.ts`

- [ ] **Step 1: Write the identify route**

Write `flipiq-api/app/api/identify/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { withAuth } from '@/lib/auth';
import { uploadToCloudinary } from '@/lib/cloudinary';
import { identifyItem } from '@/lib/claude';

export async function POST(request: NextRequest) {
  return withAuth(request, async (req, userId) => {
    const formData = await req.formData();
    const imageFile = formData.get('image') as File | null;

    if (!imageFile) {
      return Response.json({ error: 'No image provided' }, { status: 400 });
    }

    if (imageFile.size > 10 * 1024 * 1024) {
      return Response.json({ error: 'Image too large (max 10MB)' }, { status: 400 });
    }

    const buffer = Buffer.from(await imageFile.arrayBuffer());
    const filename = `item-${userId}-${Date.now()}`;

    const { url: imageUrl } = await uploadToCloudinary(buffer, filename);
    const itemData = await identifyItem(imageUrl);

    return Response.json({ ...itemData, imageUrl });
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-api/app/api/identify/
git commit -m "feat: add /api/identify route (Cloudinary upload + Claude Vision)"
```

---

## Task 6: API Route — Price Suggestion

**Files:**
- Create: `flipiq-api/app/api/price/route.ts`

- [ ] **Step 1: Write the price route**

Write `flipiq-api/app/api/price/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { withAuth } from '@/lib/auth';
import { searchEbayComps } from '@/lib/ebay';
import { suggestPrice } from '@/lib/claude';

export async function POST(request: NextRequest) {
  return withAuth(request, async (req) => {
    const { searchKeywords, name } = await req.json();

    if (!searchKeywords) {
      return Response.json({ error: 'searchKeywords required' }, { status: 400 });
    }

    const comps = await searchEbayComps(searchKeywords);

    if (comps.length === 0) {
      return Response.json({
        suggestedPrice: null,
        priceRange: null,
        compsCount: 0,
        reasoning: 'No comparable listings found on eBay',
      });
    }

    const pricing = await suggestPrice(name || searchKeywords, comps);

    return Response.json({
      ...pricing,
      compsCount: comps.length,
    });
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-api/app/api/price/
git commit -m "feat: add /api/price route (eBay comps + Claude pricing)"
```

---

## Task 7: API Route — Generate Listing Copy

**Files:**
- Create: `flipiq-api/app/api/generate-listing/route.ts`

- [ ] **Step 1: Write the generate-listing route**

Write `flipiq-api/app/api/generate-listing/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { withAuth } from '@/lib/auth';
import { generateListingCopy } from '@/lib/claude';

export async function POST(request: NextRequest) {
  return withAuth(request, async (req) => {
    const { name, brand, category, condition, keyFeatures } = await req.json();

    if (!name || !category || !condition) {
      return Response.json(
        { error: 'name, category, and condition are required' },
        { status: 400 }
      );
    }

    const listing = await generateListingCopy(
      name,
      brand || null,
      category,
      condition,
      keyFeatures || []
    );

    return Response.json(listing);
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-api/app/api/generate-listing/
git commit -m "feat: add /api/generate-listing route (Claude listing copy)"
```

---

## Task 8: API Route — eBay OAuth

**Files:**
- Create: `flipiq-api/app/api/auth/ebay/route.ts`
- Create: `flipiq-api/app/api/auth/ebay/callback/route.ts`

- [ ] **Step 1: Write the eBay OAuth redirect route**

Write `flipiq-api/app/api/auth/ebay/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { getEbayConsentUrl } from '@/lib/ebay';

export async function GET(request: NextRequest) {
  const userId = request.nextUrl.searchParams.get('userId');
  if (!userId) {
    return Response.json({ error: 'userId required' }, { status: 400 });
  }

  // Use userId as state for CSRF protection + user identification
  const consentUrl = getEbayConsentUrl(userId);
  return Response.redirect(consentUrl);
}
```

- [ ] **Step 2: Write the eBay OAuth callback route**

Write `flipiq-api/app/api/auth/ebay/callback/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { exchangeCodeForTokens, storeEbayTokens } from '@/lib/ebay';

export async function GET(request: NextRequest) {
  const code = request.nextUrl.searchParams.get('code');
  const state = request.nextUrl.searchParams.get('state'); // userId

  if (!code || !state) {
    return Response.json({ error: 'Missing code or state' }, { status: 400 });
  }

  const userId = state;

  const tokens = await exchangeCodeForTokens(code);

  await storeEbayTokens(
    userId,
    tokens.access_token,
    tokens.refresh_token,
    tokens.expires_in
  );

  // Redirect back to app with success
  return Response.redirect('flipiq://settings?ebay=connected');
}
```

- [ ] **Step 3: Commit**

```bash
git add flipiq-api/app/api/auth/
git commit -m "feat: add eBay OAuth redirect and callback routes"
```

---

## Task 9: API Route — List on eBay

**Files:**
- Create: `flipiq-api/app/api/list/ebay/route.ts`

- [ ] **Step 1: Write the eBay listing route**

Write `flipiq-api/app/api/list/ebay/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { withAuth } from '@/lib/auth';
import { createEbayListing } from '@/lib/ebay';
import { supabaseAdmin } from '@/lib/supabase-admin';

export async function POST(request: NextRequest) {
  return withAuth(request, async (req, userId) => {
    const { title, description, price, condition, category, brand, imageUrl } =
      await req.json();

    if (!title || !description || !price || !condition || !imageUrl) {
      return Response.json({ error: 'Missing required fields' }, { status: 400 });
    }

    // Post to eBay
    const { listingId, ebayUrl } = await createEbayListing(userId, {
      title,
      description,
      price,
      condition,
      imageUrl,
      brand: brand || null,
      category: category || '',
    });

    // Save to database
    const { data, error } = await supabaseAdmin
      .from('listings')
      .insert({
        user_id: userId,
        title,
        description,
        price,
        condition,
        category,
        brand,
        image_url: imageUrl,
        ebay_listing_id: listingId,
        ebay_url: ebayUrl,
        status: 'active',
      })
      .select()
      .single();

    if (error) throw error;

    return Response.json({
      id: data.id,
      listingId,
      ebayUrl,
      status: 'active',
    });
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-api/app/api/list/
git commit -m "feat: add /api/list/ebay route (eBay Inventory API listing)"
```

---

## Task 10: API Route — Get Listings

**Files:**
- Create: `flipiq-api/app/api/listings/route.ts`

- [ ] **Step 1: Write the listings route**

Write `flipiq-api/app/api/listings/route.ts`:
```typescript
import { NextRequest } from 'next/server';
import { withAuth } from '@/lib/auth';
import { supabaseAdmin } from '@/lib/supabase-admin';

export async function GET(request: NextRequest) {
  return withAuth(request, async (req, userId) => {
    const { data, error } = await supabaseAdmin
      .from('listings')
      .select('*')
      .eq('user_id', userId)
      .order('created_at', { ascending: false });

    if (error) throw error;

    return Response.json(data);
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-api/app/api/listings/
git commit -m "feat: add /api/listings route"
```

---

## Task 11: Mobile — Supabase Client + API Wrapper

**Files:**
- Create: `flipiq-mobile/lib/supabase.ts`
- Create: `flipiq-mobile/lib/api.ts`

- [ ] **Step 1: Write Supabase client**

Write `flipiq-mobile/lib/supabase.ts`:
```typescript
import 'react-native-url-polyfill/auto';
import { createClient } from '@supabase/supabase-js';
import * as SecureStore from 'expo-secure-store';

const ExpoSecureStoreAdapter = {
  getItem: (key: string) => SecureStore.getItemAsync(key),
  setItem: (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
};

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: ExpoSecureStoreAdapter,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

- [ ] **Step 2: Write API wrapper**

Write `flipiq-mobile/lib/api.ts`:
```typescript
import { supabase } from './supabase';

const API_BASE = process.env.EXPO_PUBLIC_API_URL!;

async function getAuthHeaders(): Promise<Record<string, string>> {
  const { data } = await supabase.auth.getSession();
  const token = data.session?.access_token;
  if (!token) throw new Error('Not authenticated');
  return {
    Authorization: `Bearer ${token}`,
  };
}

export async function identifyItem(imageUri: string) {
  const headers = await getAuthHeaders();
  const formData = new FormData();

  const response = await fetch(imageUri);
  const blob = await response.blob();
  formData.append('image', blob, 'photo.jpg');

  const res = await fetch(`${API_BASE}/api/identify`, {
    method: 'POST',
    headers,
    body: formData,
  });

  if (!res.ok) throw new Error('Failed to identify item');
  return res.json();
}

export async function getPrice(searchKeywords: string, name: string) {
  const headers = await getAuthHeaders();

  const res = await fetch(`${API_BASE}/api/price`, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify({ searchKeywords, name }),
  });

  if (!res.ok) throw new Error('Failed to get price');
  return res.json();
}

export async function generateListing(
  name: string,
  brand: string | null,
  category: string,
  condition: string,
  keyFeatures: string[]
) {
  const headers = await getAuthHeaders();

  const res = await fetch(`${API_BASE}/api/generate-listing`, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, brand, category, condition, keyFeatures }),
  });

  if (!res.ok) throw new Error('Failed to generate listing');
  return res.json();
}

export async function listOnEbay(listing: {
  title: string;
  description: string;
  price: number;
  condition: string;
  category: string;
  brand: string | null;
  imageUrl: string;
}) {
  const headers = await getAuthHeaders();

  const res = await fetch(`${API_BASE}/api/list/ebay`, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify(listing),
  });

  if (!res.ok) throw new Error('Failed to list on eBay');
  return res.json();
}

export async function getListings() {
  const headers = await getAuthHeaders();

  const res = await fetch(`${API_BASE}/api/listings`, {
    method: 'GET',
    headers,
  });

  if (!res.ok) throw new Error('Failed to get listings');
  return res.json();
}
```

- [ ] **Step 3: Create .env template for mobile**

Write `flipiq-mobile/.env.example`:
```
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
EXPO_PUBLIC_API_URL=http://localhost:3000
```

- [ ] **Step 4: Commit**

```bash
git add flipiq-mobile/lib/ flipiq-mobile/.env.example
git commit -m "feat: add Supabase client and API wrapper for mobile"
```

---

## Task 12: Mobile — Shared Components

**Files:**
- Create: `flipiq-mobile/components/ItemCard.tsx`
- Create: `flipiq-mobile/components/ConditionPicker.tsx`
- Create: `flipiq-mobile/components/LoadingOverlay.tsx`

Use **21st.dev Magic MCP** to source polished component designs, then adapt them to React Native.

- [ ] **Step 1: Query Magic MCP for card component inspiration**

Use the `mcp__magic__21st_magic_component_inspiration` tool to find card and form component designs for a selling/commerce app. Adapt the best patterns to React Native.

- [ ] **Step 2: Write LoadingOverlay component**

Write `flipiq-mobile/components/LoadingOverlay.tsx`:
```typescript
import { View, ActivityIndicator, Text, StyleSheet } from 'react-native';

interface LoadingOverlayProps {
  message?: string;
}

export function LoadingOverlay({ message = 'Processing...' }: LoadingOverlayProps) {
  return (
    <View style={styles.overlay}>
      <View style={styles.card}>
        <ActivityIndicator size="large" color="#0A84FF" />
        <Text style={styles.text}>{message}</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  overlay: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: 'rgba(0,0,0,0.5)',
    justifyContent: 'center',
    alignItems: 'center',
    zIndex: 999,
  },
  card: {
    backgroundColor: '#1C1C1E',
    borderRadius: 16,
    padding: 32,
    alignItems: 'center',
    gap: 16,
  },
  text: {
    color: '#FFFFFF',
    fontSize: 16,
    fontWeight: '500',
  },
});
```

- [ ] **Step 3: Write ConditionPicker component**

Write `flipiq-mobile/components/ConditionPicker.tsx`:
```typescript
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';

const CONDITIONS = ['New', 'Like New', 'Good', 'Fair', 'Poor'] as const;

interface ConditionPickerProps {
  value: string;
  onChange: (condition: string) => void;
}

export function ConditionPicker({ value, onChange }: ConditionPickerProps) {
  return (
    <View style={styles.container}>
      <Text style={styles.label}>Condition</Text>
      <View style={styles.options}>
        {CONDITIONS.map((condition) => (
          <TouchableOpacity
            key={condition}
            style={[
              styles.option,
              value === condition && styles.optionSelected,
            ]}
            onPress={() => onChange(condition)}
          >
            <Text
              style={[
                styles.optionText,
                value === condition && styles.optionTextSelected,
              ]}
            >
              {condition}
            </Text>
          </TouchableOpacity>
        ))}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { gap: 8 },
  label: { color: '#8E8E93', fontSize: 13, fontWeight: '600', textTransform: 'uppercase' },
  options: { flexDirection: 'row', flexWrap: 'wrap', gap: 8 },
  option: {
    paddingHorizontal: 16,
    paddingVertical: 10,
    borderRadius: 20,
    backgroundColor: '#2C2C2E',
  },
  optionSelected: { backgroundColor: '#0A84FF' },
  optionText: { color: '#FFFFFF', fontSize: 14 },
  optionTextSelected: { color: '#FFFFFF', fontWeight: '600' },
});
```

- [ ] **Step 4: Write ItemCard component**

Write `flipiq-mobile/components/ItemCard.tsx`:
```typescript
import { View, Text, Image, TouchableOpacity, StyleSheet, Linking } from 'react-native';

interface ItemCardProps {
  title: string;
  price: number;
  imageUrl: string;
  status: string;
  ebayUrl?: string;
  createdAt: string;
}

export function ItemCard({ title, price, imageUrl, status, ebayUrl, createdAt }: ItemCardProps) {
  const statusColor =
    status === 'active' ? '#30D158' : status === 'sold' ? '#0A84FF' : '#8E8E93';

  return (
    <TouchableOpacity
      style={styles.card}
      onPress={() => ebayUrl && Linking.openURL(ebayUrl)}
      disabled={!ebayUrl}
    >
      <Image source={{ uri: imageUrl }} style={styles.image} />
      <View style={styles.info}>
        <Text style={styles.title} numberOfLines={2}>{title}</Text>
        <Text style={styles.price}>${price.toFixed(2)}</Text>
        <View style={styles.statusRow}>
          <View style={[styles.statusDot, { backgroundColor: statusColor }]} />
          <Text style={styles.statusText}>{status}</Text>
        </View>
      </View>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  card: {
    flexDirection: 'row',
    backgroundColor: '#1C1C1E',
    borderRadius: 12,
    overflow: 'hidden',
    marginBottom: 12,
  },
  image: { width: 100, height: 100 },
  info: { flex: 1, padding: 12, justifyContent: 'space-between' },
  title: { color: '#FFFFFF', fontSize: 15, fontWeight: '600' },
  price: { color: '#30D158', fontSize: 18, fontWeight: '700' },
  statusRow: { flexDirection: 'row', alignItems: 'center', gap: 6 },
  statusDot: { width: 8, height: 8, borderRadius: 4 },
  statusText: { color: '#8E8E93', fontSize: 13, textTransform: 'capitalize' },
});
```

- [ ] **Step 5: Commit**

```bash
git add flipiq-mobile/components/
git commit -m "feat: add shared mobile components (ItemCard, ConditionPicker, LoadingOverlay)"
```

---

## Task 13: Mobile — Auth Screen + Root Layout

**Files:**
- Create: `flipiq-mobile/app/_layout.tsx`
- Create: `flipiq-mobile/app/(auth)/_layout.tsx`
- Create: `flipiq-mobile/app/(auth)/login.tsx`

- [ ] **Step 1: Write root layout with auth gate**

Write `flipiq-mobile/app/_layout.tsx`:
```typescript
import { useEffect, useState } from 'react';
import { Stack } from 'expo-router';
import { Session } from '@supabase/supabase-js';
import { supabase } from '../lib/supabase';
import { useRouter, useSegments } from 'expo-router';

export default function RootLayout() {
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);
  const segments = useSegments();
  const router = useRouter();

  useEffect(() => {
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session);
      setLoading(false);
    });

    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setSession(session);
      }
    );

    return () => subscription.unsubscribe();
  }, []);

  useEffect(() => {
    if (loading) return;

    const inAuthGroup = segments[0] === '(auth)';

    if (!session && !inAuthGroup) {
      router.replace('/(auth)/login');
    } else if (session && inAuthGroup) {
      router.replace('/(tabs)');
    }
  }, [session, segments, loading]);

  if (loading) return null;

  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Screen name="(auth)" />
      <Stack.Screen name="(tabs)" />
      <Stack.Screen
        name="review"
        options={{
          headerShown: true,
          title: 'Review Item',
          headerStyle: { backgroundColor: '#000000' },
          headerTintColor: '#FFFFFF',
          presentation: 'modal',
        }}
      />
    </Stack>
  );
}
```

- [ ] **Step 2: Write auth group layout**

Write `flipiq-mobile/app/(auth)/_layout.tsx`:
```typescript
import { Stack } from 'expo-router';

export default function AuthLayout() {
  return (
    <Stack screenOptions={{ headerShown: false }} />
  );
}
```

- [ ] **Step 3: Write login screen**

Write `flipiq-mobile/app/(auth)/login.tsx`:
```typescript
import { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  Alert,
  KeyboardAvoidingView,
  Platform,
} from 'react-native';
import { supabase } from '../../lib/supabase';

export default function LoginScreen() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [isSignUp, setIsSignUp] = useState(false);
  const [loading, setLoading] = useState(false);

  async function handleAuth() {
    setLoading(true);
    const { error } = isSignUp
      ? await supabase.auth.signUp({ email, password })
      : await supabase.auth.signInWithPassword({ email, password });

    if (error) Alert.alert('Error', error.message);
    setLoading(false);
  }

  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <View style={styles.content}>
        <Text style={styles.logo}>FlipIQ</Text>
        <Text style={styles.subtitle}>Photo. Price. List.</Text>

        <View style={styles.form}>
          <TextInput
            style={styles.input}
            placeholder="Email"
            placeholderTextColor="#8E8E93"
            value={email}
            onChangeText={setEmail}
            keyboardType="email-address"
            autoCapitalize="none"
          />
          <TextInput
            style={styles.input}
            placeholder="Password"
            placeholderTextColor="#8E8E93"
            value={password}
            onChangeText={setPassword}
            secureTextEntry
          />
          <TouchableOpacity
            style={[styles.button, loading && styles.buttonDisabled]}
            onPress={handleAuth}
            disabled={loading}
          >
            <Text style={styles.buttonText}>
              {loading ? 'Loading...' : isSignUp ? 'Sign Up' : 'Log In'}
            </Text>
          </TouchableOpacity>
        </View>

        <TouchableOpacity onPress={() => setIsSignUp(!isSignUp)}>
          <Text style={styles.toggle}>
            {isSignUp ? 'Already have an account? Log In' : "Don't have an account? Sign Up"}
          </Text>
        </TouchableOpacity>
      </View>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000000' },
  content: { flex: 1, justifyContent: 'center', padding: 24 },
  logo: { fontSize: 48, fontWeight: '800', color: '#0A84FF', textAlign: 'center' },
  subtitle: { fontSize: 18, color: '#8E8E93', textAlign: 'center', marginBottom: 48 },
  form: { gap: 16 },
  input: {
    backgroundColor: '#1C1C1E',
    borderRadius: 12,
    padding: 16,
    fontSize: 16,
    color: '#FFFFFF',
  },
  button: {
    backgroundColor: '#0A84FF',
    borderRadius: 12,
    padding: 16,
    alignItems: 'center',
    marginTop: 8,
  },
  buttonDisabled: { opacity: 0.5 },
  buttonText: { color: '#FFFFFF', fontSize: 17, fontWeight: '600' },
  toggle: { color: '#0A84FF', textAlign: 'center', marginTop: 24, fontSize: 15 },
});
```

- [ ] **Step 4: Commit**

```bash
git add flipiq-mobile/app/_layout.tsx flipiq-mobile/app/(auth)/
git commit -m "feat: add auth screen and root layout with auth gate"
```

---

## Task 14: Mobile — Tab Layout + Camera Screen

**Files:**
- Create: `flipiq-mobile/app/(tabs)/_layout.tsx`
- Create: `flipiq-mobile/app/(tabs)/index.tsx`

- [ ] **Step 1: Write tab layout**

Write `flipiq-mobile/app/(tabs)/_layout.tsx`:
```typescript
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function TabLayout() {
  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: '#0A84FF',
        tabBarInactiveTintColor: '#8E8E93',
        tabBarStyle: {
          backgroundColor: '#1C1C1E',
          borderTopColor: '#38383A',
        },
        headerStyle: { backgroundColor: '#000000' },
        headerTintColor: '#FFFFFF',
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: 'Scan',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="camera" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="listings"
        options={{
          title: 'Listings',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="list" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{
          title: 'Settings',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="settings" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

- [ ] **Step 2: Write camera screen**

Write `flipiq-mobile/app/(tabs)/index.tsx`:
```typescript
import { View, Text, TouchableOpacity, StyleSheet, Alert } from 'react-native';
import * as ImagePicker from 'expo-image-picker';
import { useRouter } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function CameraScreen() {
  const router = useRouter();

  async function takePhoto() {
    const permission = await ImagePicker.requestCameraPermissionsAsync();
    if (!permission.granted) {
      Alert.alert('Permission needed', 'Camera access is required to photograph items.');
      return;
    }

    const result = await ImagePicker.launchCameraAsync({
      mediaTypes: ['images'],
      allowsEditing: true,
      quality: 0.8,
    });

    if (!result.canceled && result.assets[0]) {
      router.push({ pathname: '/review', params: { imageUri: result.assets[0].uri } });
    }
  }

  async function pickFromGallery() {
    const permission = await ImagePicker.requestMediaLibraryPermissionsAsync();
    if (!permission.granted) {
      Alert.alert('Permission needed', 'Photo library access is required.');
      return;
    }

    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      allowsEditing: true,
      quality: 0.8,
    });

    if (!result.canceled && result.assets[0]) {
      router.push({ pathname: '/review', params: { imageUri: result.assets[0].uri } });
    }
  }

  return (
    <View style={styles.container}>
      <View style={styles.hero}>
        <Ionicons name="camera-outline" size={80} color="#0A84FF" />
        <Text style={styles.title}>Snap & Sell</Text>
        <Text style={styles.subtitle}>
          Take a photo of any item and AI will identify it, price it, and list it on eBay.
        </Text>
      </View>

      <View style={styles.buttons}>
        <TouchableOpacity style={styles.primaryButton} onPress={takePhoto}>
          <Ionicons name="camera" size={24} color="#FFFFFF" />
          <Text style={styles.primaryText}>Take Photo</Text>
        </TouchableOpacity>

        <TouchableOpacity style={styles.secondaryButton} onPress={pickFromGallery}>
          <Ionicons name="images" size={24} color="#0A84FF" />
          <Text style={styles.secondaryText}>Choose from Gallery</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000000', padding: 24, justifyContent: 'center' },
  hero: { alignItems: 'center', gap: 12, marginBottom: 48 },
  title: { fontSize: 32, fontWeight: '800', color: '#FFFFFF' },
  subtitle: { fontSize: 16, color: '#8E8E93', textAlign: 'center', lineHeight: 22 },
  buttons: { gap: 16 },
  primaryButton: {
    backgroundColor: '#0A84FF',
    borderRadius: 16,
    padding: 18,
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
    gap: 10,
  },
  primaryText: { color: '#FFFFFF', fontSize: 18, fontWeight: '600' },
  secondaryButton: {
    backgroundColor: '#1C1C1E',
    borderRadius: 16,
    padding: 18,
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
    gap: 10,
  },
  secondaryText: { color: '#0A84FF', fontSize: 18, fontWeight: '600' },
});
```

- [ ] **Step 3: Commit**

```bash
git add flipiq-mobile/app/(tabs)/
git commit -m "feat: add tab layout and camera screen"
```

---

## Task 15: Mobile — Review Screen

**Files:**
- Create: `flipiq-mobile/app/review.tsx`

This is the most complex screen — it orchestrates the full AI pipeline.

- [ ] **Step 1: Write the review screen**

Write `flipiq-mobile/app/review.tsx`:
```typescript
import { useState, useEffect } from 'react';
import {
  View,
  Text,
  Image,
  TextInput,
  TouchableOpacity,
  ScrollView,
  StyleSheet,
  Alert,
} from 'react-native';
import { useLocalSearchParams, useRouter } from 'expo-router';
import { identifyItem, getPrice, generateListing, listOnEbay } from '../lib/api';
import { ConditionPicker } from '../components/ConditionPicker';
import { LoadingOverlay } from '../components/LoadingOverlay';

type Step = 'identifying' | 'pricing' | 'generating' | 'ready' | 'listing';

export default function ReviewScreen() {
  const { imageUri } = useLocalSearchParams<{ imageUri: string }>();
  const router = useRouter();

  const [step, setStep] = useState<Step>('identifying');
  const [loadingMessage, setLoadingMessage] = useState('Identifying item...');

  // AI results
  const [itemData, setItemData] = useState<any>(null);
  const [imageUrl, setImageUrl] = useState('');
  const [pricingData, setPricingData] = useState<any>(null);
  const [listingCopy, setListingCopy] = useState<{ title: string; description: string } | null>(null);

  // Editable fields
  const [title, setTitle] = useState('');
  const [description, setDescription] = useState('');
  const [price, setPrice] = useState('');
  const [condition, setCondition] = useState('Good');

  useEffect(() => {
    if (imageUri) runPipeline();
  }, [imageUri]);

  async function runPipeline() {
    try {
      // Step 1: Identify
      setStep('identifying');
      setLoadingMessage('AI is identifying your item...');
      const identified = await identifyItem(imageUri);
      setItemData(identified);
      setImageUrl(identified.imageUrl);
      setCondition(identified.suggestedCondition || 'Good');

      // Step 2: Price
      setStep('pricing');
      setLoadingMessage('Researching eBay prices...');
      const pricing = await getPrice(identified.searchKeywords, identified.name);
      setPricingData(pricing);
      if (pricing.suggestedPrice) {
        setPrice(pricing.suggestedPrice.toFixed(2));
      }

      // Step 3: Generate listing copy
      setStep('generating');
      setLoadingMessage('Writing your listing...');
      const copy = await generateListing(
        identified.name,
        identified.brand,
        identified.category,
        condition,
        identified.keyFeatures || []
      );
      setListingCopy(copy);
      setTitle(copy.title);
      setDescription(copy.description);

      setStep('ready');
    } catch (error: any) {
      Alert.alert('Error', error.message || 'Something went wrong');
      setStep('ready');
    }
  }

  async function handleListOnEbay() {
    if (!title || !description || !price) {
      Alert.alert('Missing fields', 'Please fill in title, description, and price.');
      return;
    }

    setStep('listing');
    setLoadingMessage('Posting to eBay...');

    try {
      const result = await listOnEbay({
        title,
        description,
        price: parseFloat(price),
        condition,
        category: itemData?.category || '',
        brand: itemData?.brand || null,
        imageUrl,
      });

      Alert.alert('Listed!', `Your item is now live on eBay.`, [
        { text: 'View Listings', onPress: () => router.replace('/(tabs)/listings') },
      ]);
    } catch (error: any) {
      Alert.alert('Listing Failed', error.message || 'Could not post to eBay. Check your eBay connection in Settings.');
      setStep('ready');
    }
  }

  const isLoading = step !== 'ready';

  return (
    <View style={styles.container}>
      {isLoading && <LoadingOverlay message={loadingMessage} />}

      <ScrollView style={styles.scroll} contentContainerStyle={styles.scrollContent}>
        {imageUri && (
          <Image source={{ uri: imageUri }} style={styles.image} />
        )}

        {itemData && (
          <View style={styles.badge}>
            <Text style={styles.badgeText}>
              {itemData.name} {itemData.confidence === 'high' ? '' : `(${itemData.confidence} confidence)`}
            </Text>
            {itemData.brand && (
              <Text style={styles.brandText}>{itemData.brand}</Text>
            )}
          </View>
        )}

        <View style={styles.form}>
          <View style={styles.field}>
            <Text style={styles.label}>Title</Text>
            <TextInput
              style={styles.input}
              value={title}
              onChangeText={setTitle}
              placeholder="Listing title"
              placeholderTextColor="#8E8E93"
            />
          </View>

          <View style={styles.field}>
            <Text style={styles.label}>Description</Text>
            <TextInput
              style={[styles.input, styles.textArea]}
              value={description}
              onChangeText={setDescription}
              placeholder="Listing description"
              placeholderTextColor="#8E8E93"
              multiline
              numberOfLines={4}
            />
          </View>

          <View style={styles.field}>
            <Text style={styles.label}>Price (USD)</Text>
            <TextInput
              style={styles.input}
              value={price}
              onChangeText={setPrice}
              placeholder="0.00"
              placeholderTextColor="#8E8E93"
              keyboardType="decimal-pad"
            />
            {pricingData?.priceRange && (
              <Text style={styles.hint}>
                Range: ${pricingData.priceRange.low} - ${pricingData.priceRange.high} ({pricingData.compsCount} comps)
              </Text>
            )}
          </View>

          <ConditionPicker value={condition} onChange={setCondition} />
        </View>

        <TouchableOpacity
          style={[styles.listButton, isLoading && styles.buttonDisabled]}
          onPress={handleListOnEbay}
          disabled={isLoading}
        >
          <Text style={styles.listButtonText}>List on eBay</Text>
        </TouchableOpacity>
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000000' },
  scroll: { flex: 1 },
  scrollContent: { padding: 16, paddingBottom: 40 },
  image: { width: '100%', height: 300, borderRadius: 12, marginBottom: 16 },
  badge: {
    backgroundColor: '#1C1C1E',
    borderRadius: 12,
    padding: 16,
    marginBottom: 16,
  },
  badgeText: { color: '#FFFFFF', fontSize: 18, fontWeight: '700' },
  brandText: { color: '#0A84FF', fontSize: 14, marginTop: 4 },
  form: { gap: 20 },
  field: { gap: 6 },
  label: { color: '#8E8E93', fontSize: 13, fontWeight: '600', textTransform: 'uppercase' },
  input: {
    backgroundColor: '#1C1C1E',
    borderRadius: 12,
    padding: 14,
    fontSize: 16,
    color: '#FFFFFF',
  },
  textArea: { minHeight: 100, textAlignVertical: 'top' },
  hint: { color: '#8E8E93', fontSize: 13, marginTop: 4 },
  listButton: {
    backgroundColor: '#30D158',
    borderRadius: 16,
    padding: 18,
    alignItems: 'center',
    marginTop: 24,
  },
  buttonDisabled: { opacity: 0.5 },
  listButtonText: { color: '#FFFFFF', fontSize: 18, fontWeight: '700' },
});
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-mobile/app/review.tsx
git commit -m "feat: add review screen with AI pipeline (identify, price, generate, list)"
```

---

## Task 16: Mobile — Listings Screen

**Files:**
- Create: `flipiq-mobile/app/(tabs)/listings.tsx`

- [ ] **Step 1: Write listings screen**

Write `flipiq-mobile/app/(tabs)/listings.tsx`:
```typescript
import { useState, useCallback } from 'react';
import { View, Text, FlatList, StyleSheet, RefreshControl } from 'react-native';
import { useFocusEffect } from 'expo-router';
import { getListings } from '../../lib/api';
import { ItemCard } from '../../components/ItemCard';

export default function ListingsScreen() {
  const [listings, setListings] = useState<any[]>([]);
  const [refreshing, setRefreshing] = useState(false);
  const [error, setError] = useState('');

  const fetchListings = useCallback(async () => {
    try {
      setError('');
      const data = await getListings();
      setListings(data);
    } catch (e: any) {
      setError(e.message || 'Failed to load listings');
    }
  }, []);

  useFocusEffect(
    useCallback(() => {
      fetchListings();
    }, [fetchListings])
  );

  async function onRefresh() {
    setRefreshing(true);
    await fetchListings();
    setRefreshing(false);
  }

  return (
    <View style={styles.container}>
      <FlatList
        data={listings}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <ItemCard
            title={item.title}
            price={item.price}
            imageUrl={item.image_url}
            status={item.status}
            ebayUrl={item.ebay_url}
            createdAt={item.created_at}
          />
        )}
        contentContainerStyle={styles.list}
        refreshControl={
          <RefreshControl
            refreshing={refreshing}
            onRefresh={onRefresh}
            tintColor="#0A84FF"
          />
        }
        ListEmptyComponent={
          <View style={styles.empty}>
            <Text style={styles.emptyTitle}>No listings yet</Text>
            <Text style={styles.emptySubtitle}>
              Take a photo to create your first listing
            </Text>
          </View>
        }
      />
      {error ? <Text style={styles.error}>{error}</Text> : null}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000000' },
  list: { padding: 16 },
  empty: { alignItems: 'center', marginTop: 100 },
  emptyTitle: { color: '#FFFFFF', fontSize: 20, fontWeight: '600' },
  emptySubtitle: { color: '#8E8E93', fontSize: 15, marginTop: 8 },
  error: { color: '#FF453A', textAlign: 'center', padding: 16 },
});
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-mobile/app/(tabs)/listings.tsx
git commit -m "feat: add listings screen with pull-to-refresh"
```

---

## Task 17: Mobile — Settings Screen

**Files:**
- Create: `flipiq-mobile/app/(tabs)/settings.tsx`

- [ ] **Step 1: Write settings screen**

Write `flipiq-mobile/app/(tabs)/settings.tsx`:
```typescript
import { View, Text, TouchableOpacity, StyleSheet, Alert, Linking } from 'react-native';
import * as WebBrowser from 'expo-web-browser';
import { supabase } from '../../lib/supabase';
import { useRouter } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';
import { useState, useEffect } from 'react';

export default function SettingsScreen() {
  const router = useRouter();
  const [ebayConnected, setEbayConnected] = useState(false);
  const [userId, setUserId] = useState('');

  useEffect(() => {
    supabase.auth.getSession().then(({ data: { session } }) => {
      if (session) {
        setUserId(session.user.id);
        // Check if eBay is connected by attempting to verify
        // For MVP, we rely on the deep link callback setting this
      }
    });
  }, []);

  async function connectEbay() {
    if (!userId) return;
    const apiUrl = process.env.EXPO_PUBLIC_API_URL;
    await WebBrowser.openBrowserAsync(
      `${apiUrl}/api/auth/ebay?userId=${userId}`
    );
    // After returning from browser, optimistically mark as connected
    setEbayConnected(true);
  }

  async function handleLogout() {
    Alert.alert('Log Out', 'Are you sure?', [
      { text: 'Cancel', style: 'cancel' },
      {
        text: 'Log Out',
        style: 'destructive',
        onPress: async () => {
          await supabase.auth.signOut();
        },
      },
    ]);
  }

  return (
    <View style={styles.container}>
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Marketplace Connections</Text>

        <TouchableOpacity style={styles.row} onPress={connectEbay}>
          <View style={styles.rowLeft}>
            <Ionicons
              name={ebayConnected ? 'checkmark-circle' : 'add-circle-outline'}
              size={24}
              color={ebayConnected ? '#30D158' : '#0A84FF'}
            />
            <Text style={styles.rowText}>eBay</Text>
          </View>
          <Text style={styles.rowStatus}>
            {ebayConnected ? 'Connected' : 'Connect'}
          </Text>
        </TouchableOpacity>
      </View>

      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Account</Text>

        <TouchableOpacity style={styles.row} onPress={handleLogout}>
          <View style={styles.rowLeft}>
            <Ionicons name="log-out-outline" size={24} color="#FF453A" />
            <Text style={[styles.rowText, { color: '#FF453A' }]}>Log Out</Text>
          </View>
        </TouchableOpacity>
      </View>

      <Text style={styles.version}>FlipIQ MVP v1.0.0</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000000', padding: 16 },
  section: { marginBottom: 32 },
  sectionTitle: {
    color: '#8E8E93',
    fontSize: 13,
    fontWeight: '600',
    textTransform: 'uppercase',
    marginBottom: 12,
  },
  row: {
    backgroundColor: '#1C1C1E',
    borderRadius: 12,
    padding: 16,
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  rowLeft: { flexDirection: 'row', alignItems: 'center', gap: 12 },
  rowText: { color: '#FFFFFF', fontSize: 16, fontWeight: '500' },
  rowStatus: { color: '#8E8E93', fontSize: 14 },
  version: { color: '#3A3A3C', textAlign: 'center', marginTop: 'auto', paddingBottom: 16 },
});
```

- [ ] **Step 2: Commit**

```bash
git add flipiq-mobile/app/(tabs)/settings.tsx
git commit -m "feat: add settings screen with eBay connect and logout"
```

---

## Task 18: Clean Up Scaffolded Files + Final Wiring

**Files:**
- Modify: Remove any default Expo template files that conflict with our screens
- Create: `flipiq-mobile/.env` (from template)
- Create: `flipiq-api/.env.local` (from template)

- [ ] **Step 1: Remove conflicting default Expo files**

Delete the default Expo template screens that conflict with our custom ones:

```bash
cd flipiq-mobile
rm -rf app/(tabs)/explore.tsx app/(tabs)/two.tsx app/+not-found.tsx app/modal.tsx 2>/dev/null
rm -rf components/__tests__/ 2>/dev/null
```

- [ ] **Step 2: Create local env files (not committed)**

Write `flipiq-mobile/.env`:
```
EXPO_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_API_URL=http://localhost:3000
```

Write `flipiq-api/.env.local`:
```
ANTHROPIC_API_KEY=sk-ant-xxx
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
SUPABASE_PROJECT_ID=YOUR_PROJECT
EBAY_CLIENT_ID=your-ebay-client-id
EBAY_CLIENT_SECRET=your-ebay-client-secret
EBAY_REDIRECT_URI=your-ebay-runame
EBAY_ENVIRONMENT=SANDBOX
CLOUDINARY_URL=cloudinary://key:secret@cloud_name
EBAY_TOKEN_ENCRYPTION_KEY=generate-with-openssl-rand-hex-32
```

- [ ] **Step 3: Add .gitignore entries**

Ensure both `.gitignore` files exclude `.env` and `.env.local`.

- [ ] **Step 4: Commit cleanup**

```bash
git add -A
git commit -m "chore: clean up scaffolded files and add env templates"
```

---

## Task 19: Verification — End to End

- [ ] **Step 1: Verify API backend starts**

```bash
cd flipiq-api
npm run dev
```

Open http://localhost:3000 — should show "FlipIQ API". Then Ctrl+C.

- [ ] **Step 2: Verify mobile app starts**

```bash
cd flipiq-mobile
npx expo start
```

Press `w` for web, or scan QR code with Expo Go on a real device. Should show the login screen.

- [ ] **Step 3: Test auth flow**

1. Create a Supabase project if not already done
2. Fill in the `.env` files with real Supabase credentials
3. Sign up with email/password in the app
4. Verify you're navigated to the Camera tab

- [ ] **Step 4: Test identify flow** (requires all API keys)

1. Start the API backend with real API keys (`npm run dev` in flipiq-api)
2. Update `EXPO_PUBLIC_API_URL` to point to your local API
3. Take a photo or pick from gallery
4. Verify the review screen shows AI-identified item details, price suggestion, and generated listing copy

- [ ] **Step 5: Test eBay listing** (requires eBay sandbox account)

1. Connect eBay sandbox account in Settings
2. Go through the full flow: photo → review → "List on eBay"
3. Verify listing appears in Listings tab with eBay URL

---

## Pre-Deployment Checklist

Before deploying the API to Vercel:
- [ ] Set all environment variables in Vercel dashboard
- [ ] Deploy with `vercel deploy` or git push to linked repo
- [ ] Update `EXPO_PUBLIC_API_URL` in mobile app to the Vercel URL
- [ ] Test full flow against deployed API
- [ ] For Expo builds: `eas build --platform ios` and `eas build --platform android`
