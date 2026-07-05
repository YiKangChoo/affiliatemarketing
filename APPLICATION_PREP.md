# Curated4You — Application Prep

Everything below is ready to copy-paste into the actual application forms.
The forms themselves have to be submitted by you — they require identity
verification, a live payment card (Awin's £5 deposit), and account creation,
none of which anyone else can do on your behalf.

---

## 1. Site readiness checklist (do this before applying to either)

- [x] 10 original articles live (5 launch + 5 follow-ups)
- [x] Privacy policy page (`/privacy.html`)
- [x] Affiliate disclosure page with exact Amazon wording (`/disclosure.html`)
- [x] Link-level disclosure banner on every article page
- [x] About page explaining the site's purpose
- [ ] **Real domain connected** (recommended before applying — a `.vercel.app`
      link works but a real domain reviews better)
- [ ] **Site actually deployed and publicly reachable** — not just sitting in
      a folder on your computer
- [ ] Real product photos in place of the placeholder thumb boxes (not
      required for approval, but improves your odds — see the note in the
      main README about photo sourcing)

## 2. Set up your properties first

Both applications ask you to list every place you'll promote from. Before
applying, get at least bare-bones versions of these live:

- [ ] Instagram account (public, business/creator type)
- [ ] TikTok account (public)
- [ ] YouTube channel (public)
- [ ] Facebook Page (not a personal profile — Amazon excludes personal pages)

They don't need followers yet for Awin. Amazon's own guidance suggests
roughly 500+ organic followers on a social property if you're relying on
*that* property for approval — your website is the stronger card to lead
with either way, so the social accounts mainly need to exist and be public.

---

## 3. Amazon Associates (UK) — form answers

**Sign up at:** https://affiliate-program.amazon.co.uk/

| Field | What to enter |
|---|---|
| Website/App name | Curated4You |
| Website/App URL | your live domain (e.g. `https://curated4you.co.uk`) |
| What is your website/app about? | *"Curated4You is a UK-based product recommendation site covering health & wellbeing, work-from-home tech, cleaning tech, and food (pantry staples and international snacks). Each article is an honestly-written roundup comparing genuine alternatives in a category, rather than an auto-generated list."* |
| How do you drive traffic to your site? | *"Organic search, and short-form video content on Instagram Reels, TikTok, and YouTube Shorts, linking back to in-depth articles on the site."* |
| Primary content topics (pick applicable) | Home & Garden, Health & Personal Care, Food & Grocery, Electronics (adjust to what's shown in your dashboard) |
| List of sites/apps you'll use | Your domain + Instagram, TikTok, YouTube, Facebook Page URLs — **use exact full URLs**, not just "instagram.com" |
| How do you intend to build links? | *"Manually via SiteStripe once approved, linked through an internal redirect system that routes to the correct tagged Amazon link."* |

**After submitting:** don't add any real Amazon affiliate links to the site
until you receive your Associate ID and approval email. Once approved, you
have 180 days and need 3 qualifying sales (not your own purchases) to keep
the account active.

---

## 4. Awin — form answers

**Sign up at:** https://ui.awin.com/publisher-signup/en/awin/step1
(There's a £5 refundable card deposit as part of this — that step has to be
done by you directly, since it requires entering real payment details.)

| Field | What to enter |
|---|---|
| Website/promotional space | your live domain |
| Promotional type | Website / Content / Blog (select from their dropdown — this matches your setup) |
| Description of promotional space | *"Curated4You is a UK product recommendation site publishing honest, comparison-style articles across health & wellbeing, work-from-home tech, cleaning tech, and food. Content is distributed further via short-form video on Instagram, TikTok, and YouTube Shorts, driving traffic back to in-depth articles that link out to retailer partners."* |
| How will you promote advertisers? | *"Named product recommendations within article content, each linked through a tracked redirect, supported by short-form video content on social platforms pointing back to the relevant article."* |
| Categories/verticals of interest | Home & Garden, Health & Beauty, Electronics, Food & Drink (select what's available in their category list) |

**After approval:** you're only *in the network* at this point — you then
browse the Advertiser Directory inside the Awin dashboard and apply
separately to individual retailers (Currys, Argos, etc.). Each one reviews
your site independently before accepting you into their specific programme.

---

## 5. What happens after both are approved

1. Generate your real Amazon tracking links (via SiteStripe) and Awin
   tracking links (via the advertiser's "Create a link" tool in the Awin
   dashboard)
2. Paste each real URL into the matching slug in `data/products.json`,
   replacing the `REPLACE-WITH-...` placeholder
3. Nothing else needs to change — the site, articles, and `go.html` redirect
   system are already wired to read from that file
