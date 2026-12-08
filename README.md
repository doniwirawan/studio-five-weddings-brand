# Studio Five Weddings brand skill

A Claude Code (Agent Skill) for applying the *Studio Five Weddings Branding Guidelines 2027* (Edition 6 / REVIEW) to any piece of work — website pages, proposals and decks, email signatures, social posts, YouTube thumbnails, merchandise and more.

Mirrors the structure of Studio Five Group's other entity-brand skills (Corp, Spaces).

## Install

Copy this folder into a project's `.claude/skills/` directory (or a user-level `~/.claude/skills/` directory) as `studio-five-weddings-brand/`. Claude Code picks it up automatically and applies it whenever a request mentions Studio Five Weddings, its colours (Berry/Porcelain Blue/Warm Wine), its typefaces (Cormorant Garamond/Aletheia/Jakarta), or asks for a brand-aligned review.

## Contents

- `SKILL.md` — the rules that apply to almost every job: colour, type, logo, voice, format defaults, review checklist.
- `references/brand-book-2027.md` — full markdown edition of the 102-page source PDF, section by section.
- `assets/tokens.css` — CSS custom properties for the four-colour palette, type roles and layout tokens.

## Status

Edition 6 of the source brand book is marked **REVIEW**. The palette, Aletheia accent font and retained original artwork are confirmed; logo revision and implementation guidance await sign-off. Master logo vector files are not bundled here — request the current authoritative artwork from the Weddings brand owner before any production use.
