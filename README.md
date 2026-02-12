# E-commerce Product Image Generator

I built this app to help create product descriptions, AI image prompts, and multiple product images (e-commerce and lifestyle shots) from a single product photo. It’s a two-step flow: first I generate text and prompts from one image using AI, then I use those prompts plus reference images to generate top, side, front 45°, and lifestyle images. Everything is protected by login and a credit system so usage can be tracked and limited.

---

## What I Did & Why

**Problem:** I needed a way to turn one product photo into:

- A short product description  
- E-commerce prompts for different angles (top, side, front 45°)  
- A lifestyle prompt  
- Actual generated images for those angles and lifestyle, using reference images for consistency  

**Solution:** I built a Next.js app that:

1. **Step 1 – Generate description & prompts:** I upload one product image. The app sends it to Google’s Gemini (e.g. `gemini-2.0-flash-exp`), which returns a JSON with product code, name, description, and full prompts for top, side, front 45°, and lifestyle. I can choose which of these to generate (checkboxes) and copy any of the outputs. Each run uses one “prompt credit.”

2. **Step 2 – Generate images:** I upload up to 6 reference images (they get uploaded to Gemini’s File API). I pick aspect ratio (1:1, 16:9, 9:16, 4:3, 3:4), choose which views to generate (top, side, front 45°, lifestyle), and hit “Generate Images.” The app calls Gemini’s image model (`gemini-2.5-flash-image`) with the prompts from Step 1 and the reference images. I get back base64 images, can download them, and one “image credit” is used per generation.

I added **Supabase** for auth and a **credit system**: each user has `prompt_credits` and `image_credits` in a `user_credits` table. The API routes check credits before running and decrement them after success. There’s no signup page; I create users manually (or via script) and set credits in the database. Middleware redirects unauthenticated users to `/login` and logged-in users away from `/login` to the home page.

---

## Screenshots (Product Image Generator Portal)

The screenshots below are from the portal itself: login, Step 1 (upload & generate prompts), generated content, Step 2 (reference images & generate images), and the resulting images.

| Screenshot | Description |
|------------|-------------|
| ![Login page](Screenshot%202026-02-12%20122548.png) | **Login** – Email and password form to access the product image generator. |
| ![Step 1 – Upload product image](Screenshot%202026-02-12%20122627.png) | **Step 1** – Credits in the header, two-step indicator, and the “Upload Product Image” card with “Choose Image” and checkboxes for Description, Top View, Side View, Front 45°, and Lifestyle prompts. |
| ![Step 1 – Product image selected](Screenshot%202026-02-12%20123023.png) | **Step 1 with image** – Product image chosen (e.g. butter knives), preview shown, and “Generate Description & Prompts” ready to run. |
| ![Generated content – prompts expanded](Screenshot%202026-02-12%20125102.png) | **Generated content** – After Step 1: product description and all four prompts (Top View, Side View, Front 45°, Lifestyle) expanded with copy buttons. |
| ![Continue to image generation](Screenshot%202026-02-12%20125110.png) | **Continue to Step 2** – Same generated content view with the “Continue to Image Generation” button at the bottom. |
| ![Step 2 – Generate images](Screenshot%202026-02-12%20125128.png) | **Step 2** – Reference images (up to 6), aspect ratio options (1:1, 16:9, etc.), checkboxes for which views to generate, and “Generate Images.” “Back to Step 1” to return. |
| ![Generated image example](Screenshot%202026-02-12%20125303.png) | **Generated output** – Example from the app (e.g. butter knives on white background) as shown in the browser. |
| ![All four generated views](Screenshot%202026-02-12%20125313.png) | **Generated images grid** – Top View, Side View, Front 45°, and Lifestyle for the same product, each with a download option. |

---

## Tech Stack

- **Framework:** Next.js 15 (App Router)  
- **Auth & DB:** Supabase (auth + `user_credits` table with RLS)  
- **AI:**  
  - **Prompts:** `@google/generative-ai` → Gemini (e.g. `gemini-2.0-flash-exp`) for description + prompts JSON  
  - **Reference upload:** `@google/generative-ai/server` → `GoogleAIFileManager`  
  - **Images:** Gemini API `gemini-2.5-flash-image` with reference file URIs and aspect ratio  
- **UI:** React, Tailwind CSS, Radix-style components (e.g. Button, Card, Checkbox, Label), Lucide icons  
- **Analytics:** Vercel Analytics  

---

## Project Structure (High Level)

- **`app/page.tsx`** – Main two-step UI: Step 1 (upload product image, options, generate prompts), Step 2 (upload reference images, aspect ratio, generate images), credits display, logout.  
- **`app/login/page.tsx`** – Email/password login via Supabase.  
- **`app/api/generate-prompts/route.ts`** – Accepts product image + `selectedOutputs`, calls Gemini for JSON, deducts one prompt credit.  
- **`app/api/upload-reference/route.ts`** – Accepts one image, saves to temp file, uploads via `GoogleAIFileManager`, returns `uri` and `mimeType`.  
- **`app/api/generate-images/route.ts`** – Accepts `fileUris`, `prompts`, `aspectRatio`; calls Gemini image API per prompt; returns base64 images; deducts one image credit.  
- **`lib/supabase/`** – Supabase client (browser), server client, and middleware (session + redirect to/from login).  
- **`middleware.ts`** – Uses Supabase middleware to protect routes and handle redirects.  
- **`scripts/001_create_user_credits_table.sql`** – Creates `user_credits`, RLS, trigger to create a row when a user is created.  
- **`scripts/`** – User creation and credit management (see repo’s SETUP.md in the main app folder).  

---

## How to Run It

1. **Clone and install**  
   From the repo root (e.g. `Ecomm-Image-Generator-master`):  
   `npm install`

2. **Environment variables**  
   In `.env.local` (or equivalent):  
   - `NEXT_PUBLIC_SUPABASE_URL`  
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`  
   - `SUPABASE_SERVICE_ROLE_KEY` (if used for admin operations)  
   - `GEMINI_API_KEY`  

3. **Supabase**  
   - Create project and get the URL and keys.  
   - Run `scripts/001_create_user_credits_table.sql` in the SQL editor.  
   - Create a user (e.g. via dashboard or `create-user.ts` script) and set `prompt_credits` and `image_credits` in `user_credits`.  

4. **Start dev server**  
   `npm run dev`  
   Open `http://localhost:3000` – you’ll be redirected to login, then to the main generator.

For detailed steps (DB, creating users, setting credits, troubleshooting), see **SETUP.md** in the main application folder.

---

## Credits & Security

- **Credits:** Stored per user in `user_credits`. One prompt generation = 1 prompt credit; one image generation (all selected views in one request) = 1 image credit.  
- **Auth:** All API routes that generate prompts or images require a valid Supabase user; credits are checked before the call and updated after success.  
- **Middleware:** Protects all non-login routes and redirects unauthenticated users to `/login`.  

---

## Summary

I implemented an e-commerce product image generator that: (1) takes one product image and produces description + multi-angle and lifestyle prompts via Gemini; (2) takes up to 6 reference images and those prompts and generates top, side, front 45°, and lifestyle images with configurable aspect ratio; (3) uses Supabase for auth and a credit system to control usage. The screenshots in this folder show the portal itself—login, Step 1, generated prompts, Step 2, and the final generated images.
