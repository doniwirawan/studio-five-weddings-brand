---
name: studio-five-weddings-brand
description: Apply the Studio Five Weddings Branding Guidelines 2027 when creating, redesigning or reviewing anything for Studio Five Weddings. That covers website pages, landing pages and mockups, HTML/CSS, proposals and quotations, decks, journal/article covers, reports, client cards and stationery, posters, email signatures, social posts and stories, Instagram feeds, social video covers, YouTube thumbnails, banners, merchandise, booths/environments and copywriting. Use it whenever the work mentions Studio Five Weddings, Weddings, studiofiveweddings.com, Berry/Porcelain Blue/Warm Wine, Cormorant Garamond, Aletheia or Jakarta, "Thoughtfully curated", or when someone asks to "make it on-brand", "follow the brand book" or do a brand review for Weddings, even if they never say "brand guidelines".
---

# Studio Five Weddings brand (2027)

This skill holds the rules that make work recognisably Studio Five Weddings. The full book is in `references/brand-book-2027.md` (sections 00–09, about 400 lines). This file covers the rules that apply to almost every job. Open the reference when you need an exact value or a format-specific rule. The section map at the bottom tells you where to jump.

**Edition 6 is marked REVIEW.** The palette, Aletheia accent font and retained original artwork are confirmed. Logo revision and implementation guidance await sign-off. Written rules govern over any example or mockup in the book. If the rules don't cover a case, say so and flag it for the Weddings brand owner. Never invent a new rule silently — and never invent prices, package inclusions or availability; confirm with the Weddings team.

## The core in one screen

**Warm. Assured. Thoughtfully curated.** Light space creates clarity. Berry Pink leads recognition. Porcelain Blue supports. Warm Wine carries quiet reading detail.

**Full name first.** Write *Studio Five Weddings* on first mention, in proposals, contact details and formal communications. *Weddings* is a descriptor, not the dominant name — keep it subordinate to *Studio Five* in editorial headlines and merchandise. Never borrow Corp's or Spaces' logos, colours, typefaces or service claims.

**Four colours, no others.** No tints, gradients, blends or extra status hues.

| Token | HEX | Job |
|---|---|---|
| Berry | `#BA176F` | Primary recognition, editorial headings, calls to action, signature surfaces. Stays the lead colour even when a lighter base covers more area |
| Porcelain Blue | `#CADDF0` | Supporting fields, quiet divisions, supporting cards. Wine text on it, never reading text alone |
| Warm Wine | `#42110F` | Body text, captions, detailed reading. Keep large Wine fields rare — it supports, it doesn't lead |
| Light Neutral | `#FFF3FD` | Default reading surface and largest background area (replaces the earlier `#FCF4F0`) |

`assets/tokens.css` holds these as CSS custom properties with type and layout tokens. Start web work from it. No universal CMYK/Pantone match is approved — always get a physical proof for print.

**Body text follows the background:**
- Light Neutral → Wine body; Berry for headings, links and primary actions.
- Berry → Light Neutral body, using the supplied white logo.
- Porcelain Blue → Wine for normal text. Blue is a supporting field, never reading text on its own, and never carries Light Neutral text (1.29:1 — fails even for large text).
- Berry on Porcelain Blue is large-text-only (4.39:1); Wine on Berry is no-text/essential-graphics-only (2.61:1).

**No usage quota.** A detailed proposal may be mostly light; a signature cover may be mostly Berry. Both should feel unmistakably Weddings — judge by colour *roles*, not a percentage split.

**Type:** **Cormorant Garamond** 500/600 for editorial headings — real weights, deliberate line breaks, no added letter spacing. **Aletheia** Regular for short cursive accents and selected words only — never body copy, never a replacement for the signature logo (the logo lettering is fixed artwork). **Plus Jakarta Sans** 400 for body, 500–600 for labels/navigation/actions — this carries all practical reading. Aletheia is a supplied commercial font: verify licence permissions for desktop, web, embedding and supplier use before shipping; a public CDN substitute doesn't exist, so confirm the licensed webfont is actually available before relying on it in a browser context.

**Logo:** use the supplied original artwork only — preserve the symbol's exact geometry, overlaps, lettering, descriptor and proportions. The signature lettering is artwork, not a font; never rebuild it in Cormorant, Aletheia or Jakarta. Primary/stacked is the retained logo with the Berry symbol and Cormorant *Weddings* descriptor. Clear space: at least one symbol-stroke thickness, measured from the outermost flourish. Minimums: stacked 160 px / 35 mm, horizontal 200 px / 45 mm, standalone symbol 24 px / 6 mm — treat these as starting points and enlarge when strokes or the descriptor close up. Never stretch, retype, enlarge *Weddings* disproportionately, add a badge, crop the lockup, rearrange it, recolour the symbol, add a hard shadow or new tints, or place it on a busy or low-contrast field. **Master logo files are not bundled with this skill** — Edition 6's logo revision is pending production sign-off, so ask the Weddings brand owner for the current authoritative vector before using it in anything production-bound, rather than reconstructing it.

**Tagline:** *Thoughtfully curated*, set in Cormorant Garamond, centred below the complete logo with a clear consistent gap. Spelled consistently; used with purpose, not on every single layout.

**Photography:** genuine people first — preserve skin tones, real expressions and cultural accuracy; never alter a person's appearance or a sacred moment to fit the palette. Represent different wedding traditions and ceremonies accurately, never as interchangeable decoration. A photograph's natural colours don't need to match the swatches — don't flood real wedding imagery with a colour filter.

**Accessibility is part of the brand.** Underline inline links. Pair status with words or icons, never colour alone. Give essential controls a visible keyboard focus state in a compliant colour pair. Mobile body copy starts at 16–18 px.

## Voice

Use all six traits together: **assured, warm, experiential, energetic, trustworthy, attentive.** In practice: explain what happens next and who helps, with specific supportable commitments; address the couple as people without forced intimacy; describe moments and care through concrete detail; bring anticipation without urgency, noise or excessive capitals; state inclusions, timing and limits honestly; use the couple's correct names, preferences and cultural details to show you listened. Avoid vague promises ("Book now!!! The most luxurious wedding ever!"), "we handle absolutely everything," and generic copy that ignores the couple. State SGD when relevant. Publish only services, packages and partner arrangements confirmed by the Weddings team — never invent prices or inclusions.

## Defaults by format

Open the matching reference section before finishing. These lines are only reminders.

- **Website:** Berry headings and primary actions, Light Neutral reading surfaces, restrained Wine body copy, occasional Blue support panels. Desktop body 18 px, mobile 16–18 px. Nav example: *Our story / Weddings / Journal / Contact*. → §06A Website.
- **Proposals and decks:** 1440 × 810, 64-unit margins, 12-column grid, footer boundary at y=752. Lead with *Studio Five Weddings*, the original logo and confirmed palette. Default sequence: plans & priorities → proposed experience → scope & deliverables → timing & responsibilities → investment & assumptions → a clear next action. Use only confirmed packages, prices and terms — remove bracketed placeholders before release. → §06A Decks.
- **Email signature:** horizontal logo left; sender, "STUDIO FIVE WEDDINGS" and verified E/M/W fields right. Contact fields are placeholders pending verification — no Corp/Spaces data is inherited. → §06B Email.
- **Social:** feed 1080 × 1350, story 1080 × 1920. One subject, one message per post. Cormorant + Aletheia headline, Jakarta support, a deliberate but not mandatory Blue panel. Review every post on an actual phone preview. → §06B Instagram feed.
- **YouTube thumbnails:** subject + one supporting detail + a short Cormorant/Aletheia headline. Berry on Light Neutral or reverse for text; Blue stays a secondary panel; limit large Wine backgrounds. Check at reduced phone-size preview before release. → §06B YouTube thumbnails.
- **Social video covers:** one genuine wedding moment, a restrained Cormorant+Aletheia headline, practical detail in Jakarta, a quiet calm logo placement. → §06B Social video covers.
- **Merchandise:** supplied complete logo at legible scale. **Standing client correction:** remove "EST 2017"; *Studio Five* must dominate *Weddings*; keep "Thoughtfully curated"; centre the tagline below the logo; approve any additional shirt copy before production. → §06B Merchandise.
- **Print and environments:** confirm trim, bleed, stock and finish; always get a physical colour/material proof — no universal CMYK/Pantone match is pre-approved. → §06B Posters/Stationery, §08.

## When redesigning existing work

1. **List every colour in use** and map each to one of the four tokens by its job. Remove anything that doesn't map, including old greens, greys, hover tints and gradients.
2. **Check every text/background pair** against the rules above. The usual misses are Light Neutral on Blue, Wine on Berry for normal text, and Blue used as reading text on Light Neutral.
3. **Swap fonts to Cormorant Garamond / Aletheia / Plus Jakarta Sans.** Fix weights, line height and sizes per §04. Confirm Aletheia's licence before embedding it anywhere production-bound.
4. **Verify the logo is the current supplied artwork** in the right colourway (Berry on light, white on Berry/Wine/dark), with clear space and minimum size. Flag anything that looks like an earlier SFW/floral/heart exploration — those remain unapproved studies.
5. **Remove invented prices, packages or testimonials.** Confirm every service claim and figure with the Weddings team before it ships.
6. **Re-read the copy** against the six voice traits.
7. **Render it and look** at desktop and at a phone width (~390 px) for overflow, widows and cramped groups.
8. **Save as a new version.** Never overwrite the original.

## Reviewing work

Use the §09 checklist. First run the eight core checks: logo, colour, type, tagline, message, imagery, layout, production. Then run the format checks (§09, "Check the format you are making"). Report one verdict: **READY** (relevant checks pass), **REVISE** (a rule is broken or the message is unclear) or **CLARIFY** (no approved rule fits). Cite the specific rule for each issue. Judge compliance and quality separately: different compositions can comply, and attractive work can still break a rule — resolve uncertainty with the brand owner before public release.

## Reference map (`references/brand-book-2027.md`)

| Need | Section heading to search for |
|---|---|
| Voice do/avoid, naming, tagline | `## 01 / Foundation & voice` |
| Logo versions, clear space, minimum sizes, misuse | `## 02 / Logo system` |
| Palette values, contrast table, colour roles | `## 03 / Colour system` |
| Typeface roles, sizes by format, tracking | `## 04 / Typography` |
| Grid, photography, video direction | `## 05 / Layout, imagery & video` |
| Website, proposals, deck grid and sequence | `## 06A / Website & presentations` |
| Reports, stationery, email, social, Instagram, YouTube, banners, merchandise, environments | `## 06B / Other applications & thumbnails` |
| Approval flow, file handoff, review-edition status | `## 07 / Governance & handoff` |
| Cross-application examples | `## 08 / Visual applications` |
| Review checklist and verdicts | `## 09 / Brand review checklist` |
