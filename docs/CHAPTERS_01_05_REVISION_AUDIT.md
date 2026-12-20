# Chapters 1-5 revision audit (ported)

Internal reference. Not published on the site.

Ported 2026-12-20 from `danielsobrado/drusniel-build`
(`rules/QUALITY_CONTROL/CHAPTERS_01_05_REVISION_AUDIT.md`, commit 63a9f77)
alongside the Chapters 1-5 rewrite. The linked CSV files and sensory
template remain in drusniel-build; they were not ported. On porting, the
2026-12-19 surgical beats were re-inserted into the rewritten text
(Annariel's scroll-edge anchor in 1.1, the Voice refusal in 5.5, EN+ES),
typography was normalized to the public repo's straight quotes, and
public frontmatter was kept except for the rewritten descriptions, so
word counts below differ by a few dozen words from the published text.

---

## Revision of 20 December 2026

This pass covers 25 parts in each language. The comparison uses the manuscript at f75c68a. The earlier review below records a different draft. The linked CSV files now follow the December text.

| Chapter | EN before | EN revised | ES before | ES revised |
|---|---:|---:|---:|---:|
| 1 | 4287 | 3819 | 4547 | 3938 |
| 2 | 2381 | 2204 | 2462 | 2183 |
| 3 | 3421 | 2849 | 3451 | 2881 |
| 4 | 2841 | 2884 | 2985 | 2966 |
| 5 | 2425 | 2999 | 2512 | 3129 |
| Total | 15355 | 14755 | 15957 | 15097 |

Counts include story text and time cues, excluding metadata, titles, images, video blocks and navigation. Internal apostrophes stay within a word. The same count was applied to both snapshots.

### Editorial decisions

- **1.** Annariel can guess a number by watching Drusniel’s fingers. He and Drusniel still have to work at making real contact. The two boys part with a promise Drusniel can barely hear. His father allows the trial. Their private practice remains unauthorized. Drusniel stands on the platform.
- **2.** Shyntara checks what he can do with his hands. He reaches for the spoon after she leaves. The contact offers the right comfort but misses the three taps. Drusniel withholds their meaning and the time he plans to leave.
- **3.** Drusniel learns to turn one branch of a current. He keeps the method to himself when the contact shows no curiosity. Zaelar knows enough about the eastern routes for his warning to come back to Drusniel at home.
- **4.** A crossed-out entry leads to a note dated before the trial. The later letter gives Drusniel evidence to keep and test. He refuses the delivery and still gets a useful lesson. Zaelar gives no guarantee of safe passage.
- **5.** The receipt ledger yields dates. The sealed orders remain out of reach, and nobody proves who hired whom. Drusniel tries to practice at home before breaking his promise. He uses the doorway draft while his attacker has a foot off the ground. His injured thumb fails him when he reaches for Shyntara. The collapse has no assigned cause. He runs toward the main hall, preserving the entrance to 6.1.

### Checks and limits

- The repository frontmatter and strict counterpart validators ran against the 50 chapter files. Canon IDs, dates, titles, routes and counterpart paths are unchanged. The only frontmatter edits are the descriptions.
- Both languages have 116 inline images and two video embeds each. The order of the first training video and adjacent still in Spanish 4.1 now matches English. Removed the second identical map embed from both versions of 5.3. No image or video file was replaced.
- Checked scene alignment, footer destinations, quotation and emphasis balance, English interruption dashes and cross-part repeats. The repeated seven-word sequence about the family’s fragile position is a recalled warning in 3.5.
- Editorial checklist (CHAPTERS_01_05_CHECKLIST_REVIEW.csv in drusniel-build) includes P009 for each chapter. Sensory extract (CHAPTERS_01_05_SENSORY_EXTRACT.csv in drusniel-build) contains 718 inclusive keyword matches with source lines. The matches include dialogue and figurative uses. See the sensory notes (SENSORY_AUDIT_TEMPLATE.md in drusniel-build) for editorial judgments.
- These checks cover manuscript text and references. No site build, media playback, deployment or reader trial was performed.

---

## Historical review from September 2026

Reviewed: 2026-09-29. Scope: 25 English parts and their 25 Spanish counterparts. Local revision only; no publication or deployment.

### What changed

- Preserved chapter order, scene order, the grove, trial, separation, first lesson, family dinner, attack, and Chapter 6 handoff.
- Reconciled trial permission with unauthorized instruction; kept the family's eleven prior mages; made Drusniel stand during the trial.
- Kept genuine Annariel curious and familiar. False contact supplies encouragement and information but fails the private signal; Drusniel withholds plans and evidence.
- Kept Zaelar's instruction useful and persuasive. Replaced direct factual lies about Annariel and the trial with selective truths and evasions. Preserved the recruitment trap and one irritation over the predated note.
- Connected the two document discoveries; added retained copies, independent practice, and a completed attempt to verify the requisitions.
- Added a temporary Council standstill to bridge the five months of training, established faster travel through familiarity, and made the final excursion's full absence explicit.
- Differentiated the later family meeting through unavailable allies and changed defenses. Linked the mercenary warning to Annariel's house and passed the partial evidence to Drusniel's mother.
- Removed literal duplicates and unnecessary narrative interpretation. Reduced repeated tracing/tapping and ominous smiles. Revised Spanish calques and aligned the existing training video placement.
- Visible costs accompany sensing, mental contact, successful elementary exercises, and overreach. The collapse's source remains unknown; no offscreen spellcaster or mechanism was invented.

### Character dialogue decisions

| Character | Retained voice | Evidence |
|---|---|---|
| Drusniel | Direct questions, defensive precision, desire to do things himself; less fluent under grief or immediate danger | Refuses entry-point details; wants to try the flame again; promises to remain home and rationalizes leaving |
| Shyntara | Concrete observations, short demands, protective action; teasing within the family | Food quantity, blood on cuffs, demand for a teacher's name, orders during the attack |
| Father | Formal household authority; records, orders, deployments; dry humor at dinner | Family trial record, watch assignments, refusal of troops, exaggerated spider size |
| Mother | Domestic specifics and practical care, with household authority | Checks for injury, moves records, takes requisition dates, serves dinner |
| Real Annariel | Curious, speculative, teasing; speech becomes unfinished during separation | Scroll interpretation, number-game joke, insistence on another trial attempt |
| False Annariel | Generic reassurance and usable information; evasive about personal knowledge | Wrong signal response, no technical curiosity, selective requisition details |
| Zaelar | Patient, responsive, apparently generous; turns questions toward what he can offer | Examination, demonstrable lessons, access to notes, courier possibility without guaranteed return |
| Temple personnel | Ritual formality at admission; terse administrative decisions at the altar | Blessing formula, slate, adequate connection, failed candidates |

The false contact is not the later procedural Voice. Its warmth is intentional. Szoravel and Nyxara do not appear in the reviewed chapters.

### Scope and size

The net cut is larger than the initial 10–15% estimate: repeated explanations of suspicion, trial recap, and teaching commentary accounted for most removals. No scene was removed or reordered. The cuts are concentrated in Chapters 2–3; this is a line/paragraph revision rather than a replacement plot.

| Chapter | Original English prose words | Revised English prose words |
|---|---:|---:|
| 1 | 5,734 | 4,289 |
| 2 | 3,511 | 2,381 |
| 3 | 5,519 | 3,421 |
| 4 | 3,572 | 2,850 |
| 5 | 3,150 | 2,424 |
| Total | 21,486 | 15,365 |

Net reduction: 28.5%. Counts exclude frontmatter, media, headings, and navigation.

### Quality-control records

- [Checklist review](CHAPTERS_01_05_CHECKLIST_REVIEW.csv): each master-checklist rule classified for each chapter; editorial judgments separated from inapplicable rules.
- [Sensory extraction](CHAPTERS_01_05_SENSORY_EXTRACT.csv): bilingual source paragraphs with sensory categories and line references. Keyword extraction is deliberately inclusive; dialogue mentioning a sensation remains in the file for review.
- [Sensory audit](SENSORY_AUDIT_TEMPLATE.md): updated opening-chapter location signatures, grounding, and repetition decisions.
- No remaining ERROR or WARNING violations identified within the reviewed chapter prose. This is an editorial review, not a beta-reader result or a publication action.

### Verification

- Frontmatter validator: all 50 edited files pass.
- Counterpart validator with `--strict`: 466 repository posts, zero errors, zero warnings.
- Paired paragraph/scene alignment, unchanged frontmatter/navigation/image references, emphasis and quotation balance, and repeated-sentence checks: pass.
- English dash scan: no more than two per section scene; contiguous trial and tower teaching passages also checked. Spanish dialogue punctuation retained.
- Cross-chapter seven-word narrative repeat scan: only the deliberate reminder of the father's stay-home instruction; no repeated seven-word sensory description found.
- English and Spanish manuscript compilations regenerated from refreshed CSV reports. The report refresh also picks up previously stale metadata elsewhere; no chapter prose outside 1–5 was edited.
- Site application build not run: changes are content/Markdown, and the MDX build dependencies are not installed in this workspace. Metadata and content-structure checks were run instead.

### Boundaries

Later chapters were not rewritten. The Chapter 6 opening was checked to preserve the return to the main hall. Legacy character notes contain older scene numbering and a conflicting account of Shyntara's location during the attack; current chapter events were preserved. Existing sensory issues logged for Chapter 44 remain outside this review.
