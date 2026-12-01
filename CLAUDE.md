# Linus Virebrand: portfolio site

The user's public CV portfolio. The user writes in Swedish; reply in Swedish. The site is bilingual: English (default) and Swedish, with an EN | SV switch on every page.

## Where it lives

- Source: this folder. Content is the JSON block `site-data` in `index.html`; `app.js` renders it; `site.css` is shared by all pages.
- Pages: `index.html` (home), `sundmark.html` (Sundmark World Builder case study), `media.html` (demos with videos).
- Swedish:
  - Home: the JSON keeps English in the plain fields and Swedish in an `sv` object beside them (top level, each project, each experience item). An empty Swedish field falls back to English. `app.js` holds the interface words in `UI`.
  - The language comes from `?lang=sv|en`, then the visitor's last pick (`localStorage` key `portfolio-lang`), then the browser language.
  - `sundmark.sv.html` and `media.sv.html` are Swedish copies of the English pages. When you change an English page, change its Swedish copy too.
  - On the Swedish home page, links to `sundmark.html` and `media.html` go to the `.sv.html` copies (`SV_PAGES` in `app.js`).
- Look (2026-12-01, the user: the moving lines made it look AI-made; wanted it more serious, stylish and easier to navigate):
  - `theme.css` is loaded by every page after its own styles: colours (light and dark), Inter / Inter Tight, the top bar, the EN / SV switch and the buttons.
    `site.css` holds the home page and demo page components.
  - No motion: no terrain canvas, no tilt, no rise-in, no counting numbers. `fx.js` is no longer loaded by any page; do not add it back.
  - Sentence case everywhere, no spaced monospace capitals, no icons in the menu, buttons or labels, no glow.
  - The hero ends with a large picture of the work: `hero` in the JSON (`src`, `alt`, `caption`, Swedish in `hero.sv`).
  - `jonkoping` in the JSON: the Jönköping section (map, facts, points, gallery with `caption` and an honest `label` per picture). `timeline`: the
    development timeline of MySurvivalGame (dates as 2026-09-26 or 2026-10-29 – 11-03; app.js writes them out per language). Source material and
    the facts behind every number: `source/update-2026-11-30/README.md`.
  - Project pictures that link somewhere show a label with the link's text (the user found it unclear that the picture could be clicked).
  - The menu has six links since Jönköping was added: Work, Jönköping, Experience, About, Demos, Contact.
  - Never show the armor (the user, 2026-12-01).
- Icons: `ui.js` is shared by all pages. It holds the line icons (still used for the back arrow, the contact links and the back-to-top button) and the flags, which `theme.css` hides.
  - Static pages write `<i data-icon="name"></i>`; `app.js` calls `PortfolioUI.icon(name)`.
  - The JSON picks icons with `factIcons` (one per fact) and `icon` on each `approach.areas` item; the Swedish areas use the English icons by position.
  - The top bar is sticky, and the menu underlines the section on screen.
  - `sundmark*.html` do not load `site.css`; they load `theme.css` after their inline styles, which sets their colours, type, bar and title.
- 3D models: the `models` block in the JSON drives a `<model-viewer>` section (pinned to @google/model-viewer 3.5.0 on jsdelivr, loaded only near the section).
  - Files live in `models/*.glb`, with 480×360 WebP thumbnails at `img/model-*.webp`. They are Tripo AI models from Chaos Crown (`Documents\Unreal Projects\RTSTemplate`) and the APC from MySurvivalGame.
  - They were converted in Blender: decimated to at most 55 000 triangles, textures at 1024 px, centred, longest side 2 m. Keep each GLB under about 4 MB.
  - The APC is different: its weathered paint is a node setup glTF cannot carry. It was baked from `APC_rigged.blend` (exterior only, 120 000 triangles, 2048 px colour and normal maps, Draco-compressed, 2.6 MB). model-viewer fetches the Draco decoder from gstatic.com.
  - "Tripo" in the user's messages means Tripo AI. Describe each model by what was actually done to it.
- Static build for normal hosting: `python build_static.py` writes `dist/` (complete HTML documents, theme.css, img/, media/*.mp4).
  - Target: Vercel, imported from a GitHub repo of this folder. `vercel.json` runs `python3 build_static.py` and serves `dist/`; `.gitignore` keeps `dist/` and `source/` out. Custom domain `portfolio.amastack.com`. The DNS for amastack.com is on Cloudflare (CNAME, DNS only).
  - The user pushes and deploys themselves. Pushing or deploying needs the user's own login and a go-ahead each time.
- claude.ai copy: https://claude.ai/artifact/NDaB2uHkRd2P6UXdHtM3rf. It is private until the user shares it.
  - Capabilities: artifact, assets, user. The owner gets an in-page "Edit site" editor; "Save & publish" republishes `index.html` as the same shell with new JSON.
  - To update, publish `index.html` with that `url`, `root` = this folder, and `files` for any changed support files (also the `.sv.html` pages).
  - If the user may have saved edits in the page, read the live artifact first and merge.
- `source/`: original PNGs and WebM recordings. They are not published.
- `build_media.py`: the script ChatGPT used for the walkthrough videos.
- `build_trailer.py`: the Sundmark trailer, about 50 s at 1600×672.
  - It is cut from the stills in `img/`, with camera moves, title cards and captions in English and Swedish.
  - Output: `media/trailer-en.mp4`, `media/trailer-sv.mp4` and a text-free `img/trailer-poster.jpg`.
  - It is labelled "Sequence of stills". Replace it with real footage once that is recorded in MySurvivalGame.

## Rules

- Do not publish the phone number or the birth date.
- The email `linusvirebrand@gmail.com` is on the site at the user's request. Suggest a separate address against spam.
- Credit honestly. The user designs and directs; code is written with AI assistants. Never overclaim.
  - Every sentence must be something the user can defend in an interview.
  - The AI models used across the projects: Gemini, GPT, Grok and Claude (plus Codex).
  - DevMind, DateMe and VoxelCommander come from the user's own profile document; Claude has not verified them.
- Label footage honestly: "Recorded gameplay" versus "Sequence of stills" (Swedish: "Inspelat gameplay" versus "Sekvens av stillbilder").
- Swedish text says exactly what the English says, no more.
- Images: web JPG, at most 1600 px wide, about 50–300 KB. Covers are 16:9.
- Art in the Unreal shots comes from licensed packs. Keep the credit line in the footers.
- Others edit this folder too: ChatGPT and the user. Check what changed before building on it (`git status`, `git diff`; the folder is a git repo on `main`).
  - JSON must stay valid.
  - `cover.src` must match `img/[a-z0-9_-.]+.(jpg|png|webp)`.
  - Links must be `https://`.

## Project weight (the user, 2026-10-28)

- The three big projects, each weeks to months of work: **MySurvivalGame** (Sundmark, featured), **DevMind** and **DateMe**.
- VoxelCommander, Chaos Crown and CastleDefence are small tests. They carry `"tier": "small"` and render in the "Smaller tests" group. Do not give them case studies or big claims.
- Case studies (`cases` in the JSON) cover DevMind (file locks and git) and DateMe (sign-in and sessions). Every step in them was read from the code.
- DevMind's code is not published (the user's choice, 2026-10-28), so its card has no code link. A history-free `public` branch exists locally in `Desktop\DevMind` if that changes. The private `DevMind` repo keeps the old history with a leaked key; never make it public.
- The projects grew through many rounds of tests and changes with several AI models: Gemini, GPT, Grok and Claude. Credit them that way; do not ask the user for polished explanations.

## Open work (assessment 2026-10-28, highest value first)

1. **Code to inspect.** Add "Code" links to public repos: VoxelCommander and DevMind, and possibly a cleaned MapGen repo without purchased assets. Ask the user which repos may be public.
2. **Show the user's own skill.** Write short case studies for VoxelCommander and DevMind: the hardest problem, the decision taken, what was learned. They need input from the user.
3. **Real visuals.**
   - Screenshots for DevMind, DateMe and VoxelCommander (the user provides them).
   - Real Unreal footage instead of the still slideshows: a walk through the test facility and a fly-over of Kvarnvik. This has to be recorded from the MySurvivalGame project, in a session working there.
4. **CV.** The user does not want a target role or "what I am looking for" on the site; show skills and how they work instead (the "approach" section). The CV in `Desktop\Linus CV` contains the phone number and home address, so it cannot be linked as it is.
5. **Fewer cards per game.** Merge the three MySurvivalGame cards (Sundmark, Test Facility, Kvarnvik Landmarks) into one strong card.
6. **Missing details.** Years for DevMind, DateMe and VoxelCommander; a link for VoxelCommander.
7. ~~Deploy on Vercel and connect `portfolio.amastack.com`.~~ Done 2026-10-28: Vercel project `portfolioweb` (also https://portfolioweb-lyart-one.vercel.app), repo `Crutz69/Portfolio` (public); every push to `main` redeploys.

Source material about the game (MySurvivalGame, Sundmark MapGen, test facility) is in `C:\Dev\MySurvivalGame`; see `DEMO_MAP_PLAN.md` there. Do not edit that repo from this project.
