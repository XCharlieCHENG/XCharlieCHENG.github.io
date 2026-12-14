# Site Conventions

The rules the CV does not carry. Read this before editing any content file, and
extend it whenever the user corrects a rendering decision.

## Research page, `content/research.md`

Two streams, each an `<h2>`, each followed by a prose blurb and then one
`<ol class="paper-list">`. Every paper is one `<li>` holding a `<details>`:

```html
<li><details><summary><strong>TITLE</strong><br>AUTHORS<br><em>STATUS</em> · <a href="URL">Paper</a></summary><p class="paper-abstract">ABSTRACT</p></details></li>
```

The whole entry is one physical line. The CSS in
`assets/css/extended/custom.css` suppresses the disclosure triangle, so the
title itself is the affordance.

Stream assignment follows the method, not the topic. The first stream,
"Economics of Generative AI and Agents", holds the game-theoretic modeling
papers. The second, "LLMs for Research and Decision-Making", holds the papers
that build or study LLMs as instruments. A paper that fits neither is a
question for the user.

Within a stream, papers under review come first and work in progress comes
last. The one exception is the privacy paper, which the user placed at the
bottom of the Research page, below the work-in-progress paper (Oct 2026). The
second blurb is one sentence with no paper counts, so an insertion leaves it
true.

Authors are printed in full, in CV order, with "and" before the last one.
"Xiang Cheng and Manmohan Aseri"; "Xiang Cheng, Manmohan Aseri, Siva
Viswanathan, and Esther Gal-Or".

Status strings capitalize Review even where the CV writes it lowercase.

| CV wording | Site wording |
| --- | --- |
| Under review at Management Science | Under Review at Management Science |
| Under 3rd Round Review at Information Systems Research | Under 3rd Round Review at Information Systems Research |
| Major Revision at Management Science | Major Revision at Management Science |
| Conditional Accepted at Information Systems Research | Conditionally Accepted at Information Systems Research. The CV's "Conditional Accepted" lacks the adverb, and the site uses the standard form (Oct 2026). |
| Modeling in progress, Drafting in progress | Work in progress |
| Large-scale experiment in progress | Work in progress, large-scale experiment underway |

Link labels sit after the status, separated by ` · `. An SSRN or arXiv URL is
labelled `Paper`, a YouTube URL is `Presentation`, and an AIS Electronic
Library URL is `ICIS 2025 Proceedings` or the equivalent proceedings name.

A work-in-progress entry carries a one-sentence description in place of an
abstract, because no abstract exists yet. It is the user's sentence, not a
generated one.

## Teaching page, `content/teaching.md`

One `<h2>` per institution, then one `<h3>` per course carrying the course code
in parentheses. Under each heading comes a `Role, Term` line and then a prose
paragraph of one or two sentences. Entries are separated by `---`.

The CV writes teaching as bullets. The site writes prose, so a CV bullet is
rewritten into a sentence and never pasted in as a fragment.

A course entry can end with a link to its syllabus PDF in `static/files/`. No
CV field feeds it, and a sync leaves it alone. `tools/syllabus_pdf.py` rebuilds
the BMGT 302 file from the Markdown in the course folder.

## Impact page, `content/impact.md`

Honors and Grants lists the UMD era only. The two Renmin University awards on
the CV are deliberately absent, and finding them absent is not a discrepancy to
fix. The format expands the CV's abbreviation:

```
- Smith Internal Research Grant, University of Maryland, $17,000 · 2026
```

Newest first, and a range for a multi-year award.

Conference Presentations groups by the year in the CV's parenthetical date, one
line per year, newest year first, venue short names separated by ` · ` and
sorted alphabetically inside the line:

```
**2026** · ACM Collective Intelligence · CIST · Fisher AI in Business · WAICI
```

A venue appears once per year no matter how many papers it hosted.

Three inclusion rules decide what reaches a year line:

1. A talk marked `†` on the CV is presented by a coauthor and does not appear.
   This is the rule commit `ca3c4b6` established, "list only self-presented
   talks".
2. A talk marked `‡` is an invited talk the user gave himself, and it does
   appear. INFORMS Annual Meeting and AI Lightning Talks are both `‡` and both
   listed.
3. A departmental or program research presentation does not appear, because the
   heading says Conference Presentations. "UMD Smith IS PhD Research
   Presentation" is excluded on this rule while "AI Lightning Talks at UMD
   Smith School", a school-wide event, is included.

Venue short names, extended as new venues arrive:

| CV venue | Site short name |
| --- | --- |
| The 14th ACM Collective Intelligence Conference (CI 2026) | ACM Collective Intelligence |
| AI Lightning Talks at UMD Smith School | AI Lightning Talks at UMD Smith |
| Conference on AI, ML, and Business Analytics (AI/ML) | AI/ML |
| Biz AI Conference at The University of Texas at Dallas (BizAI) | BizAI |
| Conference on Information Systems and Technology (CIST) | CIST |
| Conference on Digital Experimentation (CODE@MIT) | CODE@MIT |
| Fisher AI in Business Conference | Fisher AI in Business |
| International Conference on Information Systems (ICIS) | ICIS |
| INFORMS Annual Meeting | INFORMS Annual Meeting |
| INFORMS Workshop on Data Science 2025 | INFORMS Workshop on Data Science |
| Workshop on AI and the Future of Collaborative Innovation (WAICI) | WAICI |
| Workshop on Information Systems and Economics (WISE) | WISE |
| Workshop on Information Technologies and Systems (WITS) | WITS |

Academic Service prints one bullet per role, with the journal or conference
name italicized where it is a journal, the acronym in parentheses where the CV
uses one, and the years after ` · `.

The Elsewhere section is hand-written and no CV field feeds it. Leave it alone.

## CV page, `content/cv.md`

The education table is a `<div class="education">` of three-column rows, in the
order Maryland, New York University, Renmin. Note that this order is not the
CV's, which sorts by start date. The page then links and embeds
`/files/CV.pdf`.

Contact details are deliberately absent from this page. Commit `ca3c4b6`
removed them, so a CV contact block change does not come back here.

## Homepage, `hugo.yaml`

Every homepage string lives under `params.profileMode`, because PaperMod's
profile mode ignores the body of `content/_index.md`. The subtitle names the
program, the school, and the two research areas. A CV change reaches this file
only when the Research Interests block or the affiliation changes.

## Decisions carried forward

Each row is a rendering question the user has already answered. Applying the
row is the whole job; asking it again is the failure this section prevents.

| Question | Answer | Settled |
| --- | --- | --- |
| Does the Teaching page print enrollment counts? | No. The CV dropped "(22 students)" from BMGT 302 and the site dropped the sentence with it. Do not reintroduce a headcount for any course. | Aug 2026 |
| The CV dropped "incoming" from the AI Bootcamp audience. Does the site follow? | No. The Teaching page keeps "incoming Smith MBA students". The CV edit is a space trim and not a change of audience. | Aug 2026 |
| Does a work-in-progress paper show its CV sub-status? | Only where the CV names a running data collection. "Large-scale experiment in progress" becomes "Work in progress, large-scale experiment underway"; "Modeling in progress" and "Drafting in progress" both become plain "Work in progress". | Aug 2026 |
| Does a CV change to the MBA AI Bootcamp bullets change its Teaching paragraph? | No. The paragraph is the user's own wording and stays fixed: "A short course introducing incoming Smith MBA students to agentic AI. I design and teach two sessions: (1) agentic AI for case analysis and (2) vibe coding for business applications. The course is offered twice, once in person and once online." Rewording or trimming of the CV bullets leaves it alone. A major change to the CV entry, such as its removal, a new role, or new session topics, goes to the user as a question before any edit. The heading and the role line still follow the expected-change table. | Sep 2026 |
| Does the BMGT 398I paragraph name a topic the CV does not carry? | Yes. The user supplies it: "I am invited to teach two sessions of this course, both on agentic AI." A sync keeps the topic although the CV lists none. | Sep 2026 |
| The CV drops "Guest instructor" from the Bootcamp bullets and adds "(inaugural offering)" to its heading. What does the Bootcamp role line say? | "Instructor, Fall 2026 (inaugural offering)". The `### MBA AI Bootcamp` heading stays plain, because the other headings carry a course code in parentheses and not a descriptor. The paragraph stays fixed. | Oct 2026 |
| The CV adds "redesigned the course around AI" to BMGT 302. Does the paragraph carry it? | Yes. The paragraph is the user's own wording and stays fixed: "The course teaches Python programming and AI skills to business school students, including information systems majors and students in other relevant majors. I redesign the course around AI." The user rejected the earlier first sentence because it repeated the course title. A sync does not rewrite the paragraph from the CV bullet. | Oct 2026 |
| The CV adds a Poets&Quants interview link under the Bootcamp. Does the Teaching page carry it? | Yes, as one link line below the fixed paragraph: "Featured in a Poets&Quants interview with Dean Prabhudev Konana", linked to the CV's URL. | Oct 2026 |
| The build overflows to a fourth page, with one line alone on it. Does the sync hold `CV.pdf`? | No. The user chose to deploy the four-page PDF and to trim `main.tex` on their own schedule. Flag the overflow in the report and deploy. | Oct 2026 |
| The CV carries "LLMs for Explainable Business Decision-Making" (Wen Wang, Anindya Ghose) under Work-in-progress with no status. Does the Research page list it? | No. The user deprioritized the paper and withholds it from the site. A sync does not re-add it, whatever its CV status, and asks first if its status changes. The Impact page keeps its venues, because CIST and the INFORMS Workshop on Data Science also hosted other papers. | Oct 2026 |
| With that paper withheld, what does the second stream blurb say? | One sentence: "This stream treats large language models as instruments for research and decision-making." The two count sentences are gone. | Oct 2026 |
| The CV prints "Xiang (Charlie) Cheng" on J1 only. What does the site print? | "Xiang (Charlie) Cheng and Manmohan Aseri" on the "Incentive Issues in Developing Factual LLMs" entry only. Every other entry keeps "Xiang Cheng". | Oct 2026 |
| The CV's Research Interests change from "Generative Artificial Intelligence" to "Agentic AI" and the methods reorder. What does the site change? | The Research page intro and the homepage subtitle in `hugo.yaml` follow: "agentic AI", and the methods in the CV's order. The first stream heading stays "Economics of Generative AI and Agents". The meta description and keywords in `hugo.yaml` still say "generative AI" and wait for the user's word. | Oct 2026 |
| The CV changes the privacy paper from "Under review at Information Systems Research" to "Under review". What does the site print? | "Under Review", with no journal named. The paper stays at the bottom of the Research page. | Nov 2026 |
| The withheld explainable-LLM paper gains "Under review" and a Paper Link on the CV. Does the Research page list it now? | No. It stays withheld. | Nov 2026 |
| The CV retitles the publisher paper to "LLMs as Style Replicators: The Economics of Training on Publishers' Content". | The site takes the new title. The user replaces the one-sentence description with their own; until it arrives the old line stays. | Nov 2026 |
| The CV adds "Cited in OECD report Competition and Agentic AI (2026)" under "Breaking AI Collusion with Consumer AI". Where does the site show it? | In two places. The paper's Research entry gains a line below its status, "Cited in the OECD report *Competition and Agentic AI* (2026)", with the title linked to the CV's URL. The Impact page gains a "Policy Citations" section above Conference Presentations, one bullet per citing report in the Honors format, with the year after ` · `. A later policy citation follows the same two placements. | Dec 2026 |
