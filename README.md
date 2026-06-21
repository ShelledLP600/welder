# WeldShip — "Weld Whatever You Need"

A mail-in custom welding service, modeled on the SendCutSend playbook (customer describes the job → we send a prepaid label → they ship the part → we weld it → we ship it back). First venture in the "Welder" namespace.

## Structure (static site — no build step)

```
Welder/
├─ index.html                  # Home page (hero, how-it-works, services, gallery, FAQ)
├─ quote.html                  # Lead-capture quote form  ← the money page
├─ vercel.json                 # cleanUrls + asset caching
├─ assets/                     # 5 real job photos (steel/frame/fab work)
│   ├─ weld-frame-repair-1.png
│   ├─ weld-frame-repair-2.jpeg
│   ├─ weld-fabrication-fresh.png
│   ├─ weld-tube-joint.png
│   └─ weld-gate-finished.png
├─ lead-magnets/
│   ├─ seo-landing.html        # BLANK SEO placeholder (just "lead mag") — expand later
│   ├─ weld-cost-estimator.html# LM #1: 60-second ballpark estimator → email gate
│   └─ first-weld-offer.html   # LM #2: $25-off + "Weld It or Replace It?" checklist
└─ FACEBOOK-MARKETPLACE-ADS.md # 10 post-ready MP ad variations
```

## Lead capture (Supabase)

All forms write to **`welder_leads`** in the shared ShopCheck Supabase project
(`tgzrzsebctavzscqaplv`), namespaced `welder_` per house rules.

- Publishable key is embedded client-side (safe); inserts allowed via **insert-only RLS** for `anon`.
- Photo uploads go to the public **`welder-uploads`** storage bucket; the public URL is stored on the lead.
- `source` column tags where each lead came from: `quote_page`, `lm_estimator`, `lm_offer`, or an ad `?src=` param.

Check leads: Supabase → Table Editor → `welder_leads`.

## Deploy

Static site — Vercel serves it as-is. Connect this folder's repo to a Vercel project (`welder`) and push; the push is the deploy (see the `git-ship` skill). No environment variables required.

## Brand

WeldShip · industrial steel-charcoal + molten-arc orange (`#ff6a1a`). Fonts: Oswald (display) + Inter (body).
