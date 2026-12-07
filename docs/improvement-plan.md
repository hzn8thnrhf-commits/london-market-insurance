# The Slip: improvement plan

Status: planned, not started. Drawn from two audits made in December 2026:

- a **first-use audit** on the iPhone Duo (simulated in Chromium at 890×626 unfolded and 466×678 folded, with and without Safari's toolbars);
- a **content audit** against the standard of an undergraduate textbook.

Work is grouped into four tracks. Within each, items are in priority order.

---

## Track A. Interface fixes from the first-use audit

### A1. Questions and sliders must be visible when a step opens (highest priority)

**Finding.** Of the 219 steps with a question or slider, the question or controls start out of sight in 114 (unfolded app), 175 (unfolded Safari), 192 (folded app) and 212 (folded Safari). In chapter 1 in Safari: 5 of 7 unfolded, 7 of 7 folded. A newcomer sees text and a grey **Skip** button and has no cue that anything is below.

**Fix.**
- Unfolded: when the right page would overflow, move the question or the controls onto the left page beneath the picture. The left page currently has the picture floating in empty space.
- Both: show a clear cue when an interaction is below the visible area.
- Replace **Skip** with a label that says what is expected ("Answer to continue"), keeping a quieter way to skip.

**Done when:** a scripted walk of all steps finds no question or control starting out of sight in the unfolded app, and on the folded screen the cue appears whenever one does.

### A2. Folded screen: stop reading through a letterbox

**Finding.** The pinned picture takes a median 43% of the folded screen (51% in Safari, up to 73%), leaving about seven lines between it and the button bar. After a wrong answer, the page scrolls to the explanation and the correct (green) option slides under the pinned picture.

**Fix.** Let the picture shrink or scroll away while reading, with a way to bring it back. After answering, keep the correct option and the explanation in view together.

### A3. Objectives screen renders broken text

**Finding.** In the objectives list, bold words become separate grid cells and collide ("**peril**from a / **hazard**,nd physical…"). It affects *Risk and insurance* (the first lesson screen) and *Risk appetite*. Unfolded, the right page ends "By the end you should be able to:", while the list is on the left page.

**Fix.** Wrap list-item content in a single element so inline formatting flows. Put the objectives where the sentence introducing them can be read alongside them.

### A4. First-visit orientation on the home page

- Explain LM1, LM2 and LM3 in plain words for someone who does not know the CII syllabuses.
- A short "how this works" note: answer before reading on, move the sliders, what "Try this" means.
- An "add to Home Screen" hint for Safari visitors (see A5).
- Correct the page description, which still says "eleven short chapters".

### A5. Safari behaviour (reasoned from iOS behaviour, to be confirmed on a device)

- **Saved progress.** Safari can clear a site's stored data after about seven days without a visit unless it is on the Home Screen, and Home Screen apps keep storage separate from Safari. Encourage installing early, and offer an export/import of progress.
- **Swipe conflict.** Safari's left-edge swipe goes back a page (out of the chapter); the app's swipe right goes back a step. Consider ignoring swipes that start near the edge, or relying on buttons in Safari.

### A6. Answers are one-shot

Allow a question to be retried. Add a review mode (questions only, shuffled, across a chapter or part). Allow resetting a single chapter instead of only the whole course.

### A7. Smaller items

- The arrow label "feeds" overlaps a box in the peril/hazard diagram (chapter 1).
- Fixed pixel text sizes ignore the iOS Larger Text setting; chart labels are 11px.
- Segmented control buttons are 38px tall; Apple recommends at least 44pt.
- Unfolded and held upright (626×890), the single-column layout runs text across a horizontal fold.

---

## Track B. Bringing the content to textbook standard (applies to every chapter)

### Verdict of the content audit

As it stands, The Slip is a good interactive primer, closer to a well-made set of lecture slides with exercises than to the textbook a course is built on. It would not rate as a high-quality undergraduate textbook.

| Dimension | Score /5 | Reason |
| --- | --- | --- |
| Structure and clarity | 4 | Objectives, one idea per step, a summary, defined terms |
| Interactivity and checking understanding | 3.5 | Good questions with feedback on wrong answers, slider challenges; no end-of-chapter problems, answers cannot be retried |
| Depth | 1.5 | About 34,000 words across 29 chapters, roughly 1,200 per chapter |
| Real-world grounding | 1 | No real market event is named; nearly every number is invented |
| Sources and currency | 1.5 | 6 cases and 19 statutes named, but no references, no further reading, no "correct as at" date |
| Quantitative rigour | 2 | Models compute with formulas the reader never sees; about 15 places show any working |
| Accuracy | 3 | Mostly sound, but errors found (B8) and not everything checked |

**What good textbooks do, and the target for this track:**

1. Depth in layers: a clear core, then the mechanics, the exceptions and the debates.
2. Worked examples showing every line of a calculation, followed by graded problems (recall, application, analysis) with answers.
3. Real cases and dated, sourced data.
4. Sources: statutes with section numbers, case citations, regulator rulebooks, further reading, a "correct as at" date.
5. The mathematics shown, not only its result.
6. A running case that ties chapters together.
7. Critical perspective: limitations, debates, incentives.
8. Assessment that tests the stated objectives.

Items B1 to B9 below implement these. **Measure of success:** re-scoring the table above, with every dimension at 4 or better.

**Limits of the audit.** The CII study texts were not available when the audit was made, so the course was judged against textbook practice, not page by page against LM1 to LM3. Legal citations still need checking against primary sources.

The course is about 34,000 words across 29 chapters, an average of about 1,200 words a chapter. A single undergraduate textbook chapter is typically several times that. The aim is not to make every step longer (the step player works because steps are short) but to add depth in layers.

### B1. Layered depth
Keep the short step path as the core. Add, per chapter:
- a **"Read further"** section after the summary, with the fuller treatment (mechanics, exceptions, debates);
- one **worked example** laid out line by line with the formula shown;
- an **end-of-chapter problem set**: 5–8 questions graded from recall to application to analysis, with worked answers, including numerical problems and at least one short case question.

### B2. Real cases and real numbers
Every chapter should anchor its ideas in real events and dated market figures, with sources. At present the course names no real market event. Candidates by chapter are listed in Track C and below.

- History and market: Lloyd's losses of the late 1980s and 1990s, Reconstruction and Renewal (1996) and Equitas; the LMX spiral.
- Principles and claims: the COVID-19 business interruption test case, *FCA v Arch* (UK Supreme Court, 2021).
- Catastrophe and accumulation: Hurricane Katrina (2005), the 2011 Japanese earthquake and Thai floods (contingent business interruption), Hurricane Ian (2022), Los Angeles wildfires (2025).
- Marine and aviation: *Ever Given* (2021, general average), Baltimore bridge (2024), aircraft stranded in Russia (2022 onwards).
- Systemic and cyber: NotPetya (2017), CrowdStrike outage (2024).
- Market data: Lloyd's annual results (premium, combined ratio), dated and sourced.

### B3. Sources, citations and currency
- References and further reading for each chapter (statutes with section numbers, cases with citations, regulator rulebooks, Lloyd's publications, standard texts).
- A visible "correct as at" date for the course, and dated figures.
- Inline source notes for regulatory figures (limits, rates, thresholds).

### B4. Show the mathematics
The models compute with formulas the reader never sees (for example, the diversification model uses the two-risk square-root formula; the capital curve is lognormal). Each model should show its formula and assumptions, with a "how this is calculated" note.

### B5. A running case
Follow one fictional syndicate (and later one MGA) through LM2, LM3 and the MGA part: its plan, its capital, its catastrophe exposure, its reinsurance, its results. Textbooks use a recurring case to connect chapters; ours change examples every step.

### B6. Critical perspectives
Add a short "debate" or "limitations" element where the subject has one. Examples: what a 1-in-200 Value at Risk does not tell you (the size of the loss beyond it); model risk and model change; pro-cyclicality of capital rules; incentives in delegated authority; Lloyd's culture and conduct reviews.

### B7. Consistent register and terminology
- Bring the running commentary beside the sliders and the answer feedback up to the register of the main text.
- Add to the glossary terms the course uses or will use but the glossary lacks: Value at Risk, Tail Value at Risk, Economic Capital Assessment, clash, protection and indemnity, cyber, directors' and officers' liability, warranty and indemnity, political violence, terrorism, Pool Re, kidnap and ransom, contingency, surety, credit insurance, Institute Cargo Clauses, Lloyd's Open Form.
- Link glossary terms from the lesson text.

### B8. Accuracy review
Errors found in this audit (to correct first):

| Where | Problem | Correction |
| --- | --- | --- |
| LM1 · Regulators and protection | Ombudsman award limit given as £355,000 ("in this edition of the text") | £455,000 from 1 April 2026 for acts or omissions on or after 1 April 2019 (£445,000 for 2025/26). Present it as a dated, sourced figure that changes annually |
| LM1 · What London insures, satellite question | Says a satellite in transit to the launch site is marine cargo | Pre-launch cover, including transit from the factory to the launch site, is written by the space market. Rewrite the question |
| LM1 · What London insures, non-marine | "All insurances made compulsory by UK statute fall within [non-marine]" | Not so: shipowners' compulsory oil pollution and passenger liability insurance is marine (largely P&I) |
| LM1 · What London insures, marine | "Marine underwriters also write most political risks, including war and confiscation" | Conflates marine war, political violence and political risk (confiscation, contract frustration, credit), which are distinct specialty classes |
| LM2 · Reinsurance methods | Order of recovery stated as a fixed rule | It depends on each contract's inuring provisions; facultative-then-proportional-then-non-proportional is the usual arrangement, not law |
| LM3 · The market framework | Governance Code said to apply to companies "with a premium listing" | The UK listing regime was reformed in 2024; restate in current terms |

Sources for the first two corrections: [Financial Ombudsman Service, award limits](https://www.financial-ombudsman.org.uk/news/fca-confirms-increase-award-limits-2); [Munich Re, space and satellite insurance](https://www.munichre.com/en/solutions/for-industry-clients/space-and-satellite-insurance-solutions.en.html).

The statutes and cases cited were written from knowledge and have not been checked against primary sources. An expert or source-based review of the whole course should follow these corrections.

### B9. Assessment aligned to objectives
Each chapter objective should be tested by at least one end-of-chapter problem, and the summary should map back to the objectives.

---

## Track C. Topic expansions

Each expanded topic follows the Track B pattern: core steps, worked examples, a problem set, real cases and sources.

### C1. Classes of business (currently one LM1 chapter of about 1,100 words)

Turn it into a part of its own, **"The classes in depth"**, with one chapter per family. Each chapter uses the same template: what is insured and for whom; key wordings and clauses; rating basis and exposure measure; claims profile and tail; accumulation; how the London market is organised for it; a real loss; a worked pricing example; review questions.

1. **Marine**: hull and machinery; cargo (Institute Cargo Clauses A, B, C); protection and indemnity and the International Group of P&I Clubs; marine war; general average and salvage (Lloyd's Open Form). Case: *Ever Given* (2021).
2. **Energy**: upstream (offshore, control of well), downstream, construction, renewables. Cases: Piper Alpha (1988), Deepwater Horizon (2010).
3. **Aviation and space**: airline hull and liability, aviation war, products; space pre-launch, launch and in-orbit. Case: aircraft stranded in Russia (2022 onwards).
4. **Property**: direct and facultative, business interruption and contingent business interruption, binders, terrorism and Pool Re. Case: *FCA v Arch* (2021).
5. **Casualty**: general liability, professional indemnity, directors' and officers', medical malpractice; long tail and social inflation.
6. **Financial and political lines**: cyber, political risk and political violence, trade credit, surety, warranty and indemnity. Cases: NotPetya (2017), CrowdStrike (2024).
7. **Specialty**: kidnap and ransom, contingency, fine art and specie, accident and health, bloodstock.
8. **Reinsurance classes**: property catastrophe, per risk, casualty treaty, retrocession, insurance-linked securities.

### C2. Capital (currently one chapter, plus risk appetite)

Expand to three chapters.

1. **Measuring risk**: loss distributions; Value at Risk and Tail Value at Risk (and why the second says what the first cannot); one-year and ultimate views; model risk. Worked example: VaR and TVaR from a simulated loss table.
2. **The Solvency Capital Requirement in detail**: technical provisions (best estimate plus risk margin) and the Solvency UK changes; SCR modules (premium and reserve, catastrophe, market, counterparty default, operational); aggregation with a correlation matrix (show the formula); own funds and tiers; the MCR corridor. Worked example: a two-module standard formula calculation.
3. **Managing capital**: allocation methods (proportional and marginal), return on risk-adjusted capital; reinsurance as a substitute for capital; third-party capital (quota share sidecars, collateralised reinsurance, catastrophe bonds); rating agency capital models; Lloyd's in depth (forms of Funds at Lloyd's, coming into line, Central Fund contributions, the market's solvency test). Cases: Lloyd's in the 1990s and Equitas; the 2017 catastrophe year.

### C3. Business planning (currently one chapter, plus reading the accounts)

Expand to two chapters, built on the running case (B5).

1. **Building the plan**: measuring rate adequacy and risk-adjusted rate change; selecting an ultimate loss ratio by year of account; large-loss and catastrophe loads from model output; expense planning (fixed and variable); reinsurance spend and the net plan; capital and return. Worked example: a complete one-page syndicate plan.
2. **Governing the plan**: the Lloyd's syndicate business forecast and capital cycle and its timetable; the 2018 "decile 10" review and remediation of the worst-performing classes; performance management and key indicators; incentives and their conflicts; how plans fail. Case: a plan written in a softening market.

### C4. Exposure management (currently one chapter of about 1,000 words)

Expand to three chapters.

1. **Measuring accumulation**: zones (CRESTA), probable maximum loss methods by class; marine (ports and vessels in port), aviation, political violence and cyber accumulations. Cases: Tianjin port explosion (2015), Beirut port explosion (2020), Baltimore bridge (2024).
2. **Catastrophe models in depth**: hazard, vulnerability and financial modules; event loss tables; occurrence and aggregate exceedance curves; average annual loss; Tail Value at Risk; secondary uncertainty and demand surge; vendor models and the effect of model change; forming an own view of risk. Worked example: reading an event loss table.
3. **Controlling it**: the Lloyd's realistic disaster scenarios; catastrophe excess of loss design (retention, limit, reinstatements, hours clause); aggregate covers; non-modelled and secondary perils (wildfire, flood, severe convective storm); climate change. Cases: Katrina (2005), Tohoku and Thai floods (2011), Ian (2022), Los Angeles wildfires (2025).

---

## Track D. Suggested order

1. **A3 and B8**: fix the broken objectives screen and the factual errors (small, high value).
2. **A1 and A2**: make interactions visible and fix the folded reading area. Every later expansion makes this worse until it is done.
3. **B1 to B4 pattern on one chapter**: build the layered depth, worked example, problem set, real case and sources on one chapter (Capital is a good candidate) and review it before rolling out.
4. **C2, C4, C3, C1**: expand capital, exposure, planning, then classes, using the agreed pattern.
5. **B5 to B7, B9 and A4 to A7** alongside, then a full accuracy review (end of B8).
