# therealheroesofecommerce.com

GitHub Pages + Jekyll. Push to `main` = live in ~1 min. No local build needed.
For a quick look before pushing there is `.claude/launch.json` (`site`):
it serves the repo root statically on :8123, which renders CSS, fonts
and images correctly but NOT Liquid — front matter and `{% include %}`
show up as literal text. Good for checking a stylesheet, useless for
checking the footer. It calls `py`, not `python`, which on Windows is
the Store stub.
Always `git pull` before starting — Shep edits and commits from his own machine.

Marketing site for a boutique CRO agency (Shep + one other person), built
around the Snapshot CRO Shopify app.

**The homepage was cut down 2026-12-29** (Shep's call: "tighter layout
and less content"): hero, three app cards, email signup, footer. See
`index.html` under Pages. The long page it replaced (bio card, The
Goods, PACE, Data Analytics, logo marquee, modals) is in git at
`4aa2273`; it had been `/welcome/` until 2026-12-11. `/welcome/` does
not respond.

The `/welcome/` version replaced **the comic page**, which was the homepage from 2026-12-06
to 2026-12-11: `comic-optimize-it-later.png`, one line of copy, a "Go to
newsletter" button to Substack, a header with the wordmark and a
"Contact me" link to LinkedIn, a small privacy link, and nothing else —
set end to end in Bryndan Write. It is in git, the PNG is still in the
repo, and it in turn had replaced the 2026-10-26 one-pager (the booth
drawing, "CRO is a test", Shep's letter and three text links) the same
way. The homepage changes often; before rebuilding it again, ask.

**Live but deliberately unlisted**: `/newsletter/` (the hub and all 125
issues), `/workshop/*` and `/cro-strategy/`. They keep working for
anyone with a link or coming from search. Shep's call, 2026-12-06 — the
archive was kept rather than redirected because it ranks, and the
workshop because someone Shep knows uses it as reference. Don't "fix"
the orphaning.

**One exception opened 2026-12-11, and it was not a decision — it came
with the homepage swap.** The new homepage includes
`_includes/site-footer.html`, which the comic page did not, and that
footer links `/newsletter/`. So the newsletter hub IS now linked from
the front door, which is exactly what "unlisted" meant it was not.
`/workshop/*` and `/cro-strategy/` are unaffected; nothing links those.
**Flagged to Shep 2026-12-11 and not yet answered** — if he wants the
hub orphaned again the fix is a footer that drops its Newsletter link on
`/`, not a change to the include, which 127 other pages share.

**`/cro-strategy/` is live again as of 2026-12-09** (Shep's call). It
came down 2026-12-06 and was a `noindex` meta-refresh stub to `/` for
three days; it has been restored byte-for-byte from the commit before
the stub, so it is the same page it was — hero and bio card, logo
marquee, four-step timeline, PACE cards, Data Analytics section, $150
booking card, three CTAs at
`https://cal.com/jason-shepherd-fblx2v/snapshot-cro`. The stub, and the
`sitemap: false` it carried, are gone.

It is live but **unlisted**, like `/newsletter/` and `/workshop/*`:
nothing links to it. The two links that used to, the footer include's
"Work with me" and the same item in `newsletter.html`'s nav, were
removed on 2026-12-06 and stay removed — Shep's call, 2026-12-09, asked
and answered when the page came back. It is reached by its URL and from
the newsletter issues that already link it. Don't "fix" this either; the
homepage still links to nothing on this site.

**Earlier cuts, for context.** The site was cut hard on 2026-11-25:
`hire-cro-agency.html`, `snapshot/` entire, `snapshot-insights.html`,
`demo/` (10 pages) and `learn/` (4) were deleted, 210 live URLs down to
192. All of it is in git; none of it was the only copy. `/snapshot/` is
being redone later — don't rebuild it from history without asking.

## Current facts (don't reintroduce stale numbers)

- App: **Snapshot CRO**, `https://apps.shopify.com/snapshot-cro` (old
  `/mousewhisperer` handle is dead). Pricing: starter (free) + advanced
  $199/mo with a 30-day trial. No middle tier.
- App: **Idiosync**, an email marketing platform,
  `https://apps.shopify.com/idiosync`. Its App Store listing is titled
  **"CT Email"**, not Idiosync — confirmed by Shep 2026-12-09 as the
  right listing. The homepage titles that card with the Idiosync mark and
  links here, so the name change across the click is expected. Not a
  broken link; don't "fix" it.
- CRO service: pricing is "based on scope" — the public $3,000/mo
  reference price was removed 2026-09-12 (Shep's call). Don't reintroduce
  a number without asking.
- Substack (`heroesofecommerce.substack.com`) is the email delivery channel
  only; this site is the canonical content home.
- Contact: the site pointed only at the **LinkedIn profile**
  (`https://www.linkedin.com/in/jasonsdshepherd/`) until 2026-12-09,
  when Shep asked for **shep@therealheroesofecommerce.com** in
  the homepage's "Contact me" modal. That is the first email address
  published on the site, and it is there deliberately. `privacy.html`
  still says contact is the LinkedIn profile — stale, and flagged under
  that page below.

## Pages

- **The comic page** — the homepage from 2026-12-06 to 2026-12-11, now
  in git only. Worth knowing it existed, because its decisions are
  quoted all over the current `index.html`'s comments, which were
  written while that page was the homepage and this one was `/welcome/`:
  wherever those notes say "the homepage", they mean the comic page.
  It was a header (wordmark left, "Contact me" to LinkedIn right), the
  comic, one line of Shep's copy, a "Go to newsletter" button and a
  privacy link, flush left on ONE axis at an 820px stage, set end to end
  in Bryndan Write, with no site footer. `comic-optimize-it-later.png`
  is still in the repo and used nowhere.
- `privacy.html` → `/privacy.html` — **the website's own privacy policy**,
  written 2026-12-06. Covers hosting logs (GitHub Pages), the newsletter
  and workshop email forms (Apps Script → private Google Sheet, Substack
  for delivery), and the fact that there is no analytics, no advertising
  and no cookie set by this site — which was true of every page when it
  was written: nothing on the site loaded a tag. Contact is the LinkedIn
  profile, not an email address. This is what the shared footer's
  "Privacy Policy" points at now.
  It was out of date from 2026-12-09, when that page's newsletter
  card embedded Substack in an iframe — the site's first third-party
  load, which this policy's "no cookie set by this site" did not
  cover. **That embed came out 2026-12-11** with the card it sat in, so
  the policy is accurate again on tags and frames: nothing on the site
  loads either. If an embed ever comes back, this is the page that has
  to say so, and the wording is Shep's call.
  **The webfont loose end was closed the same day.** Until 2026-12-11
  `/cro-strategy/`, `/newsletter/` and the 125 issues pulled Space
  Grotesk (and the issues, Spectral) from `fonts.googleapis.com` /
  `fonts.gstatic.com`, and the homepage joined them when `/welcome/`
  replaced the comic page. Both families are **self-hosted now** (Shep's
  call) — see Style — so **no page of the public site makes any
  third-party request**. The workshop decks still load IBM Plex from
  Google; they were left out deliberately, being unlisted and a separate
  look.
  **The policy was deliberately NOT changed** (Shep's call, 2026-12-11).
  Its sentences were already literally true while Google Fonts was in
  use — no tag, no frame, no cookie — and they are still true now, so
  there was nothing to correct. It simply does not mention fonts. If a
  third-party load ever comes back, this is the page that has to say so,
  and the wording is Shep's.
- `snapshot-privacy-policy.html` — **the Snapshot CRO app's policy**, a
  different document for a different thing. Still the one registered
  with Shopify. Styled off `site.css` with a 760px measure (`.wrap` is
  overridden) because it is prose end to end.
  `privacy-policy.html` is NOT a third policy: it is a redirect stub left
  at the old URL because that address is probably registered as the app's
  privacy link in the Shopify Partner Dashboard, where a 404 is a review
  problem. Delete it once that listing is repointed. It keeps the
  pre-redesign styling on purpose (Shep's call) and is the one page that
  does NOT load `site.css`.
  **Check whether the Partner Dashboard still links `/snapshot/`** —
  that page is a 404.
- An **idiosync privacy policy** was asked for on 2026-12-06 and is not
  written yet: Shep still has to say what idiosync collects. Don't guess
  at it.
- `newsletter.html` → `/newsletter/` — newsletter hub (latest issues +
  year-grouped archive, 125 issues). Live, unlisted. On `site.css` since
  2026-11-25; shared 1120 canvas.
- `watch.html` → `/watch/` — **a draft, added 2026-12-19** (Shep's
  layout; the URL is Claude's pick and can change). **The homepage's
  header** (wordmark, "Book 1:1 CRO Session" pill in Bryndan, the same
  420px phone sizes) since 2026-12-20 at Shep's ask — it launched with
  none; a change to that header on `index.html` belongs here too. No
  footer. Then "The Real Heroes of Ecommerce" in Bryndan, Shep's four
  paragraphs (2026-12-20), then three 16:9 videos joined by an amber
  dotted line with a break between each pair where a sentence will go.
  **The two break sentences are the only placeholders left**, and all
  three videos are the same file until there are three.
  The page opened on a **square video** until 2026-12-20, when Shep took
  it out because his text now opens the page; it is in git at
  `e55a755`. The h1 came down in size at the same time.
  **Typos fixed in his text**, flagged here per Style: "how the
  interact" → "how they interact" (missing word), "were build" →
  "were built", "its something" → "it's something". Everything else is
  verbatim, including "the Shopify apps you'll find below", which the
  videos stand in for.
  It is live but unlisted: nothing links it,
  `sitemap: false`, and a `noindex` meta — drop both when it is ready.
  **The videos play straight from `cdn.shopify.com`** (Shep's call,
  2026-12-19: he said not to download it into the repo). Muted,
  autoplaying, looping, no controls. **That is the public site's first third-party
  request since the fonts were self-hosted**, so "no page of the public
  site makes any third-party request" (under `privacy.html` and Style)
  is no longer true of `/watch/`, and `privacy.html` does not mention
  it. **Flagged to Shep 2026-12-19, wording not yet given** — it is
  his call, per that entry.
- `cro-strategy.html` → `/cro-strategy/` — the CRO session page. Live
  but unlisted, see above. On `site.css`, which it donated; keeps its
  own `<style>` block for what only it needs.
- `index.html` → `/` — **the homepage, rebuilt short 2026-12-29** (Shep's
  layout). Top to bottom:
  - **Header** unchanged: wordmark, "Book 1:1 CRO Session" pill. Its
    phone sizes now start at 480px, because the 420px ones overflowed;
    `watch.html` carries the same block.
  - **Hero**: h1, Shep's 2026-12-11 paragraph less its last two
    sentences, then his photo with a "Contact me" mailto button to its
    right. The button is contact rather than booking because the pill
    already books. `shep.jpg` is 200x200, so 104px is the most it takes.
  - **Apps for CROs**: three `.card`s, across on desktop and stacked
    below 800px. Snapshot and Idiosync keep their wordmarks, copy and
    App Store links. **Sitegeist is a PLACEHOLDER**: Snapshot's logo standing in, and
    Claude's line, no link. It needs Shep's copy, a URL and a mark.
  - **Get the newsletter**: `_includes/subscribe-email.html`, restyled
    in the page as `/newsletter/` does. Heading is Claude's.
  - Shared footer. The page has no script of its own.
  Bryndan Write is on headings and buttons via `--font-display`; body
  copy is Space Grotesk. The $150 price is now only on `/cro-strategy/`.

## Assets (root, all transparent PNG, Shep's own art)

- `logo.png` — 1000x225 wordmark. It sets its text on TWO lines beside
  the mascot, so the type is small for the canvas: each line is 81px
  where the earlier one-line mark was 135px. Header sizing is tuned to
  that (240px wide, 54px tall), not to the ratio — swap in a one-line
  mark and it will look oversized.
- `favicon.png` — 64x64 pixel face, the icon on every page. The
  `/snapshot/` pages that kept the app's own icon were deleted
  2026-11-25.
- `assets/logos/` — the seven client marks in `/cro-strategy/`'s
  marquee, sourced from each brand's own site 2026-11-25. They are
  normalised in CSS, not in the files: `grayscale(1)`, with
  `.is-light` adding `invert(1)` for the two light marks and
  `.is-square` sizing the one square badge. Don't use
  `filter: brightness(0)` — it flattens knockout text into the badge.
- `assets/logos/tools/` — `snapshot.png`, `ga4.svg`, `clarity.png`, the
  Data Analytics cards' marks. In use again since `/cro-strategy/` came
  back 2026-12-09. `snapshot.png` does the most work of any file here:
  `/cro-strategy/`'s header wordmark, a Data Analytics card mark, and
  the homepage's second card title. **`idiosync.png`** (920x270, added
  2026-12-09) is the homepage's third card title and nothing else. The
  folder name is a little wrong now — it holds Shep's own product
  wordmarks as well as third-party tool marks — but a rename would
  touch several pages for no gain, so it stays.
- `comic-optimize-it-later.png` — 1200x900. **The homepage.** The whole
  page is this image plus two buttons. Shep's art; the lettering is
  hand-drawn and has a typo in it ("otpimize") that is his and stays.
  The alt text carries the joke verbatim, because the joke is the page.
- `hero-booth-cro.png` — 1000x1000, the booth with a "Conversion rate
  optimization" sign and white panels. Was the homepage drawing
  2026-10-26 → 2026-12-06. Unused now but kept.
- `get-psyched.png` — 1000x1000, pixel-art superhero under hand-lettered
  "Get psyched". The homepage's hero art 2026-12-11 to
  2026-12-29; unused now but kept. The one
  art file here that is **opaque, not transparent** (24-bit, white
  background) — which is why it sits flat on the page with no frame.
  The lettering is in the drawing, so the alt text carries it.
- `hero-booth.png` — the earlier booth, yellow panels and an "ANALYTICS /
  Help 5¢" sign. Unused since the homepage's
  modals went 2026-12-29, but kept. (It was the `.explore`
  modals' art earlier on 2026-12-09, was briefly unused when those were
  deleted, came back the same day, and spent a few hours in the tall
  "The Goods" card on 2026-12-11 before Shep took the picture out of
  it.) Don't consolidate the booths.
- `heroes-lineup.png` — the old hero band, unused but kept.

Not art, but it lives with it — `assets/fonts/`, which holds all three
faces the public site uses. **Everything here is self-hosted; the public
site loads no font from Google.**

- `bryndan-write.woff2`, 23KB. Was the comic page's typeface end to end;
  since 2026-12-11 the only page using it is the homepage, on headings
  and buttons only. See Style for its many gotchas.
- `space-grotesk-latin.woff2` + `space-grotesk-latin-ext.woff2`, ~40KB
  the pair. The UI and body face everywhere. **One VARIABLE file per
  subset covering the whole 300–700 axis**, which is why site.css
  declares it once as `font-weight: 300 700` and not three times. Don't
  split it into 400/500/700 rules: that fetches the same file thrice.
- `spectral-*.woff2`, six files, ~125KB. The newsletter issues' article
  body only (`--font-read` in the newsletter layout). Spectral is
  STATIC, so each face is its own file: 400, 600 and a REAL 400 italic,
  each in latin and latin-ext.
- `OFL-SpaceGrotesk.txt`, `OFL-Spectral.txt`. Both families are SIL Open
  Font License 1.1, which is what makes self-hosting fine. **The licence
  has to travel with the font — leave these here.**

Subsetting: **latin and latin-ext only.** Google also serves a
vietnamese subset for both families; it was not taken, because nothing
on the site is in Vietnamese. Characters outside those ranges fall
through to the next font in the stack. The files came from Google's own
CDN, so they are byte-identical to what the site served before (Space
Grotesk v22, Spectral v15) — the swap changed no rendering.

## Content collections

- `_newsletter/*.html` → `/newsletter/<slug>/`, layout `newsletter`, hub
  `newsletter.html`. Migrated + future Substack issues. Docs are cleaned
  HTML (not markdown) wrapped in `{% raw %}`; front matter: `title`,
  `description`, `date`, `substack_url`. Content is verbatim — the casing
  rule below does NOT apply.
- `_layouts/newsletter.html` wraps posts in the site shell (header, nav,
  dateline, subscribe CTA, backlink). It moved onto `site.css`
  2026-11-25. **Every edit here lands on all 125 issues at once** — it
  is the most-repeated markup on the site, which is why its two dead
  nav links were the site's most-repeated 404s.
- Perspectives (republished pieces by other writers) was removed entirely
  2026-09-28 (Shep's call) — don't resurrect it from git history. If it
  ever comes back, republishing someone else's piece needs their written
  consent first.
- Migration script: `.claude/scripts/migrate_substack.py` (takes the
  Substack export zip).
- `_includes/site-footer.html` is the shared footer: Home · Newsletter ·
  Privacy Policy (`/privacy.html`), and nothing else. It renders on `/`, `/newsletter/`,
  the 125 issues and the two policy pages. **The homepage includes it
  again** as of 2026-12-11, having not between 2026-12-06 and then; it
  came back with the page that replaced the comic page, and it is what
  now links `/newsletter/` from the front door — see the note at the
  top of this file.
  `index.html` and `snapshot-privacy-policy.html` had no front matter
  before 2026-11-25, so Jekyll copied them verbatim and never ran
  Liquid on them; both now carry an empty front matter block so the
  include renders. **Check a page for literal `{{` / `{%` before
  adding front matter to it** — that is what broke the Pages build in
  `ab3aebc`.
- `_includes/subscribe-email.html` is the email-capture form (posts email
  only to the same Apps Script endpoint as the CRO lead form), used on the
  newsletter hub and the newsletter layout. **On the
  homepage too** since 2026-12-29.
- SEO stance: migrated newsletter pages self-canonicalize via `{% seo %}`.
  The Substack copies stay live and also self-claim (Substack can't emit
  cross-domain canonicals). This is intentional — do not "fix" it with
  noindex or by deleting either copy.

## Workshop data decisions

- **Back online 2026-10-20** at the attending team's request: the
  `- workshop` exclude added 2026-10-09 is gone, so `/workshop/*` is
  published again. No live page links to it — the Office Hours repoint
  stands and the deck is reachable by URL only. Don't re-exclude it
  without asking.

- Scale target is ~100 low-concurrency users: Google Sheets + Apps Script
  is the right backend — do NOT propose Firebase/Supabase/auth systems.
- Email-as-identity is fine (Shep's explicit call, 2026-09-11): no
  passwords, honor system. Nothing sensitive is collected.
- Each workshop session gets its OWN Apps Script deployment + sheet
  (Shep's call, 2026-09-15). Pace workshop → `rhoe-workshop-submissions`
  (`ENDPOINT` in workshop.js, answers.html); analytics workshop →
  `rhoe-analytics-workshop-submissions` (`ANALYTICS_ENDPOINT`,
  analytics-answers.html); expert review & roadmaps workshop (session 3,
  `roadmaps.html` + `review-*.html`) → `rhoe-roadmaps-workshop-submissions`
  (`ROADMAPS_ENDPOINT`; the PDP review is one page, review-pdp.html,
  saved to localStorage as they click and sent as one `pdp-review` row).
  Session three v2 (`er-*.html`, 2026-09-29) is the CXL-style PACE expert
  review. It starts at er-ad.html: attendees pick one of six brands
  (Meta Ad Library links), record the ad's hook/offer/format and where
  it landed, and paste the PDP url — that prefills setup and shows on
  the A page. Then one page per stage (P/A/C/E), each with notes + a 1–10 urgency
  scale, stored under `workshop_review_pace` (key order in
  `REVIEW_ORDERS`, workshop.js), sent from er-e.html as one `pace-review`
  row to the same `ROADMAPS_ENDPOINT`; er-prioritize.html ranks the four
  stages as drag cards. Bonus round: er-feedback.html turns
  customer feedback (on-page/Google reviews, Meta comments, Reddit,
  support tickets) into individual tasks (stage + source + 1–10
  urgency, kept in localStorage `workshop_feedback_tasks`, sent as one
  `pace-feedback` row); er-prioritize-2.html is round 2 — the stages
  plus those tasks, starting from the round-1 order. Both prioritize
  pages share er-prioritize.js. er-conclusion.html closes the deck.
  v2 is the live session: the workshop contents page links only er.html
  (2026-09-29); v1 pages still exist but are unlisted. Don't consolidate
  them; follow the same pattern for future sessions (script template:
  `.claude/scripts/analytics-workshop-apps-script.gs`).
- Slide order per session lives in the deck table at the top of
  `workshop/workshop.js` — add new pages there, not just as links.
- The contents page is `workshop/index.html` (`/workshop/`).
  `workshop/contents.html` is a noindex redirect stub to it.

## Style

**TWO looks now, not four** (Shep's call, 2026-11-25). The public site
is one system; the workshop decks are the other. The `/snapshot/` look
and the separate "marketing pages" look went with the pages that wore
them.

**`assets/css/site.css` is the system, and `/cro-strategy/` is where it
came from** — Shep picked that page's styling and it was lifted out so
every page draws from one file instead of four drifting copies. It
owns the tokens, base type, `.wrap`, the header bar, nav, buttons, the
card primitive, `.eyebrow` and the footer. A page's own `<style>` block
keeps only what that page alone needs.

- **Link `site.css` BEFORE the page's `<style>`** so the page can still
  override. Every page does.
- Corners are **8px** everywhere. Every 999px pill on the site was
  squared 2026-11-25 — don't reintroduce one.
- Cards are `--card-radius` + `--card-shadow`. The old
  `--radius`/`--shadow` names are gone.
- `--accent` (#ffc42a) **cannot carry text on white**. It is only ever
  a fill or a highlight, with dark text on it.
- `.btn--primary` / `.btn--ghost` must stay AFTER `.btn` in source
  order — same specificity, and they were once above it, which made
  both hero buttons black.
- `_includes/site-footer.html` is the shared footer. Markup only:
  styling lives in `site.css`. Three links, no others — and not on the
  homepage.
- Normal capitalization throughout, including nav items and buttons —
  Shep's call, 2026-10-05. Don't lowercase them.
- `newsletter.html` and the newsletter layout keep a **sticky** header.
  That is behaviour their year headers need, not a style difference.

**The homepage is the carve-out, and it is half of what it used to be.**
It takes all of `site.css` — 8px corners, the amber pill, the shared
footer, the 1120 canvas — plus Space Grotesk for body copy, and uses
**Bryndan Write**, self-hosted at `assets/fonts/bryndan-write.woff2` and
copied from the idiosync repo, on its headings and buttons only, via its
own `--font-display`. `.eyebrow` is excluded.

Until 2026-12-11 the carve-out was bigger: the comic page re-pointed
`--font` at Bryndan Write and was set in it end to end. That page is
gone, so **no page on the site is now set in Bryndan Write throughout**
— it is a display face only. The notes below were written when it was
both, so read "the homepage" in them as "wherever Bryndan Write is
used".
Things that follow from the face, and that will bite anyone editing it:

- **It ships ONE weight.** `font-synthesis-weight: none` is on the body,
  so a bold request degrades to regular rather than being faked. The h1
  is 400 and nothing is above 500. Hierarchy is carried by scale.
- It has no italic either, so `<em>` is a browser-synthesized slant.
- **It is not the raw FontSpace TTF.** That one has no curly quotes, no
  em dash and no ellipsis, all of which are in Shep's letter. The file
  here is the patched + Latin-1-subset build; the only way to regenerate
  it is `.claude/scripts/build-bryndan-woff2.py` in the idiosync repo.
- It is wider than Space Grotesk, so display sizes come down and
  measures go up relative to the other pages.
- `font-synthesis-weight: none` has to stay in the page's own block —
  `site.css` does not set it, because every other page is set in a face
  that has a real bold.
- **The licence is unresolved and that was a decision.** The FontSpace
  page says "Freeware" and nothing more, a commercial-use question there
  went unanswered for six years, and the embedded copyright is
  FontForge's default placeholder. Shep shipped it on idiosync
  2026-10-13 and brought it here knowingly. Don't quietly re-open it; if
  a claim ever arrives the swap is one `@font-face` and one `--font`
  line, and Shantell Sans (Google Fonts, OFL) is the closest match.

**Self-hosted fonts, since 2026-12-11** (Shep's call). Space Grotesk and
Spectral used to come from `fonts.googleapis.com` on every page that
used them; both are now served from `/assets/fonts/` and declared in a
single `-face` block at the top of `site.css`. The point was
privacy, not speed: Google Fonts sets no cookie but sees the IP of
everyone who opens the site, and after the homepage swap that included
the front door. **The public site now makes no third-party request at
all.** Three things not to undo:

- The `-face` rules live in `site.css`, including Spectral, which
  only the newsletter layout uses. That keeps all font loading in one
  file, and costs nothing: a browser fetches a face only when something
  matches it.
- Each page `preload`s just the subset it needs first — Space Grotesk
  latin, plus Spectral 400 latin on the issues. `crossorigin` is
  required even same-origin, or the browser fetches the file twice.
- The `/snapshot/` cache-hit comments that used to sit above the Google
  links are gone with them. They argued a shared-CDN benefit that no
  longer exists and named a page deleted in November.

**Workshop pages** (`workshop/*`) — the rendered-markdown/terminal
document look (IBM Plex Mono/Sans, `workshop/style.css`). They do NOT
load `site.css` and were deliberately left out of the 2026-11-25
unification (Shep's call, asked and answered). They also still pull IBM
Plex Mono + Sans from `fonts.googleapis.com`, which is why "no
third-party request" above is said of the PUBLIC site and not of
`/workshop/*` — left out of the 2026-12-11 self-hosting for the same
reason, and ~60 files is the other half of it. The casing rules there:

- **Section headings** (`<h1>` with the `## ` prefix): all lowercase —
  "how we work with clients", "notable posts"
- **Bullets / list items**: start lowercase
- **Taglines** (`// ...`): all lowercase (proper nouns keep caps)
- **Link labels + `(notes)`** in lists: lowercase
- **Page titles** (`h1.title`) and `<title>`/meta tags: normal
  capitalization — "Snapshot CRO", "Conclusion"
- **Paragraph body text**: normal sentence case
- **Proper nouns** (Shopify, Snapshot CRO, Google) keep their
  capitalization everywhere

Shep writes with auto-capitalizing tools and pastes copy in inconsistently —
normalizing pasted copy to the destination page's pattern is Claude's job,
every time.

**Typos in Shep's copy**: fix a missing word or mis-capitalization that
breaks the meaning. Do NOT "fix" grammatical quirks that could be
deliberate, or creative spellings ("secret layer", "tons of nonsense") —
when in doubt, keep it verbatim and flag it instead.

**Newsletter lists**: the homepage has carried no post list since the
2026-10 redesign, and the page that is the homepage as of 2026-12-11
does not carry one either — it links the newsletter only through the
shared footer. The hub shows the
latest 3 plus the full year-grouped archive, which IS uncapped
(`newsletter.html`). Keep the archive complete — the length "shows
commitment" (Shep).

**EXCEPTION: newsletter posts** (`_newsletter/*.html`) keep their exact
source formatting and capitalization. Never restyle article content.
