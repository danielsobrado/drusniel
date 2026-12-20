# AI handoff — Drusniel repos, 2026-12-20

Read this before editing. It records work done on 2026-12-19/20 by another AI
assistant (Vessryn/Muse) at Daniel's direction, so nothing here should surprise
you or be reverted by accident.

## The two repos (important)

- `danielsobrado/drusniel` — PUBLIC. This is what Netlify builds and publishes
  to drusniel.com. Manuscript/site source of truth for publication.
- `danielsobrado/drusniel-build` — PRIVATE. Same site/manuscript content, plus
  private working material (`rules/` character/story/world bibles and quality
  control, `incoming/`, `tools/`, `reports/`, etc.).
- The repos DIVERGED for a long time: drusniel-build sat on a 2026-10-02 base
  while the public repo received large edits on 2026-12-19. On 2026-12-20 they
  were CONVERGED: site/manuscript trees are now identical, verified by tree
  diff (0 differing shared files; the only difference is the private extras
  that exist only in drusniel-build).
- Do NOT copy private `rules/`/bible/QC material into the public repo; it is
  public. Do NOT work from an old checkout of either repo — pull `main` first.
- Going forward: any manuscript/site change must land in BOTH repos (or be
  synced immediately), or they will diverge again. Private-only material stays
  in drusniel-build.

Current heads at handoff time: public `main` = `fa81c16` (plus this file),
drusniel-build `main` = `b683844` (plus this file and pointers in
AGENTS.md/CLAUDE.md).

## What happened on 2026-12-20

A rewrite was committed to drusniel-build only (`5f91c72` eight prologues
EN/ES, `f75c68a` Garrick standardisation, `63a9f77` Chapters 1–5 EN/ES), on top
of its old October base, so it was not live and lacked the 2026-12-19 fixes.
It was ported to the public repo, reconciled rather than copied blind:

- `c93a587` prologues EN/ES (16 files)
- `90b35d0` Garrick (Elric → Garrick as Varian's fellow scout, incl. Ch 28.3;
  fact recorded in `docs/VOICE_BIBLE.md`)
- `cc9ddbc` Chapters 1–5 EN/ES (50 files) + audit at
  `docs/CHAPTERS_01_05_REVISION_AUDIT.md` (QC CSVs stayed private)
- `fa81c16` Annariel/Nyxara canon (below)
- drusniel-build then converged to the public site/manuscript content
  (`20e6d16` + canon-name commits to `b683844`), history preserved, no
  force-push. About 1,933 stale build-only site files were removed from its
  tree (old Astalor paths, `aldric.json`, duplicate images, `.txt` sidecars);
  all recoverable from its history.

Port reconciliation decisions to keep: public frontmatter retained (rewrite
descriptions adopted); straight quotes (house style), not curly; Annariel's
scroll-thumb anchor and the Ch 5.5 Voice refusal re-inserted (below).

## Canon and fixes from 2026-12-19 (already in both repos — do not revert)

- **World name: Ilondar**, not Astalor. Renamed everywhere including URLs
  (301 redirects for old Astalor URLs are the only Astalor mentions allowed in
  the public repo) and canon codes (ILN-L-…). Also renamed in the separate
  `drusniel-world-builder` repo.
- **Captain's name: Eldric**, not Aldric (Aldric was an image-prompt alias).
  Image files/tags renamed, `aldric.json` deleted.
- **Vessryn** is canon: secondary character, "Keeper of Ledgers", short entry
  on the Secondary Characters page (EN/ES). Do not remove or expand without
  Daniel's say-so.
- **Ymirgard** is Frostgard's god of winter, "The Frostwarden" (Daniel
  confirmed). Chapter 24's differing EN/ES titles ("The Building" /
  "La Acumulación") stand as they are.
- **Garrick** is Varian's fellow scout/patrol partner (not Elric).
- **Annariel is male (he/him) and Drusniel's friend only, nothing else.** No
  romantic framing. **Drusniel's romantic framing is with Nyxara.** Recorded in
  `docs/VOICE_BIBLE.md` in both repos and in drusniel-build's character/story
  bibles. The manuscript already agreed; no scenes needed rewriting.
- Canon lines added 2026-12-19 (EN/ES): barrier gap once had a secondary
  containment that failed centuries ago (38.2); Maris's Beacon link is one-way,
  receive only (Ch 33); a dragon's frequency is not a key / power is not access,
  which is why Nyxara needs Drusniel (37.1); Beacon is a sensing node, Sense is
  a component with holders (Ch 14); Beacon woke because the barrier began to
  fail (Ch 30); Szoravel's pulse intervals match because the probing imitates
  them — Drusniel is being lied to by the measurements (37.1, 38.2).
- Surgical beats (EN/ES): House Vrinn left as an open account in 46.3 (who paid
  for the Vrinn steel still unknown — do not invent an answer); **Voice's limit
  in 5.5: Drusniel refuses its offer to hold the current and reaches alone**,
  cost visible; rejected alternative priced in 37.1; Zaelar pays in 7.3 (the
  Null pouch was his only one); **Annariel's anchor: smoothing a scroll's edge
  with his thumb, twice, before saying the thing that mattered** (planted 1.1,
  echoed 46.3, unexplained both times); narration filler cuts.
- Light race touches, one or two per character, recorded in the voice bible —
  keep them rare, do not add dialect.

## Style rules (Daniel's, settled)

- Plain, Sanderson-like narration: straight to the point, interesting, few
  adjectives, almost no ornamental language. (An Abercrombie-style pass was
  tried and rejected as too flowery.)
- Dialogue is the exception: every character always keeps their own voice,
  including quirks like Dulint's "I'll be a goblin's uncle". See
  `docs/VOICE_BIBLE.md` before editing dialogue.
- Spanish mirrors English. Address forms: tú singular within the parties,
  vosotros for a group, formal ustedes only from formal strangers (Varesh,
  enemy soldiers, officials), never between party members. Srietz keeps third
  person with vosotros.
- The whole book (character/god descriptions, Prologues 1–8, Chapters 1–46,
  12 lore pages, EN+ES) received the plain-style pass on 2026-12-19; prologues
  and Chapters 1–5 were then rewritten more deeply on 2026-12-20. Chapters 6+
  have NOT had that deeper rewrite.
- Straight quotes/apostrophes throughout. Keep EN/ES counterparts in step and
  frontmatter (`order`, `chapter`, `counterpart_path`, etc.) correct.

## Known leftovers / flags

- Astalor/Aldric mentions remain only as historical record in drusniel-build's
  `dist/`, `reports/`, QC audits, `incoming/` drafts and temp files, and in the
  public repo's `_redirects`. Leave them; do not "fix" history.
- Prologue 3 frontmatter author is "Valarian" (pre-existing in both repos).
- Netlify build for the 2026-12-20 pushes was still pending at handoff;
  publication of the rewrite was being verified separately. A push to public
  `main` is what publishes; pushing only to drusniel-build publishes nothing.
