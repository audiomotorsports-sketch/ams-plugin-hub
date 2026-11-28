# Audio MotorSports website: handoff, Nov 28 2026

For the next coding session on www.audiomotorsports.com. It replaces `HANDOFF-AMS-WEBSITE-NOV15.md` for anything that
conflicts. Written at the end of the Nov 16 to Nov 28 session.

## 1. Read this first: one live problem

**On the live site, every JL Audio and Alpine product page bounces to its category page.** The brand pages load and
show the cards, but tapping any card lands on the aisle (for example the RD1000/1 card lands on Mono Amplifiers).
It affects 117 products in English and the same in Spanish.

- Cause: eight old pattern redirects in `fresh/vercel.json` (`:slug(jl-audio-[a-z0-9-]+)` and
  `:slug(alpine-[a-z0-9-]+)`, English and Spanish, with and without the closing slash). They date from when the
  brands were off the site. The Nov 23 cleanup removed 216 exact-address rules and missed these.
- Fix: branch `claude/jl-alpine-product-redirect-fix`, commit `aef8b9a4`. **Not merged, not deployed.**
- That branch sits on top of `claude/jl-xd1000-strip-fix` (`30f912a3`), so deploying it also ships the XD1000/1
  removal and the phone benefits strip fix. Zack has not yet said GO on either.
- A new test tries every redirect, exact or pattern, against every sitemap address. On the old config it reports
  234 pages redirected away.

## 2. Where things stand

| What | Value |
|---|---|
| Repo | `audiomotorsports-sketch/audiomotorsport`, site root `fresh/` |
| `main` | `b2ce0de9` (same as `claude/jl-alpine-brands-nov23`) |
| Live site | Matches `main` on every point checked Nov 28 (Cicada photos, 75 JL cards, 43 Alpine cards, KAC-CMD-CTR listed) |
| Ready, not deployed | `claude/jl-alpine-product-redirect-fix` at `aef8b9a4` (includes `30f912a3`) |
| Tests on `aef8b9a4` | 813 pass, 0 fail; link, banned-word, copy, brand and SEO checks pass |
| Sitemap | 4,401 URLs (pages 1,252; products 1,160 minus the XD1000/1 pair; guides 1,989) |

Vercel: project `ams-21`, team `zack-f599`. The Vercel connector returns 403 for this project, so no session so far
could list deployments or read build logs. The deployed commit is inferred from the live pages.

## 3. What was built in this session (all on `main` unless noted)

1. **Home page tidy** (`afaff984`): brochure-style top, long text moved to the bottom, Yelp only mentioned.
2. **Metra parts on car pages** (`cb5bdfff`, `c9a263f5`): list prices shown, Metra descriptions, "Call for price"
   for the 9 parts with no list price, Product/Offer data. `PARTS_PRICE_MODE` is `msrp`; "installed" mode stays off.
3. **iDatalink Maestro** as an either/or choice beside Metra (`7d738635`).
4. **Car page tint bar** (`e065baab`): the tint simulator is closed by default and opens at `#tint`.
5. **JL Audio and Alpine** (`0c32bf87` onward): brand pages listed by category then series, product pages in
   English and Spanish, "In stock" badge, phone "More" fold, sale prices with the regular price crossed out.
   Brand switches: both fully on; Rockford Fosgate stays off.
6. **Photos**: 114 JL/Alpine photos (added by a Cursor session, `0650574f`), then 8 Cicada, 3 Compustar,
   JL Slash 300/4v3, JL M650-CCX-SG-TB and Alpine KAC-CMD-CTR.
7. **Alpine KAC-CMD-CTR** added as a real product: "Outdoor Media Commander", weather-resistant digital media
   receiver, Call for price.
8. **Sitemap and IndexNow** (`663e5770`): `lastmod.json` is committed again; `.github/workflows/indexnow.yml`
   pings Bing after a production deployment, daily, and by hand.
9. **Unmerged**: XD1000/1 removed everywhere and the phone benefits strip stacked (`30f912a3`); redirect fix
   (`aef8b9a4`).

## 4. Open items

- **Deploy `aef8b9a4`** on Zack's GO (see section 1). After it is live, open three product pages on a phone and
  confirm they load instead of bouncing.
- **Holiday sale prices end Dec 28.** 21 JL Audio items show a sale price. Pages do not switch back on their own:
  take the sale rows off the sheet and re-run the import, or remove `price_was` handling for those rows.
- **Eight pairs of JL/Alpine products share an identical photo file** (for example RD400/4 with RD500/1,
  R2-W12D2 with R2-W12D4). Not yet confirmed against the source site.
- **IndexNow is untested end to end.** This environment cannot reach `api.indexnow.org`. The workflow depends on
  Vercel reporting production deployments to GitHub; the daily run is the backup.
- **Seven Cicada photos have a grey patterned background**, not white. Left as supplied.
- **Metra photos are 200x200.** Fine at the size shown; soft if ever shown larger.
- **119 car/year ranges have no Metra parts** (112 "no standard kit", 7 "not on Metra").
- **No showcase pages** (`/stereo/brands/…`) for JL Audio or Alpine, and no "authorized dealer" claim for either.
- **Mobile audit**: offered, never requested.

## 5. How the JL Audio and Alpine import works

- Sheet: `fresh/shared/data/jl-alpine/JL-Alpine-products.xlsx` (Drive copy: "JL-Alpine-products" in folder
  `1q5l_VlqbA7Fdi4nIKhzaWsE9fc5KoJKu`). Photos: `fresh/shared/data/jl-alpine/photos/`.
- Script: `fresh/shared/scripts/build-jl-alpine-products.mjs`. It runs at the start of every site build
  (`lib/jl-alpine-import.mjs`) and rewrites the JL Audio and Alpine records in `site/data/shop/products.json`.
  **Edit the script or the sheet, never those records by hand**, or the next build undoes it.
- `MANUAL` holds rows with no source page (Slash 300/4v3, M650-CCX-SG-TB, KAC-CMD-CTR). `REMOVED` holds
  XD1000/1. `MARINE_LINES` turns off same-day wording.
- A photo is picked up as the sheet's file name, or `<slug>.webp` plus `<slug>-400.webp` in the photos folder.
- Spanish text: `fresh/shared/data/es/products-es.json`, keyed by slug. A product with no entry gets no Spanish page.

## 6. Build, check, commit

From `fresh/`:

```
node shared/scripts/check-brands.mjs
node shared/scripts/build-site.mjs && cp vercel.json site/vercel.json
node shared/scripts/build-doors.mjs && node shared/scripts/check-door-urls.mjs
node shared/scripts/check-links.mjs && node shared/scripts/check-copy.mjs
STRICT=1 node shared/scripts/rules-check.mjs
node shared/scripts/seo-audit.mjs
node --test --test-concurrency=2 tests/*.test.mjs
```

Then `git checkout -- fresh/doors && git clean -fdq fresh/doors` before committing. **Commit
`fresh/shared/data/lastmod.json`** (changed Nov 24: it is the sitemap's date record, no longer reset).

Things that bite:

- The word list in `rules-check.mjs` scans source files and built HTML. It rejects, among others, the CSS term
  `flex-wrap`, the three-letter processor abbreviation, the other shop's name and "PDP". Build such strings from
  pieces or choose other wording.
- New CSS goes inline on the pages that use it (see `SERIES_CSS`, `STOCK_FOLD_CSS`, the ticker rules in
  `mega-menu.mjs`). Editing `shared/tokens/*.css` changes the stylesheet hash and drops the inlined critical CSS.
- `vercel.json` is edited by hand. Check pattern rules as well as exact ones.
- Warranty wording is allowed only in its approved spots; tests fail on it anywhere else.
- Local preview: `python3 -m http.server 8765` in `fresh/site`. Playwright and Chromium are preinstalled.
- This cloud environment reaches only audiomotorsports.com and its sister domains. Maker sites and
  djcustomaudio.com are blocked; Bot Jesse fetches from those and drops files in Drive.

## 7. Standing rules

- Never deploy or merge to `main`. Push the working branch only. Kareem deploys on Zack's GO.
- Call (310) 513-8800. Text (213) 429-1092. Never 513-6800. Hours Mon-Sat 9:30 AM to 6 PM.
- Say "payment plan", never "financing". Warranty only as "Brand new, with the manufacturer's warranty".
- No shipping promise. No emojis. No "Carson" or "South Bay" in new titles or H1s.
- Never name Rockford Fosgate. Never mention LLumar or Twilio. Nick is Sales Manager, Zack is Operational Manager.
- Never make up a price: no price means "Call for price". Real product photos only, saved into the site.
- Never delete, rename or redirect a page unless Zack asks for that page by name.
- English and Spanish for every customer-facing change.
- No passwords, keys or card numbers in chat, reports or Docs. Nothing is sent to customers. Do not touch social media.
- Zack's taste: clean brochure look, little text up front, mobile first, nothing pushed "down everybody's throat".

## 8. Scheduled watches

No website watch is running. The Drive watch for the XD1000/1 photo ended Nov 25 (the product was then removed).

Three account routines unrelated to this website work are still on and were left alone: "Super Jesse audit (every
other day)", "Morning brief" (daily) and "Ams Blog" (daily blog draft to Gmail).
