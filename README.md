# Oh Puppy! Pet Grooming — Demo Site

Demo website built by Wilson Innovations for **Oh Puppy! Pet Grooming**, a dog grooming
shop in Dade City, FL. Pitch/demo purposes — `noindex` until it goes live.

- **Live demo:** https://wilsoninnovations.net/oh-puppy-grooming/
- **Business:** Oh Puppy! Pet Grooming
- **Address:** 13951 7th St, Suite 3, Dade City, FL 33525 (Pasco County)
- **Phone (GBP, used everywhere):** (352) 437-4813
- **Rating shown:** 4.7 stars from 109 Google reviews
- **Owner:** UNKNOWN — reviews only reference "they" / "a dog-lover"; no owner is named
  anywhere on the site (not guessed or implied).
- **Hours:** Tue–Fri 9:00 AM – 4:00 PM, Sat 9:00 AM – 12:00 PM, Sun & Mon closed
  (normal grooming schedule; presented plainly; framed "by appointment — call ahead").

## Design
- **Tier 1 — Clean Slate** (bright, cheerful, playful grooming shop).
- **Palette:** cheerful sunny-yellow (`#ffc21c` / `#f0a500`) + warm cream (`#fffaf0` /
  `#fdf1d8`) with a playful coral-red accent (`#f2543c` / `#dc3d26`). Distinct from all
  grooming siblings, and distinct from the parallel wave-55 build **the-paw-spa**
  (sky-blue/shell-pink/sandy-gold).
- **Fonts:** Sora (display) + Hanken Grotesk (body), via Google Fonts. No grooming sibling
  uses this pair.

## Photos — ALL business-owned or customer Google Business Profile photos
No stock/Unsplash photos were used, so **no Unsplash dedup IDs or phash comparisons apply**
(nothing to collide with the parallel the-paw-spa build or any sibling). All images are
the business's own GBP photos or its customers' review photos, re-encoded with PIL (≤350KB
each) and visually verified against their alt text.

| File | Source GBP photo (author attribution) | Use |
|------|----------------------------------------|-----|
| hero.jpg | Oh Puppy! pet grooming (own) | Freshly groomed white Bichon in the shop (hero / og:image) |
| salon.jpg | Oh Puppy! pet grooming (own) | Senior golden retriever inside the grooming shop (about + gallery) |
| table.jpg | Oh Puppy! pet grooming (own) | White poodle on the grooming table (about float + gallery) |
| shih.jpg | Oh Puppy! pet grooming (own) | Little brown Shih Tzu, fresh cut (gallery) |
| card.jpg | Oh Puppy! pet grooming (own) | The shop's own paw-print business card — brand + phone + address (visit) |
| yorkie.jpg | Robert L (customer) | Yorkie in a blue flamingo tie (gallery) |
| punkie.jpg | Dana Perrotto (customer) | "Punkie" the Morkie, fresh puppy cut (gallery) — ties to Dana's review |
| poodle.jpg | nikkiwth (customer) | Silver toy Poodle in a pink flamingo tie (gallery) |

### Own GBP photos NOT used
- Two additional own-GBP photos were skipped for quality: a patriotic-bandana Yorkie with
  strong camera-flash eye-glow, and a soft-focus/blurry cream chihuahua-mix. Not needed —
  8 strong images cover the site.

### Painted-phone check
`card.jpg` is the business's own card and shows **(352) 437-4813** — matches the GBP phone
exactly. No photo contained a different/conflicting painted phone number. No identifiable
human faces appear in any used photo (dogs only).

## Reviews
Five genuine Google reviews are quoted verbatim (light normalization only), attributed by
first name + last initial: **Doug T., Dana P.** (whose dog "Punkie" appears in the gallery),
**Catherine H., Tim S.**, plus **Nikki** (Google handle "nikkiwth" — rendered as first name
only; no last initial invented). A sixth card is a distinct aggregate-rating card (coral),
not styled as a quoted review. Rating (4.7) shown because it is ≥ 4.4.

## Notes / facts intentionally left out
- **No owner name or owner-personality section** — no owner is named in any review, so none
  is stated or implied.
- **No founding year** (not published anywhere).
- **No price list / specific prices** (none published — avoided fabrication; reviews'
  "reasonably priced" is the only pricing language, quoted as sentiment).
- **No email / license / specific service guarantees** beyond what reviews + photos support
  (baths, haircuts/breed cuts, nail & tidy-ups, bandanas/ties, all breeds & sizes incl. big
  dogs — all grounded in the reviews and the GBP photos).

## Verification
puppeteer-core + Edge at true 390px and 1440px: zero horizontal overflow at 390 / 1366 /
1440. Full hero stack (eyebrow → headline → sub → CTA pair → trust chip) visible with no
scroll at both 1440×900 and 1366×768. Mobile header: coral call button flush right,
icon-only ≤600px, brand never clipped. No fixed bottom call bar.
