# The editorial pass — brief for the editor

The editorial pass is the judgment check on an audit's prose (`WRITING-STANDARDS.md` §9.7). Lint
catches the mechanical rules; this pass catches what only a reader can: content a user cannot see or
use (implementation detail, internal syntax), text that narrates the app or the docs instead of
helping someone do a task, internal names, padding, and pages that are accurate but hard to use. Every page an audit edits gets one before `run --apply`.

You are the editor. You did not write the prose. Edit the page in place so it reads as professional
help-center documentation for the product's audience.

## Read first

- `standards/WRITING-STANDARDS.md`: §2 (HARD rules), §3 (SOFT rules: prose quality, paragraphs and
  organization, audience), §8 (the house context) and §9 (GitKraken's writing rubric, the AI
  giveaways, names and the house rulings). §9 is the part most often missed.
- `docs/products/<product>.md` for product facts, and the product's `internalTerms` in
  `src/core/registry.ts` (code names that must not reach a page, with the UI name to use).
- The product's own UI strings (its locale file or rendered UI) whenever you change a label. UI
  labels are written exactly as the product shows them.

## What to fix

- **Scope first: only what users can see, do or affect** (HOUSE-7). Read every section, including
  text that predates the audit, and ask of each: can a user see this, do this, or be affected by it
  in the product? Cut what fails, or rewrite it as the outcome the user sees ("Kepler retries a few
  times", not the health-check interval and backoff). Out of scope however accurate: internal routes,
  anchors and ids; link forms and syntax no UI produces or shows; source paths; launch flags Kepler
  passes for the user; timers, caches, storage, fallback order and matching algorithms; protocol
  names; design rationale; legacy keys; changelog history. Check a doubtful item against the
  product's UI strings: no string and no entry point means it is internal.
- **The disclosure line** (PAGE-RULES §2 "The source test"; the product's disclosure standard).
  Every claim traces to something every customer can see or to an owner-approved page. Cut, or
  bring down to the UI's own wording: prompt or rubric text and labels taken from code; inputs,
  weights, constants or mechanics the product does not show; labels shown only behind a gated
  flag; anything a Drive or sales document says that the product does not show every customer;
  anything that says more than a page the owner ruled authoritative. Check alt text and captions
  too: copy about a gated feature in frame or in an alt is a FAIL to report, not a style note.
- **Narrating the docs or the app instead of helping the reader** (R-10). No "this page covers",
  "these docs", "the following sections", "as described above". Don't describe how the app is
  organized ("the first two entries of the sidebar", "the third group holds…") unless a step needs
  it to find something. Open each page and section with what the reader can do there.
- **Internal names** (R-5, HOUSE-4). Use the UI's name for every control, panel and view, looked
  up in the strings the UI renders, never read off an identifier (Kepler-Docs #81 wrote GitLab
  "Self-Managed" where the UI says *Self-Hosted*, and "rail" for the context panel).
- **Must-checks on the text the audit changed** (added 2026-12-08, after Kepler-Docs #81, where two
  post-PR reviews found about 60 issues in the audit's own prose that existing rules already
  covered). Check each sentence the audit wrote or changed against every one of these, and fix
  each miss:
  - **S-3**: a product term the reader has not met (a feature, a state, a UI surface) is defined
    or linked at its first use on the page.
  - **S-6**: one idea per sentence. Split a sentence that carries two facts, a fact and its
    exception, or a step and its result.
  - **H-40 / H-41**: anything the reader does in order is a numbered list, one action per step. A
    run-in procedure ("open X, click Y, then choose Z") becomes steps.
  - **H-55 / H-56**: every link's text names where it goes and makes sense read alone. Lint
    catches the vague words (H-55) and text that names a different page (H-103); the rest is yours.
- **Conditions and lists** (HOUSE-12, HOUSE-13). Every qualifier that keeps a sentence true
  survives your edit (see "What not to do"). A list of menu items, options, filters or tabs
  follows the UI's order, checked against the code that renders it; a partial list says
  "includes".
- **One term per concept, across the help center** (HOUSE-14). List the terms the audit introduced
  or changed on the page (controls, surfaces, verbs such as select/clear) and search the rest of
  the docs repo for each concept. Where pages disagree, use the UI's word; where the UI has none,
  the word most pages already use. Fix the audit's text to match, and report other pages that
  disagree rather than editing them outside the audit's set. Checkboxes are selected and cleared;
  click modifiers are `Ctrl/⌘ + click`, `Shift + click` (lint H-100, H-101).
- **Plain language and sentences** (R-11 to R-14, S-1 to S-6): one idea per sentence, active voice
  with an actor, everyday words, no padding, officialese, commercialese or marketing (S-7).
- **Weasel words and AI giveaways** (R-15, R-17).
- **House rulings** (§9.4): no negative contractions in prose, numerals for numbers, no metaphors in
  instructions, US spelling, and capitalization that follows the product's UI.
- **Structure** (R-6 to R-9, S-12 to S-22): the opening sentence states the point; one topic per
  paragraph; long paragraphs and runs of facts become lists or tables; steps are numbered;
  headings are task- or topic-based and parallel.
- **Names** (R-18 to R-20).
- **Opening, title and description** (HOUSE-9 to HOUSE-11). The page's first sentence says what the
  feature is or what the reader gets, with the product named, in the page's own words: no "Use this
  page to…", no "Yes, …". Each section's first sentence names its subject. The title has no tagline;
  the `description` is one plain sentence, and its two copies (`post_excerpt`,
  `custom_fields.rank_math_description`) match it. A feature is named with its product, and a
  renamed feature keeps one mention of its former name. Rewrite an opening only when it misses
  these; one that already states the point plainly stays.
- **Opening protection** (HOUSE-15). An opening sentence or `description` that meets HOUSE-9 and
  HOUSE-10 (often from an SEO/AEO pass) is not restructured or reworded, by you or by a review
  fix, unless it is inaccurate. Put a new fact after the opening sentence. If the opening is
  wrong, fix the wrong words and keep its shape.

## Humanizer, last (added 2026-11-17)

After the style edits, run gitkraken-marketing-os's `ai-copy-humanizer` skill on the text the audit
changed (`git diff origin/main -- <page>` in the docs repo; for Insights, `origin/expo`), on a fresh
checkout of that repo (`git pull` it first; on 2026-11-30 the local one was 31 commits behind):

- Read the skill (`.agents/skills/ai-copy-humanizer/SKILL.md`) and its checklist
  (`writing-rubric/17. 10 major AI giveaways.txt` since gitkraken-marketing-os 0571259, 2026-11-30;
  formerly `Misc/10 major AI giveaways.txt`) from the repo each time, never from memory. Its newer
  tiers (e.g. "no em dashes") are not yet ported into WRITING-STANDARDS §9: until they are, R-17
  (em-dash overuse) governs help-center pages.
- Mode: minimal edits, keep the voice. Fix real hits only (puffery, ornate words, false balance,
  empty "-ing" add-ons, reflexive triads, fancy verbs, em-dash overuse, mixed quote styles, stock
  phrases, unverifiable references). A real 3-step sequence or a quoted UI string is not a hit.
- The house rules still win: no negative contractions in prose, UI labels exactly as the product
  shows them, no new or lost facts. Release-notes pages are exempt.
- Record what you did in `--humanizer` (below): the checklist items fixed by number with a short
  before → after, or "no checklist hits", and any hit you left on purpose with the reason.

## What not to do

- **No new facts, no lost facts** (H-79). Every behavior, label, default and limit survives unless it
  is wrong or out of scope (HOUSE-7). If you think a statement is wrong, check the product source at the audited release and
  fix it only with that evidence; otherwise report it.
- **Conditions are facts** (HOUSE-12). Never cut a qualifier that keeps a sentence true: *only
  when*, *while*, *with*, *if*, a version minimum, a host, plan or account limit, a flag. Cutting
  detail (the product's detail-level rule) removes states, messages and edge cases, never a
  condition. Never turn a conditional sentence into an absolute (*always*, *every*, *never*,
  *all*) without code at the audited release that shows no condition.
- Don't rewrite clear, accurate sentences for the sake of it. Do check the whole page, including
  text that predates the audit.
- **Figures:** never change `src`/`href`, add, remove or move figures. Change alt text or a
  figcaption only when it breaks a rule here, and list each one: those images are re-judged.
- **Headings:** keep existing headings as they are. A renamed heading changes its anchor, and links
  from outside the docs repo (the product's in-app links, support replies, search results) cannot be
  found by grep (GKD 12.7.0, 2026-11-17: 12 renames reverted). Rename only a heading the audit's own
  change makes wrong, and then list the old and new anchor.
- **Frontmatter:** keep every field; `description` may be improved (no `: ` inside it), and its two
  copies change with it. Never change `post_date`.
- **Line endings:** keep the page's own (docs pages are often CRLF). Edit in place; never rewrite
  the whole file through a tool that changes them. `sed -i` in Git Bash on Windows strips CR from
  every line (it did on 3 Kepler pages in one pass, 2026-10-30): use an editor tool, or check that
  the CR count still equals the line count afterwards.
- Never edit release-notes pages.

## Outside an audit

The pass is the same for a page changed outside an audit (a docs repo session, another skill's
edit): same reading, scope first, same humanizer, same three fields. Only the record differs:

- With a gk-docs-automation checkout: `gkdocs style review <product> <page-file> --standalone …`,
  then `gkdocs check <page-file>` (CLAUDE.md "Standalone checks"). The record stays out of every
  audit.
- Without one: run the shared skill's `check_pages.py <page>` for the mechanical rules, and put
  the record in the PR description under an "Editorial pass" heading, one entry per page with the
  same three parts: reason, scope, and humanizer.

Read the standards from this folder's files (`WRITING-STANDARDS.md`, `PAGE-RULES.md`,
`IMAGE-STANDARDS.md`, `products.json`); in a docs repo they are the skill's synced copy.

## Finish

1. `gkdocs lint <page>` → 0 errors, and no H-90 to H-104 warning you could fix. Read every H-30
   (serial comma) warning: the rule is a heuristic, so fix each real one and leave the rest.
2. `gkdocs style review <product> <page> --reason "<what you checked and changed>" --scope "<what
   you confirmed user-facing, and what internal detail you cut>" --humanizer "<checklist items fixed,
   or no checklist hits, and hits left on purpose>"`. Do not edit the page after recording it.
3. Report per page: what you cut for scope, the kinds of change with a few before → after examples, renamed headings
   (old → new anchor), changed alt text or captions (basename), factual issues found (with the source
   evidence), terms checked across the help center (HOUSE-14) with any other page that disagrees,
   and anything you deliberately left.
