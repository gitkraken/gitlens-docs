# Page rules for help center pages

**Status:** Normative for every change to a GitKraken help center page, inside or outside an
audit. `WRITING-STANDARDS.md` governs how a page is written; `IMAGE-STANDARDS.md` governs its
images. This file holds the rest: what a page may claim, how much it says, what it keeps up to
date, and what must pass before a change is committed. Each rule names its source in this repo.

It travels with the shared help center skill (`gkhc-docs-authoring`), synced from
gk-docs-automation by GK-WP-HC-Design `skills/standards_sync.py` (`standards/BUNDLE.json`). Edit
it in gk-docs-automation only.

## 1. Verify every claim against the product

Source: `CLAUDE.md` ("Products", "Two sources, different questions") and hard constraints 3, 10
and 16 of the docs-audit skill.

- Check every behavior, label, default, limit, and shortcut you write against the **product
  source at its latest release tag**: the newest tag in `sourceRepo` that matches the product's
  `stableTagPattern` in `products.json`. Read it with `git show <tag>:<path>` after a fetch, never
  in a working tree, which lags behind or runs ahead of what customers have.
- UI labels come from the product's own strings at that tag (its locale file or rendered UI),
  written exactly as the product shows them (HOUSE-4, HOUSE-6).
- The changelog and release notes say what was announced, not what shipped. Use them for
  orientation, never as evidence.
- Document only what every customer has. A feature behind a build-channel gate or rollout flag
  is not documented until the gate is gone.
- Never invent a number, version, shortcut, or menu path (H-79). If you cannot verify a claim,
  leave it out and say so in the PR.

## 2. Only what users can see, do, or affect

Source: `WRITING-STANDARDS.md` HOUSE-7, and the product sections in `products/<id>.md` of this
bundle (from `docs/products/<id>.md`).

Test every section and sentence: can a user see this, do this, or be affected by it in the
product? If not, cut it, or rewrite it as the outcome the user sees. Out of scope however
accurate: internal routes and ids, link forms no UI produces, source paths, launch flags, timers
and retry counts, caches and storage, matching algorithms, protocol names, design rationale, and
changelog history. Each product's internal-only syntax is in `products.json` →
`internalPatterns` (lint H-96, an error), and its own list of what is not documented on purpose
is in `products/<id>.md` where it has one.

**The source test: the disclosure line** (owner, 2026-12-08, after the Insights PR #28 review).
Every claim must trace to something **every customer can see** (a UI string, label, tooltip or
message shown to every customer, not only behind a gated flag) or to text on a page the owner
already approved. Knowledge that exists only in code (prompt or rubric text, config, constants,
inputs a page does not list, labels shown only behind a gate) never becomes prose, however
accurate. A product team's internal or customer document (a Drive guide, a sales sheet) never
widens the line: the product and the product's disclosure standard (`products/<id>.md`) decide,
even when such a document publishes more. Where a page the owner ruled authoritative covers a
topic (Insights: the Data Collection page), other pages say no more than it does about what it
covers (for Data Collection, collected data); a value the product derives and shows every customer
is not new disclosure.

## 3. Detail level

Source: the Kepler-Docs reviewer's ruling on PR #49 (2026-11-04), `products/kepler.md` "Detail
level", which applies to every product; Insights adds its disclosure standard
(`products/insights.md`).

- Keep the control's name, where it is, what it does, and any limit that changes what the reader
  does.
- Cut exhaustive lists of states, messages, buttons, defaults, and counts (keep the two or three
  the reader acts on), quoted UI strings outside troubleshooting, edge cases a typical user will
  not hit, timing and ordering, layout narration, and repetition across sections (say it once and
  link to it).
- Tables: one short sentence per cell.
- **Conditions are not detail** (`WRITING-STANDARDS.md` HOUSE-12). A qualifier that keeps a
  sentence true (*only when*, *while*, *with*, a version minimum, a host, plan or account limit, a
  flag) stays, whatever else is cut. An absolute (*always*, *every*, *never*) needs code with no
  condition.
- A list of UI items (menu items, options, filters, tabs) follows the UI's order, read from the
  code that renders it; a partial list says "includes" (HOUSE-13).

## 4. Names

Source: `WRITING-STANDARDS.md` R-18 to R-20, HOUSE-4, and HOUSE-6.

Product names in full, features capitalized the way the product's UI shows them, and never a
code name: each product's internal terms, with the name to use, are in `products.json` →
`internalTerms` (lint H-90, an error).

Keyboard shortcuts use one combined form (HOUSE-8): **Ctrl/⌘ + K**, **Ctrl/⌘ + Shift + P**,
**Alt/⌥ + Enter**, in prose and tables alike. Never `Cmd/Ctrl+K`, `Mod+K` or separate ⌘ ⇧ forms;
take each mapping from the product's key definitions (lint H-98, an error; H-99, a warning).

One term per concept across the help center (HOUSE-14): the UI's own word, the same on every
page. Search the docs repo for the concept before introducing or changing a term. Checkboxes are
selected and cleared (lint H-100); click modifiers are `Ctrl/⌘ + click`, `Shift + click` (H-101).
A link's text names the page it opens, not another page (H-103).

## 5. Keep the page's markers and the repo's index files current

Source: the docs-audit skill, "Update the last-updated markers and the derived index files", and
`CLAUDE.md` "AEO index files after the judgement".

- A page you change substantively gets its date markers set to the current month: the visible
  `<kbd>Last updated: <Month YYYY></kbd>` and any front matter `last_updated` / `last_verified`.
  A wording-only change is not substantive (S-54): do not fake freshness. Nor is a front matter
  fix: a new `description`, its two copies, or `post_date` (section 8).
- Then bring the docs repo's index files up to date with the pages you added, changed, or
  deleted: `llms.txt`, `llms-full.txt` and `sitemap.xml`, all three regenerated by GK-WP-HC-Design
  `repos/build_index_files.py` (in an audit, `gkdocs aeo --apply` runs it; by hand,
  `python repos/build_index_files.py <docs repo>` from a GK-WP-HC-Design checkout at
  `origin/main`). Never edit them by hand: the next run rebuilds them from the pages. A page with
  `nav_category: hidden`, and every archived page, stays out of all three. A page with
  `llms_include: false` stays out of `llms.txt` and `llms-full.txt` only: it is still a published
  page, so `sitemap.xml` keeps it (owner, 2026-12-14; the Insights release-notes page).

## 6. Pages and structure you leave alone

Source: `EDITORIAL-PASS.md` "What not to do" and the docs-audit skill, hard constraints 6 and 7.

- Keep existing headings: a renamed heading breaks its anchor for links you cannot search. Rename
  one only when your change makes it wrong, and list the old and new anchor in the PR.
- Never write a `# ` heading in the body; the title comes from front matter (H-52a).
- Never hand-edit release-notes pages (`products.json` → `releaseNotesPage`).
- Keep the page's line endings. Check `git diff --stat` before committing.

## 7. Before you commit

Every changed page passes both layers of `WRITING-STANDARDS.md` before its commit:

1. **The mechanical checks.** The docs repo's `gkhc-docs-authoring` skill checker,
   `check_pages.py <page>`: the help center contract (front matter metadata, `custom_fields` and
   the nav, callouts, links, images) and these prose rules. In an audit, `run --apply` and
   `aeo --apply` run it on every changed page and refuse on an error; outside one,
   `gkdocs check <page>` runs it beside `gkdocs lint`. Zero errors. Read every warning, and fix it
   or record why it stays.
2. **The editorial pass** (`EDITORIAL-PASS.md`): an editor who did not write the change reads the
   whole page, scope first, then style, then the humanizer. Inside an audit it is recorded with
   `gkdocs style review`; outside one with `gkdocs style review --standalone` (`CLAUDE.md`
   "Standalone checks"), or, with no gk-docs-automation checkout, in the PR description under the
   same three headings (reason, scope, humanizer).
3. **Images** pass `IMAGE-STANDARDS.md` section 7.

## 8. Opening, title, description and publish date

Source: `WRITING-STANDARDS.md` HOUSE-9 to HOUSE-11, and GK-WP-HC-Design
`redesign-expansion/FRONTMATTER-SCHEMA.md`, "Git It Write post fields".

- The first sentence says what the feature is or what the reader gets, with the product named,
  in the page's own words (HOUSE-9). No "Use this page to…", no "Yes, …". Each `##` section's
  first sentence names its subject.
- The title names the task or feature and the product, with no tagline after a separator. The
  `description` is one plain sentence of at most 160 characters, product named, no "Learn how
  to…" opener and no date (HOUSE-10).
- `post_excerpt` and `custom_fields.rank_math_description` repeat `description` word for word.
  Change all three together.
- `post_date` holds the date the page was first published (`YYYY-MM-DD HH:MM:SS`). A new page
  gets the date of the commit that adds it. Never change it afterwards, and never leave it out:
  without it, Git It Write gives the post a new publish date every time the file changes.
- Name the product with each feature a page or section introduces, and keep one sentence with a
  renamed feature's former name (HOUSE-11).
- An opening or `description` that already meets these rules (often from an SEO/AEO pass) is not
  restructured or reworded unless it is inaccurate; add a new fact after the opening sentence
  (HOUSE-15).
