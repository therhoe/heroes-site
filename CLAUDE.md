# therealheroesofecommerce.com

GitHub Pages + Jekyll. Push to `main` = live in ~1 min. No local build needed.
Always `git pull` before starting — Shep edits and commits from his own machine.

Marketing site for a boutique CRO agency (Shep + one other person), built
around the Snapshot CRO Shopify app.

**The homepage is one comic and two buttons** (Shep's call,
2026-12-06). `index.html` is the live homepage: the comic
`comic-optimize-it-later.png`, a "Go to newsletter" button to Substack,
a "Contact me" button to LinkedIn, and a small privacy link. No header
bar, no wordmark, no nav, no site footer, no copy. That replaced the
2026-10-26 one-pager (the booth drawing, "CRO is a test", Shep's letter
and three text links) wholesale; it is in git. **Anything added here has
to beat "nothing"** — that bar is the page's whole design.

**Live but deliberately unlisted**: `/newsletter/` (the hub and all 125
issues) and `/workshop/*`. They keep working for anyone with a link or
coming from search; nothing on the site links to them from the front
door. Shep's call, 2026-12-06 — the archive was kept rather than
redirected because it ranks, and the workshop because someone Shep knows
uses it as reference. Don't "fix" the orphaning.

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
  right listing. `/welcome/` titles that card with the Idiosync mark and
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
  `/welcome/`'s "Contact me" modal. That is the first email address
  published on the site, and it is there deliberately. `privacy.html`
  still says contact is the LinkedIn profile — stale, and flagged under
  that page below.

## Pages

- `index.html` — the homepage: header (wordmark left, "Contact me" to
  LinkedIn right), the comic, one line of Shep's copy, a "Go to
  newsletter" button to Substack, and a privacy link. Everything is
  flush left on ONE axis, which is why the header's `.wrap` is pulled in
  to the stage width (`--stage`, 820px) instead of running to the shared
  1120 — otherwise the wordmark sits left of the picture under it. The
  comic is the site's one 12px corner (everything else is 8px) with a
  lighter shadow than `--card-shadow`, plus a white fill and a hairline,
  because the PNG is transparent and a radius has nothing to bite on
  without them. The header control is the outline style, not site.css's
  amber `.cta`: the amber is spoken for by the newsletter button.
  It is **set in Bryndan Write, not Space Grotesk** — see Style. That
  matters more than it used to: the comic's own lettering is hand-drawn,
  and a geometric sans under it reads as two documents stacked. It takes
  `site.css` for tokens, 8px corners, `.wrap` and `.btn`, but does NOT
  include `_includes/site-footer.html` — the one privacy link is its own
  markup, on purpose. The stage is capped at 820px, not the shared 1120:
  past that the hand lettering looks like a blown-up screenshot.
- `privacy.html` → `/privacy.html` — **the website's own privacy policy**,
  written 2026-12-06. Covers hosting logs (GitHub Pages), the newsletter
  and workshop email forms (Apps Script → private Google Sheet, Substack
  for delivery), and the fact that there is no analytics, no advertising
  and no cookie set by this site — which was true of every page when it
  was written: nothing on the site loaded a tag. Contact is the LinkedIn
  profile, not an email address. This is what the shared footer's
  "Privacy Policy" points at now.
  It was out of date from 2026-12-09, when `/welcome/`'s newsletter
  card embedded Substack in an iframe — the site's first third-party
  load, which this policy's "no cookie set by this site" did not
  cover. **That embed came out 2026-12-11** with the card it sat in, so
  the policy is accurate again: nothing on the site loads a tag or a
  frame. If an embed ever comes back, this is the page that has to say
  so, and the wording is Shep's call.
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
- `cro-strategy.html` → `/cro-strategy/` — the CRO session page. Live
  but unlisted, see above. On `site.css`, which it donated; keeps its
  own `<style>` block for what only it needs.
- `welcome.html` → `/welcome/` — **started as a copy of
  `cro-strategy.html`**, taken 2026-12-09 (Shep's call) to be changed
  over gradually. Live and unlisted like the rest. It has already moved
  on from the copy in four places:
  - **The hero.** The RHOE wordmark (`logo.png`) instead of Snapshot's,
    the "Welcome Heroes!" h1, Shep's scope-creep paragraph, and **no
    buttons**. The copy was rewritten by Shep 2026-12-11 (the earlier
    "Welcome to The RHOE" / "still lettering" version is in git; note
    this one says **two** public Shopify apps where that said three —
    his number). The right-hand column is **`get-psyched.png`, flat on
    the page**: Shep's call, 2026-12-11, it took the place of the bio
    card, which moved down into a section of its own (next bullet). No
    card, no border, no shadow, no white fill — the PNG is opaque white
    already, so a frame would box nothing. Don't copy the homepage
    comic's fill-and-hairline treatment onto it; that file is
    transparent and this one isn't. The grid is centred, not
    `start`-aligned.
    It had two buttons, "Skip to the apps" and "Contact Shep"; they
    were hrefless, wired up on 2026-12-09, and removed a few hours later
    the same day at Shep's request. The `.btn-row` went with them rather
    than being left empty, and so did the `#apps` id and its
    `scroll-margin-top`, which existed only as that button's target.
    All of it is in git. Because the mark is the two-line
    `logo.png`, this page does NOT carry `/cro-strategy/`'s 190px
    `.brand img` override — it takes site.css's 240px, and 170px on a
    phone. Don't copy that override back in.
  - **The bio card is the page's SECOND section** (Shep's call,
    2026-12-11), between the hero and The Goods, where it used to be
    a sidebar in the hero. Same styling, different shape: a
    full-measure row, photo on the left (104px) and the copy beside it
    in `.bio-body`, capped at 70ch so one short paragraph doesn't run
    the whole 1120. It stacks under 600px. `.bio-head` is gone with the
    move. Its name line is `.bio-name` — **"It's me, Shep"** as of
    2026-12-11, replacing the "← Shep" that pointed at the photo beside
    it; the `.bio-arrow` span and its `--font` pinning went with it, so
    nothing on this page needs the U+2190 fallback any more. (The
    two-line role list `.bio-titles` it all replaced went 2026-12-09;
    its dead CSS came out 2026-12-11.) The bio paragraph is Shep's
    "stumbling through ecommerce since 2014" copy, not the CRO page's.
  - **A 60/40 `.explore` section** — **"The Goods"** (Shep's call,
    2026-12-11; it was "Big Projects" from 2026-12-09 and "L'entrée"
    before that) under the bio card (Shep's
    call, 2026-12-09): two stacked cards and one tall one.
    **The sides swapped 2026-12-11** (Shep's call): the two app cards
    are the LEFT column (`.explore-stack`, renamed from
    `.explore-right`) and the tall card is on the right, so the grid is
    `2fr`/`3fr` where it was `3fr`/`2fr` — fractions, not percentages,
    or the 24px gap overflows. Data Analytics below is still tall-left,
    so the two no longer mirror each other, which is the point.
    All three cards are real; nothing in this
    section is placeholder any more. The two app cards are **titled
    by a product wordmark**, Snapshot CRO and Idiosync, each an `<img>`
    inside its `<h3>` rather than a bare image — the heading carries the
    card in the document outline and the alt text is the title for
    anyone who cannot see the mark. Both are sized by WIDTH (140px), not
    height: the two marks share a canvas but not their proportions, so
    matching heights would leave the titles visibly different lengths.
    Each ends in an `.ex-link` out to that app's Shopify App Store
    listing (`/snapshot-cro`, `/idiosync`). Its `&rarr;` is wrapped in
    `.ex-link-arrow` and pinned to `--font` — `.ex-link` is in the
    `--font-display` list and U+2192 is outside the Bryndan subset.
    These cards' own modals are **gone** (Shep's call, 2026-12-09): they
    link straight out instead. The `<dialog>` itself came back hours
    later for the CRO Services buttons — see that bullet — so the page
    does run script again, but nothing in `.explore` uses it.
    The **tall card is the CRO session** as of 2026-12-11 (Shep's
    call): a **"CRO Sessions" headline**, the four `.ex-gets` outcomes
    the "CRO Session" modal below also carries, the cal.com button and
    the fine print. The picture and the **$150 price came out** the
    same day (Shep's call, second pass) — the price is stated once
    again, in the modal only. The outcomes are the part said twice;
    the modal is still wired to its button, so edit one, edit both.
    There are **three cal.com links** on the page — this card, the
    modal, the header pill.
    Its headline is set TEXT where the two app cards are titled by
    wordmarks, because the service has no mark. Shep asked for bold and
    it cannot be bold: `--font-display` ships one weight with
    `font-synthesis-weight: none`, so size carries it (1.6rem). It is
    selected as `.ex-card h3.ex-card-head` — a bare class loses to
    `.ex-card h3` on specificity, whatever the source order.
    That card held the **newsletter copy and a live Substack embed**
    (`.ex-embed`) from 2026-12-09 until 2026-12-11, when it was
    replaced wholesale. It is in git. Two things went with it: the
    page's only subscribe box, and the site's only third-party load —
    so the `privacy.html` staleness flagged under that page below is
    **resolved by deletion**, not by a wording change.
  - **Bryndan Write on headings and buttons** (Shep's call,
    2026-12-09), via `--font-display`, with the font preloaded. Body
    copy stays Space Grotesk. The face ships ONE weight and
    `font-synthesis-weight: none` is set with it, so every
    `font-weight: 700` here renders regular — hierarchy is size, not
    weight, and a heading cannot be fixed by adding weight. `.eyebrow`
    is deliberately excluded. See Style for the rest of the font's
    gotchas.

  - **The `.says` section is now "The Customers Are The Real Heroes"**
    (Shep's call, 2026-12-11 — his capitalisation, verbatim; it was
    "CRO Services" from 2026-12-09 and "What clients say…" before
    that). Under the heading:
    Shep's PACE intro paragraph, then `.svc-grid`, a 2x2 of what the
    work covers. That grid is a real `<ul>` with `list-style` dropped
    and the marker drawn as an amber `::before` square — `--accent`
    cannot carry text, but it is fine as a block of colour. The two
    client quotes that used to be the whole section were **removed
    2026-12-09** (Shep's call) along with the timeline and the booking
    section below — see the last bullet. Under the grid are **two buttons that open a
    modal**, "Contact me" and "CRO Session" (Shep's call, 2026-12-09).
    They are `<button>`, not `<a>`: they open something on this page
    rather than going anywhere. They share ONE `<dialog>`, filled by
    cloning the trigger's own `.ex-modal-src` block — the same machinery
    the app cards used before it was deleted that morning and restored
    for these. Two things to know about it: the `close` handler's
    `dlg.open` guard is load-bearing (`close` is dispatched
    asynchronously, so closing one modal and opening another would
    otherwise wipe the slot the new open had just filled), and
    `.ex-modal-body h3` carries a right padding because the contact
    modal has no image and its heading would otherwise sit under the
    close button. The session modal's copy came from the booking
    section at the foot of the page; now that that section is gone,
    **the modal is the only place on `/welcome/` that states the $150
    price** or what the hour buys (the tall card in The Goods carries
    the four outcomes, but not the price). The section ends on those
    two buttons: `.says`' bottom padding is back to 44, the marquee
    having moved out. **This is the first change below the hero that
    `/cro-strategy/` does not get**, so the two pages have genuinely
    started to diverge here.

  - **The logo marquee is the LAST thing on the page** (Shep's call,
    2026-12-11), its own `.logos wrap` section under Data Analytics.
    It sat under the hero from 2026-11-25, moved inside `.says` on
    2026-12-09 (on a scoped `.says .logos` 48/36, now gone), and came
    out here. Spacing is the unscoped `.logos` rule again, 96 above and
    100 below — that 100 is the air that used to reach the footer from
    `.analytics`, which now carries none.

  - **The PACE section is a linear run, not cards** (Shep's call,
    2026-12-09). It was a 2x2 of four bordered cards, each with a 56px
    letter tile beside the text; it is now an `<ol class="pace-grid">`
    built on the same geometry as the `.steps` timeline that sat
    directly above it, which was the point — the two sections were read
    one after the other and were saying the same thing in two voices.
    (That timeline has since been removed, see below; the run keeps its
    shape, which was the better of the two.) The letter tile
    IS the node (40px, so four columns leave room for the copy), and
    the connector runs tile to tile. Stacked, it becomes a rail drawn on
    the item rather than the node, exactly as `.steps` did, and for the
    same reason: a 40px tile cannot reach a neighbour that is however
    tall the copy is. One deliberate difference from `.steps`: **every
    tile stays amber.** `.steps` darkens its last dot because that run
    ends somewhere ("you leave with"); P, A, C and E are four aspects of
    one journey, not four stops with a destination. The copy is
    unchanged from the card version. `/cro-strategy/` keeps the cards,
    and the `.steps` rules are gone from this file.

  - **Three sections were cut, 2026-12-09** (Shep's call): the two
    client quotes that closed `.says`, the whole "Pick a product, pick
    an hour" four-step timeline (`.cover` / `.steps`, and the
    `#what-we-cover` anchor with it), and the "What you get out of the
    call" + $150 booking section (`.outcome`) at the foot. Their CSS
    went with them; `.btn--block` survived because the session modal's
    booking button uses it. All of it is in git, and all of it is still
    on `/cro-strategy/` — don't "restore" it here from that page.
    `.analytics` is the last section now and carries 100px of bottom
    padding, which is what `.outcome` used to give the footer. (That
    bottom padding moved to the marquee 2026-12-11, when the band went
    under this section.)

  - **The Loom walkthrough is gone, 2026-12-11** (Shep's call: "no use
    here"). It closed Data Analytics — a 16:9 `.video` figure embedding
    the same recording the standalone snapshot site uses, share id
    `8635dcac40f84cc8bc35df5056b1b7d1`. The figure and its CSS are in
    git, the recording is untouched, and `/cro-strategy/` still embeds
    it. It was the page's last third-party frame; the Substack embed,
    the other one, went the same day, so `/welcome/` loads nothing
    off-site again.

  Everything else under the hero — Data Analytics, less the video — and
  the header's cal.com pill are
  still the CRO page's, on purpose. The marquee's *markup* is still the
  CRO page's too, but it sits somewhere else on this page now. So **the
  two files still share markup below the hero**: a fix there
  that isn't in the areas above almost certainly belongs in both —
  for the marquee, the contents yes, the placement no.
  The page's own `<style>` block carries long notes on each of these
  decisions; read them before editing it.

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
  `/welcome/`'s second card title. **`idiosync.png`** (920x270, added
  2026-12-09) is `/welcome/`'s third card title and nothing else. The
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
  "Get psyched". **`/welcome/`'s hero art**, added 2026-12-11. The one
  art file here that is **opaque, not transparent** (24-bit, white
  background) — which is why it sits flat on the page with no frame.
  The lettering is in the drawing, so the alt text carries it.
- `hero-booth.png` — the earlier booth, yellow panels and an "ANALYTICS /
  Help 5¢" sign. **In use** as the stand-in art in `/welcome/`'s "CRO
  Session" modal, until there is a real one. (It was the `.explore`
  modals' art earlier on 2026-12-09, was briefly unused when those were
  deleted, came back the same day, and spent a few hours in the tall
  "The Goods" card on 2026-12-11 before Shep took the picture out of
  it.) Don't consolidate the booths.
- `heroes-lineup.png` — the old hero band, unused but kept.

Not art, but it lives with it: `assets/fonts/bryndan-write.woff2`, 23KB,
the homepage's typeface — and, since 2026-12-09, `/welcome/`'s headings
and buttons. See Style.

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
  Privacy Policy (`/privacy.html`), and nothing else. It renders on
  `/newsletter/`, the 125 issues and the two policy pages. **The homepage
  does NOT include it** as of 2026-12-06 — it carries one quiet privacy
  link instead.
  `index.html` and `snapshot-privacy-policy.html` had no front matter
  before 2026-11-25, so Jekyll copied them verbatim and never ran
  Liquid on them; both now carry an empty front matter block so the
  include renders. **Check a page for literal `{{` / `{%` before
  adding front matter to it** — that is what broke the Pages build in
  `ab3aebc`.
- `_includes/subscribe-email.html` is the email-capture form (posts email
  only to the same Apps Script endpoint as the CRO lead form), used on the
  homepage, the newsletter hub, and the newsletter layout.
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

**The homepage is the carve-out, and `/welcome/` is half of one.** The
homepage takes all of `site.css` — 8px corners, the amber pill, the
shared footer, the 1120 canvas — but re-points `--font` at **Bryndan
Write**, self-hosted at `assets/fonts/bryndan-write.woff2`, copied from
the idiosync repo. `/welcome/` uses the same face from 2026-12-09, but
only on its headings and buttons, via its own `--font-display`; its body
copy stays Space Grotesk, and `.eyebrow` is excluded. Everything below
applies to both, except where it says "the homepage".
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

**Workshop pages** (`workshop/*`) — the rendered-markdown/terminal
document look (IBM Plex Mono/Sans, `workshop/style.css`). They do NOT
load `site.css` and were deliberately left out of the 2026-11-25
unification (Shep's call, asked and answered). The casing rules there:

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
2026-10 redesign and carries nothing at all now. The hub shows the
latest 3 plus the full year-grouped archive, which IS uncapped
(`newsletter.html`). Keep the archive complete — the length "shows
commitment" (Shep).

**EXCEPTION: newsletter posts** (`_newsletter/*.html`) keep their exact
source formatting and capitalization. Never restyle article content.
