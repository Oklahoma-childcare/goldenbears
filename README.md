# Golden Bears Academy Buddy, LLC — website

An original, responsive React + TypeScript + Vite website for the Del City, Oklahoma provider (license K830057564).

## Run locally

1. Install Node.js 20+.
2. Run `npm install`.
3. Run `npm run dev` and open the local URL.
4. Run `npm run build` for production output in `dist/`.

## Deploy to Vercel

Import this folder as a Vite project. Build command: `npm run build`. Output directory: `dist`. This is a single-page site with in-page navigation; no rewrite rules required.

## Edit content

- `content/EDIT-ME-business.json`: business name, address, hours, phone, license, email, Facebook control.
- `content/EDIT-ME-faqs.json`: common questions.
- `src/main.tsx`: text, age-group cards, layout, brand illustration, and navigation.
- `src/styles.css`: colors, typography and responsive layout.
- `public/favicon.svg`: original simple bear favicon.
- `index.html`: site title, search description, and static JSON-LD structured data.

**IMPORTANT:** Whenever business details change, update BOTH the JSON content and `index.html` structured data/meta information. Unconfirmed details should never be promoted as verified claims.

## Facebook

The Facebook URL was listed in the master spreadsheet for the **59th Street Golden Bears Academy**, not this Del City location. The site includes the Facebook button as requested, but visibly warns that Del City affiliation is unconfirmed. The entry is configurable in `content/EDIT-ME-business.json` using `facebook.url`, `facebook.display`, and `facebook.verifiedForBuddyLocation`. Confirm exact page ownership and coverage before removing the warning.

## Images and identity

The bear illustration and icon are original inline/vector artwork created for the design. They are not representations of actual buildings, classrooms, children or an official brand logo. Replace with approved authentic photography/logo only after obtaining permissions. No stock photos or other-provider images are included.

## Verification

The primary research source is https://childcarefind.okdhs.org/providers/K830057564 . See `audit/UNVERIFIED-ITEMS-AUDIT.md` for detailed findings and pending approvals. Facts and source capture were checked December 10, 2026.

No user spreadsheet changes, repository commits, or live deployments were performed.
