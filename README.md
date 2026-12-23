# Studio Five Weddings brand skill

A Claude Code (Agent Skill) for applying the *Studio Five Weddings Branding Guidelines 2027* (Edition 16 / REVIEW) to any piece of work — website pages, proposals and decks, email signatures, social posts, YouTube thumbnails, merchandise and more.

Mirrors the structure of Studio Five Group's other entity-brand skills (Corp, Spaces).

## Install

Copy this folder into a project's `.claude/skills/` directory (or a user-level `~/.claude/skills/` directory) as `studio-five-weddings-brand/`. Claude Code picks it up automatically and applies it whenever a request mentions Studio Five Weddings, its colours (Mulberry/Silk Blue/Rosewood/Blush/Tuxedo), its typefaces (Cormorant Garamond/Aletheia/Jakarta), or asks for a brand-aligned review.

## Contents

- `SKILL.md` — the rules that apply to almost every job: colour, type, logo, naming/website architecture, voice, format defaults, review checklist.
- `references/brand-book-2027.md` — full markdown edition of the 102-page source PDF, section by section.
- `assets/tokens.css` — CSS custom properties for the five-colour palette, type roles, layout tokens and the website shared-footer spec.

## Status

Edition 16 of the source brand book is marked **REVIEW**. The five-colour palette, Aletheia accent font and retained original artwork are confirmed. The logo family is selected — **P1 primary** (stacked) and **02 horizontal** — but still needs a physical/production proof before release. Master logo vector files are not bundled here — request the current authoritative artwork from the Weddings brand owner before any production use.

## What changed from Edition 6

- Colour tokens renamed (same hex values): Berry → **Mulberry**, Porcelain Blue → **Silk Blue**, Warm Wine → **Rosewood**, Light Neutral → **Blush**.
- A fifth token added: **Tuxedo** `#231F20` (logo ink — signature and select utility copy on light fields).
- New naming/website-architecture rules: a three-zone website footer (entity · links · *part of* + original Studio Five Group artwork, linking to `studiofive.group`), with an exact spec (Inter Regular 13px label, Group artwork 136px wide, 24px mobile side padding). This endorsement is website-footer only — never in decks or email signatures.
- The logo family is now **selected** (P1 primary, 02 horizontal) rather than an open revision study, and an optional secondary slogan lockup (*Thoughtfully curated*) is formally specified for both primary and horizontal variants.
