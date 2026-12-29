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

Do not delete or rename: `CNAME` (keeps the custom domain), `.nojekyll` (tells GitHub to serve files as they are), `google14aaf07169c84b09.html` (proves to Google Search Console that the site is LOOM's; without it the site is no longer verified).

## Structure

- `index.html` — **the whole site in one file** (~215 KB): HTML + one `<style>` block + one `<script>` block. Edit this file to change anything.
- `a/` — all images and videos (WebP + MP4, ~22 MB with the Paris films). Posters for videos end in `_p.webp`. Some belong to the first version and are not on the page any more.
- `f/` — Neutral Face Bold, the headline font, with its licence note.
- `404.html` — "Loose end" page.
- `og.jpg`, favicons, `robots.txt`, `sitemap.xml`.
- Fonts: **Neutral Face** (headlines, from `f/`, capitals only, no Greek), **Montserrat** (everything you read), **Manrope** (Greek, since the other two have none), Oi (the loud one), Covered By Your Grace + Mynerve (handwriting), Roboto Flex (only where the width of the letters moves). No serif and no italics: Angie does not like them. Greek in capitals carries no tonos: wrap Greek in `lang="el"` and the browser drops it.

### The concept: a cloth you pull apart

The site is one long cloth. Each section is a `<section class="band" data-weft="colour" data-name="…" data-says="…">`. The phone navigation ("hang tag") and the "map of the whole cloth" read `data-name` / `data-says` from the sections, so keep those attributes when you add or rename a section.

Sections, in order (ids in `index.html`), after Angie's rounds of 29 December 2026:

1. `pull` — hero. "There is a loose thread on this cloth. Pull it." Its speed is `PACE` in the script; `#pull` is 760vh / PACE.
2. `five` — the five threads (what we do), index of the next five. The first band on the loom: its stage is sticky, and the reed comes down over the first 0.9 screens (`firstEl` in the script, `data-land`).
3. `t-question` — thread one: cultural analysis & market research ("your cultural translator").
4. `edu` — we also teach.
5. `t-room` — thread two: PR & cultural communication ("your designated driver"). Boarding pass, Athens → Paris.
6. `paris` — "Tsakiris Mallas takes Paris", the autumn 2026 PR trip, told with LOOM's own three horizontal films from the trip (the ones on @loomcreativehub__ — Angie's choice, not the creators' vertical edits). A sticky stage: a framed 16:9 screen under the masthead; night, then Paris by day in the fog, then night again (Angie: the white one in the middle, to break it); the screen cuts film to film as you scroll (1/3 iconique, 2/3 jour, 3/3 camera). Captions under the screen are the films' own Instagram captions. Tap the screen for the film on screen, whole, with sound. Files: `a/pr_{jour,iconique,camera}.mp4` (1280×720, with sound), `_s.mp4` (854×480, silent, used on phones), `_p.webp` posters. Its own `<script>` sits just before `</body>`. Added 12 December 2026. No text under it, by Angie's choice.
7. `events` — creator events: PR + content + campaign. General on purpose, no captions. Photos are Angie's own picks from the FAOS wrapping party, plus the two Sinsay creators she asked for and one from Kalomiris at Glug Glug. Clean photos only here: never one with lettering set on top of it.
8. `t-story` — thread three: creative content & storytelling ("your creative friend"). The strip of reels, on its own: no giant word behind it (Angie took "scroll-stopping" out).
9. `campaigns` — one word, "Campaigns", and one long mixed row of stills that passes under it (Kalomiris, Tsakiris Mallas × Blue Sails, Golden Gym Run Club). No titles, no captions. The order of the pictures is the order in the HTML; each `<img>` carries its height, tilt and lift in `--h --r --y`.
10. `lens` — LOOM LENS, a mini campaign inside the campaign.
11. `t-direction` — thread four: creative consulting ("your spirit guide"). A line that gets lost and finds its way out.
12. `t-whatif` — thread five: creative lab projects (interactive pattern painter), then "Play that works." with Iliana's three posters.
13. `clients` — got loomed: the client list, in Angie's order, all in Latin letters and in one font.
14. `knot` — say hello. hello@, Instagram, LinkedIn. No quote and no credits line for now.

The client list holds only names Angie has confirmed; ask her before adding one. She took some early showcase work and lines out on purpose, so ask her too before bringing anything back from the first version.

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
- **No long dashes on the page** (neither the em nor the en dash), in visible text, titles, alt text or the share image. Angie's rule. Use a comma, a colon, a full stop or `·`.
- `og.jpg` is a 1200×630 picture of the opening screen. If the words of the opening change, take it again.
