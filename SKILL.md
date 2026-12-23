---
name: studio-five-weddings-brand
description: Apply the Studio Five Weddings Branding Guidelines 2027 when creating, redesigning or reviewing anything for Studio Five Weddings. That covers website pages, landing pages and mockups, HTML/CSS, proposals and quotations, decks, journal/article covers, reports, client cards and stationery, posters, email signatures, social posts and stories, Instagram feeds, social video covers, YouTube thumbnails, banners, merchandise, booths/environments and copywriting. Use it whenever the work mentions Studio Five Weddings, Weddings, studiofiveweddings.com, Mulberry/Silk Blue/Rosewood/Blush/Tuxedo, Cormorant Garamond, Aletheia or Jakarta, "Thoughtfully curated", or when someone asks to "make it on-brand", "follow the brand book" or do a brand review for Weddings, even if they never say "brand guidelines".
---

# Studio Five Weddings brand (2027)

This skill holds the rules that make work recognisably Studio Five Weddings. The full book is in `references/brand-book-2027.md` (sections 00–09, about 450 lines). This file covers the rules that apply to almost every job. Open the reference when you need an exact value or a format-specific rule. The section map at the bottom tells you where to jump.

**Edition 16 is marked REVIEW.** The five-colour palette, Aletheia accent font and retained original artwork are confirmed. The logo family is **selected** — **P1 primary** (stacked) and **02 horizontal** — but still needs a physical/production proof before release. Written rules govern over any example or mockup in the book. If the rules don't cover a case, say so and flag it for the Weddings brand owner. Never invent a new rule silently — and never invent prices, package inclusions or availability; confirm with the Weddings team.

## The core in one screen

**Warm. Assured. Thoughtfully curated.** Light space creates clarity. Mulberry leads recognition. Silk Blue supports. Rosewood carries quiet reading detail.

**Full name first.** Write *Studio Five Weddings* on first mention, in proposals, contact details and formal communications. *Weddings* is a descriptor, not the dominant name — keep it subordinate to *Studio Five* in editorial headlines and merchandise. Never borrow Corp's or Spaces' logos, colours, typefaces or service claims.

**Five colours, no others.** No tints, gradients, blends or extra status hues.

| Token | HEX | Job |
|---|---|---|
| Mulberry | `#BA176F` | Signature — primary recognition, editorial headings, calls to action, signature surfaces. Stays the lead colour even when a lighter base covers more area |
| Silk Blue | `#CADDF0` | Support — supporting fields, quiet divisions, supporting cards. Rosewood text on it, never reading text alone |
| Rosewood | `#42110F` | Dark support — body text, captions, detailed reading. Keep large Rosewood fields rare — it supports, it doesn't lead |
| Blush | `#FFF3FD` | Base — default reading surface and largest background area |
| Tuxedo | `#231F20` | Logo ink — the signature ink from the colour logo artwork; select utility copy and fine detail on light fields only |

`assets/tokens.css` holds these as CSS custom properties with type, layout and website-footer tokens. Start web work from it. No universal CMYK/Pantone match is approved — always get a physical proof for print.

**Body text follows the background:**
- Blush → Rosewood body; Mulberry for headings, links and primary actions.
- Mulberry → Blush body, using the supplied white logo.
- Silk Blue → Rosewood for normal text. Silk Blue is a supporting field, never reading text on its own, and never carries Blush text (1.29:1 — fails even for large text).
- Mulberry on Silk Blue is large-text-only (4.39:1); Rosewood on Mulberry is no-text/essential-graphics-only (2.61:1).
- Tuxedo only pairs well with Silk Blue (11.73:1) or Blush (15.13:1) for normal text — avoid Mulberry/Rosewood on Tuxedo (both fail, 2.67:1 and 1.02:1).

**No usage quota.** A detailed proposal may be mostly light; a signature cover may be mostly Mulberry. Both should feel unmistakably Weddings — judge by colour *roles*, not a percentage split.

**Type:** **Cormorant Garamond** 500/600 for editorial headings — real weights, deliberate line breaks, no added letter spacing. **Aletheia** Regular for short cursive accents and selected words only — never body copy, never a replacement for the signature logo (the logo lettering is fixed artwork). **Plus Jakarta Sans** 400 for body, 500–600 for labels/navigation/actions — this carries all practical reading. **Inter Regular** is a shared-exception font used *only* for the website footer's "part of" label — never for general Weddings communication. Aletheia is a supplied commercial font: verify licence permissions for desktop, web, embedding and supplier use before shipping; a public CDN substitute doesn't exist, so confirm the licensed webfont is actually available before relying on it in a browser context.

**Logo:** use the supplied original artwork only — preserve the symbol's exact geometry, overlaps, lettering, descriptor and proportions. The signature lettering is artwork, not a font; never rebuild it in Cormorant, Aletheia or Jakarta. The **selected** default family is six variants without a slogan: 01 Primary/colour, 02 Primary/white, 03 Horizontal/colour, 04 Horizontal/white, 05 Symbol/colour, 06 Symbol/white — use these first. An optional secondary slogan lockup (WEDDINGS + fine separator + *Thoughtfully curated* in a smaller serif) exists for both primary and horizontal variants; use it only when the tagline adds value, not automatically. Clear space: at least one symbol-stroke thickness, measured from the outermost flourish. Minimums: stacked 160 px / 35 mm, horizontal 200 px / 45 mm, standalone symbol 24 px / 6 mm — treat these as starting points and enlarge when strokes or the descriptor close up. Never stretch, retype, enlarge *Weddings* disproportionately, add a badge, crop the lockup, rearrange it, recolour the symbol, add a hard shadow or new tints, or place it on a busy or low-contrast field. **Master logo files are not bundled with this skill** — the family is selected but still awaits a physical/production proof, so ask the Weddings brand owner for the current authoritative vector before using it in anything production-bound, rather than reconstructing it.

**Tagline:** *Thoughtfully curated*, set in Cormorant Garamond, centred below the complete logo with a clear consistent gap, inside the optional secondary slogan lockup. Spelled consistently; used with purpose, not on every single layout — default to the plain logo first.

**Naming and website endorsement.** Use *Studio Five Weddings* in formal copy; *Studio Five* is the dominant name. The Studio Five **Group** parent endorsement ("*part of* studiofive.group" + original Group artwork) is a **website-footer-only** component: desktop footer has three zones (entity logo left · EXPLORE/CONTACT link columns middle · *part of* + Group artwork right), with a verified-legal row beneath. Spec: shared label in Inter Regular 13 px / 1.2 line height, 6 px gap to the Group artwork; Group artwork 136 px wide; Weddings logo 224 px is an *optical starting size, not an inherited minimum*. Mobile stacks entity → links → endorsement → legal, with 24 px side padding. **Never add the Group endorsement to decks, presentations or email signatures** — it is a separate shared component confined to the website footer, and never merged into the Weddings logo itself.

**Photography:** genuine people first — preserve skin tones, real expressions and cultural accuracy; never alter a person's appearance or a sacred moment to fit the palette. Represent different wedding traditions and ceremonies accurately, never as interchangeable decoration. A photograph's natural colours don't need to match the swatches — don't flood real wedding imagery with a colour filter.

**Accessibility is part of the brand.** Underline inline links. Pair status with words or icons, never colour alone. Give essential controls a visible keyboard focus state in a compliant colour pair. Mobile body copy starts at 16–18 px.

## Voice

Use all six traits together: **assured, warm, experiential, energetic, trustworthy, attentive.** In practice: explain what happens next and who helps, with specific supportable commitments; address the couple as people without forced intimacy; describe moments and care through concrete detail; bring anticipation without urgency, noise or excessive capitals; state inclusions, timing and limits honestly; use the couple's correct names, preferences and cultural details to show you listened. Avoid vague promises ("Book now!!! The most luxurious wedding ever!"), "we handle absolutely everything," and generic copy that ignores the couple. State SGD when relevant. Publish only services, packages and partner arrangements confirmed by the Weddings team — never invent prices or inclusions.

## Defaults by format

Open the matching reference section before finishing. These lines are only reminders.

- **Website:** Mulberry headings and primary actions, Blush reading surfaces, restrained Rosewood body copy, occasional Silk Blue support panels. Desktop body 18 px, mobile 16–18 px. Nav example: *Our story / Weddings / Journal / Contact*. Shared footer is website-only: entity left, links middle, *part of* + Group artwork right; mobile stacks entity → links → endorsement → legal, 24 px side padding. → §06A Website.
- **Proposals and decks:** 1440 × 810, 64-unit margins, 12-column grid, footer boundary at y=752. Lead with *Studio Five Weddings*, the original logo and confirmed palette. Default sequence: plans & priorities → proposed experience → scope & deliverables → timing & responsibilities → investment & assumptions → a clear next action. Use only confirmed packages, prices and terms — remove bracketed placeholders before release. Keep the Group endorsement out of decks entirely. → §06A Decks.
- **Email signature:** horizontal logo left; sender, "STUDIO FIVE WEDDINGS" and verified E/M/W fields right. Contact fields are placeholders pending verification — no Corp/Spaces data is inherited, and no Group endorsement. → §06B Email.
- **Social:** feed 1080 × 1350, story 1080 × 1920. One subject, one message per post. Cormorant + Aletheia headline, Jakarta support, a deliberate but not mandatory Silk Blue panel. Review every post on an actual phone preview. → §06B Instagram feed.
- **YouTube thumbnails:** subject + one supporting detail + a short Cormorant/Aletheia headline. Mulberry on Blush or reverse for text; Silk Blue stays a secondary panel; limit large Rosewood backgrounds. Check at reduced phone-size preview before release. → §06B YouTube thumbnails.
- **Social video covers:** one genuine wedding moment, a restrained Cormorant+Aletheia headline, practical detail in Jakarta, a quiet calm logo placement. → §06B Social video covers.
- **Merchandise:** supplied complete logo at legible scale. **Standing client correction:** remove "EST 2017"; *Studio Five* must dominate *Weddings*; keep "Thoughtfully curated"; centre the tagline below the logo; approve any additional shirt copy before production. → §06B Merchandise.
- **Print and environments:** confirm trim, bleed, stock and finish; always get a physical colour/material proof — no universal CMYK/Pantone match is pre-approved. → §06B Posters/Stationery, §08.

## When redesigning existing work

1. **List every colour in use** and map each to one of the five tokens by its job. Remove anything that doesn't map, including old greens, greys, hover tints and gradients.
2. **Check every text/background pair** against the rules above. The usual misses are Blush on Silk Blue, Rosewood on Mulberry for normal text, and Silk Blue used as reading text on Blush.
3. **Swap fonts to Cormorant Garamond / Aletheia / Plus Jakarta Sans** (Inter Regular only for a website footer's "part of" label). Fix weights, line height and sizes per §04. Confirm Aletheia's licence before embedding it anywhere production-bound.
4. **Verify the logo is the current supplied artwork** in the right colourway (Mulberry on light, white on Mulberry/Rosewood/dark), with clear space and minimum size. Flag anything that looks like an earlier SFW/floral/heart exploration — those remain unapproved studies.
5. **Check any Group endorsement placement.** It belongs only in the website footer, with the exact spec above — remove it from decks, email signatures or any other context.
6. **Remove invented prices, packages or testimonials.** Confirm every service claim and figure with the Weddings team before it ships.
7. **Re-read the copy** against the six voice traits.
8. **Render it and look** at desktop and at a phone width (~390 px) for overflow, widows and cramped groups.
9. **Save as a new version.** Never overwrite the original.

## Reviewing work

Use the §09 checklist. First run the eight core checks: logo, colour, type, tagline, message, imagery, layout, production. Then run the format checks (§09, "Check the format you are making") — for a website, that includes the three-zone footer spec. Report one verdict: **READY** (relevant checks pass), **REVISE** (a rule is broken or the message is unclear) or **CLARIFY** (no approved rule fits). Cite the specific rule for each issue. Judge compliance and quality separately: different compositions can comply, and attractive work can still break a rule — resolve uncertainty with the brand owner before public release.

## Reference map (`references/brand-book-2027.md`)

| Need | Section heading to search for |
|---|---|
| Voice do/avoid, naming, website endorsement architecture, tagline | `## 01 / Foundation, voice & architecture` |
| Logo versions, slogan lockups, clear space, minimum sizes, misuse | `## 02 / Logo system` |
| Palette values (incl. Tuxedo), contrast table, colour roles | `## 03 / Colour system` |
| Typeface roles, sizes by format, tracking | `## 04 / Typography` |
| Grid, photography, video direction | `## 05 / Layout, imagery & video` |
| Website (incl. shared footer spec), proposals, deck grid and sequence | `## 06A / Website & presentations` |
| Reports, stationery, email, social, Instagram, YouTube, banners, merchandise, environments | `## 06B / Other applications & thumbnails` |
| Approval flow, file handoff, review-edition status | `## 07 / Governance & handoff` |
| Cross-application examples | `## 08 / Visual applications` |
| Review checklist and verdicts | `## 09 / Brand review checklist` |
