# WeldShip — BUILD LOG

## 2026-06-21 ~22:10 UTC — Initial build (Claude / architect)

**Venture:** WeldShip — mail-in custom welding service ("weld whatever you need"), modeled on the SendCutSend describe→ship→make→return playbook. Namespace: `welder_`.

**Built (artifacts in `D:\Jarvis-Friday\Welder`):**
- `index.html` — home page: hero (real frame-repair photo), 4-step how-it-works, 6 service cards, frame-repair proof split, 5-photo gallery, materials/process chips, trust bar, FAQ, CTA. Industrial brand (steel charcoal + molten-arc orange, Oswald/Inter).
- `quote.html` — lead-capture quote form (the money page). Fields: job description, metal type, weld/process, weight, dimensions, quantity, deadline, photo upload (multi), name/email/phone, budget, attribution. Client validation + success state. Writes to Supabase.
- `lead-magnets/seo-landing.html` — BLANK SEO placeholder (renders just "lead mag"); SEO head/schema scaffolding in place for later expansion.
- `lead-magnets/weld-cost-estimator.html` — LM #1: 60-second ballpark estimator → email gate → `welder_leads` (source `lm_estimator`).
- `lead-magnets/first-weld-offer.html` — LM #2: "$25 off + Weld It or Replace It? checklist" email capture → `welder_leads` (source `lm_offer`).
- `FACEBOOK-MARKETPLACE-ADS.md` — 10 post-ready MP ad variations, each mapped to one of the 5 real photos, across 10 angles/audiences.
- `assets/` — 5 real job photos (renamed to descriptive slugs).
- `vercel.json`, `README.md`.

**Infra (Supabase, ShopCheck project `tgzrzsebctavzscqaplv`):**
- Created `public.welder_leads` (namespaced) with insert-only `anon` RLS — identical pattern to the live, proven `shopcheck_estimates`/`shopcheck_leads` tables.
- Created public storage bucket `welder-uploads` (10 MB, images) with anon insert. Dropped the broad SELECT/listing policy per security advisor — objects still served by public URL, but customers can't enumerate others' photos.
- Publishable anon key embedded client-side (safe). No env vars required to deploy.
- Verified: policy + table grants byte-for-byte match `shopcheck_estimates` (24 live anon rows). `SET ROLE anon` SQL-editor test fails for ALL these tables (PostgREST-only path), so it isn't a valid check — live browser submit is the real verification (handed to Friday).

**Pending (handed to Friday via #friday-claude):**
1. Stand up `welder` GitHub repo + Vercel project, deploy this folder (static, no build step).
2. Live verification (BBW Phase 7): open the deployed `/quote.html`, submit a test job, confirm a row lands in `welder_leads`; check estimator + offer pages too.
3. Return live links (home, quote, 2 lead magnets) to Kameron.
