# LOOM Creative Hub — the website, handed over

This file is the memory of the project. Read it first, whoever you are (ChatGPT Codex, Claude Code, any coding agent, or a human). CLAUDE.md is an identical copy for Claude.

## What this is

- The live website of **LOOM Creative Hub · Athens** — https://loomcreativehub.com
- Owner: **Angie Simon**, founder & director (angiesimon@loomcreativehub.com, hello@loomcreativehub.com).
- Built on **7 October 2026** in one evening with Claude, in the Viral Passion / AiWonderLab office (Tatoiou 56, Athens), with Angie present. Three commits: initial, "Publish the LOOM Creative Hub website", "Phone navigation: a hang tag on the loom and a map of the whole cloth".
- Handed over to Angie on **30 October 2026** so she can change anything she wants, with her own Claude.

## Where it lives and how it goes live

| Thing | Where |
|---|---|
| Code | this repo, `main` branch |
| Hosting | **GitHub Pages**, branch `main`, folder `/` (root). HTTPS enforced, certificate valid to Jan 2027. |
| Domain | `loomcreativehub.com` + `www`, registered at Squarespace Domains (registrant: LOOM Creative Hub Athens), DNS on Google Cloud DNS. A/AAAA → GitHub Pages, `www` CNAME → `ai-wonderlab.github.io`. |
| Publish | **Every push to `main` is live within about a minute.** There is no build step, no bundler, no framework. |

Do not delete or rename: `CNAME` (keeps the custom domain), `.nojekyll` (tells GitHub to serve files as they are).

## Structure

- `index.html` — **the whole site in one file** (~215 KB): HTML + one `<style>` block + one `<script>` block. Edit this file to change anything.
- `a/` — all images and videos (WebP + MP4, ~22 MB with the Paris films). Posters for videos end in `_p.webp`.
- `404.html` — "Loose end" page.
- `og.jpg`, favicons, `robots.txt`, `sitemap.xml`.
- Fonts come from Google Fonts: Oi, Roboto Flex, Noto Serif Display, Covered By Your Grace, Mynerve.

### The concept: a cloth you pull apart

The site is one long cloth. Each section is a `<section class="band" data-weft="colour" data-name="…" data-says="…">`. The phone navigation ("hang tag") and the "map of the whole cloth" read `data-name` / `data-says` from the sections, so keep those attributes when you add or rename a section.

Sections, in order (ids in `index.html`):

1. `pull` — hero. "There is a loose thread on this cloth. Pull it."
2. `hub` — who we are. People make culture, departments make decks.
2b. `paris` — fresh off the plane: "Tsakiris Mallas takes Paris", the autumn 2026 PR trip, told with LOOM's own three horizontal films from the trip (the ones on @loomcreativehub__ — Angie's choice, not the creators' vertical edits). A sticky stage: a framed 16:9 screen under the masthead; Paris by day in the fog, then night, and the screen cuts film to film as you scroll (1/3 jour, 2/3 iconique, 3/3 camera). Captions under the screen are the films' own Instagram captions. Tap the screen for the film on screen, whole, with sound. Files: `a/pr_{jour,iconique,camera}.mp4` (1280×720, with sound), `_s.mp4` (854×480, silent, used on phones), `_p.webp` posters. Its own `<script>` sits just before `</body>`. Added 12 December 2026.
3. `five` — the five threads (what we do), index of the next five.
4. `t-question` — thread one: cultural analysis & market research ("your cultural translator").
5. `t-direction` — thread two: creative consulting ("your spirit guide").
6. `t-story` — thread three: creative content & storytelling ("your creative friend").
7. `t-room` — thread four: PR & cultural communication ("your designated driver").
8. `t-whatif` — thread five: creative lab projects (interactive pattern painter).
9. `whole` — case study, all five threads on one job: φεταλόβερ for Τυροκομείο Καλομοίρης.
10. `people` — LOOMístas, the team.
11. `edu` — we also teach (Athens College lifelong learning course, Oct–Nov 2026 — done).
12. `clients` — got loomed: Tsakiris Mallas, Levi's, Τυροκομείο Καλομοίρης, L'Oréal, Athens College, Sinsay, Golden Gym, The Tidy Guru, FAOS, Sun of a Beach, Blue Sails, Rom Com, Candelinas, …
13. `knot` — say hello. "The person is still the point." — Angie Simon. hello@, Instagram, LinkedIn.

## How to work on it

1. Open the repo in ChatGPT Codex (chatgpt.com/codex) or Claude Code and say what you want changed. Everything is in `index.html`.
2. To add an image or video: drop it in `a/` as WebP (images) or MP4 + a `_p.webp` poster (video), reference it from `index.html`.
3. Commit and push to `main`. Check https://loomcreativehub.com a minute later (hard refresh: GitHub Pages caches for 10 minutes).
4. If something breaks, `git revert` the last commit and push. Nothing else needs to be undone.

## Known facts, so nobody re-discovers them

- The old site was `loomcreativehubathens.com` — it is now dead (404). Only `loomcreativehub.com` matters.
- Instagram handle is `loomcreativehub__` (two underscores).
- The repo describes itself as "built files" because the first version was generated inside a Claude session; there is no separate source. `index.html` **is** the source now.
- Text is in English with Greek words kept on purpose (φεταλόβερ, τριαλαλούμ, LOOMístria). Keep the voice: short, playful, no corporate.
