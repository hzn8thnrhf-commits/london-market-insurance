# The Slip: improvement plan

> **Purpose changed (December 2026).** The Slip is now a field guide for a finance business partner in an MGA. The reader needs to understand how the business's functions connect, so as to discuss them with underwriters, the exposure management team, the capital and reserving team, FP&A, underwriting governance, and investors and capital providers. It is no longer exam preparation. The new structure, and a chapter-by-chapter assessment for this purpose, are in [restructure.md](restructure.md). Where this plan refers to the LM syllabuses, read them as sources, not targets.

Status: planned, not started. Drawn from two audits made in December 2026:

- a **first-use audit** on the iPhone Duo (simulated in Chromium at 890×626 unfolded and 466×678 folded, with and without Safari's toolbars);
- a **content audit** against the standard of an undergraduate textbook;
- a **topic critique** of capital, business planning, exposure management and investors' return on capital, against the CII study texts (LM1 2022, LM2 2018 and LM3 2024 study texts).

Work is grouped into six tracks: A to C are changes, D is the order of work, E lists further reviews, F lists sources. Within each, items are in priority order.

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

**Limits of the audit.** The general audit was made without the CII study texts. They have since been used for the topic critique (C2 to C5); the remaining chapters still need the same comparison (E4). Legal citations still need checking against primary sources.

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

Further problems found in the topic critique (C2 to C5):

| Where | Problem | Correction |
| --- | --- | --- |
| LM3 · Pricing a risk, "The components of a premium" | A slider labelled "Return on capital" is a profit margin as a percentage of premium | Rename it "Profit margin on premium" and show margin = return on capital × capital ÷ premium (C5) |
| LM3 · The market framework and Capital | Two different, hidden formulas for return on capital give different answers for similar books | One formula, shown wherever it is used (C5) |
| LM3 · Capital, "What capital is for" | Capital measured as worst-year claims minus expected claims, ignoring premium margin, expenses and non-claims risks, without saying so | Measure against the whole result and state the assumptions (C2) |
| LM3 · Exposure and accumulation | The exceedance curve comes from an invented formula; average annual loss is never calculated | Derive both from a visible event loss table (C4) |
| LM3 · Building the business plan, "Approval at Lloyd's" | "Each autumn the managing agent submits..." is imprecise | Use the actual timetable from LM3 3B4 (C3) |

The statutes and cases cited were written from knowledge and have not been checked against primary sources. An expert or source-based review of the whole course should follow these corrections.

### B9. Assessment aligned to objectives
Each chapter objective should be tested by at least one end-of-chapter problem, and the summary should map back to the objectives.

---

## Track C. Topic expansions

> The new structure in [restructure.md](restructure.md) supersedes the chapter layout proposed in this track. The critiques and fixes below still apply as content and are re-homed: C1 classes of business becomes 2.1; C2 capital becomes 6.2 and 6.3; C3 business planning becomes 7.1 and 7.4; C4 exposure management becomes Part 3; C5 return on capital for investors becomes 6.3, 6.4 and 7.3.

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

### How topics C2 to C5 were reviewed

Each topic was compared with the CII study texts: LM1 (2022 study text), LM2 (2018 study text) and LM3 (2024 study text). LM3's syllabus gives learning outcome 3, business planning and capital setting, about 18 of its 75 exam questions, and learning outcome 4, pricing including disaster scenarios and catastrophe models, about 12.

For these topics the course has about 3,500 words of teaching text, against about 11,700 in LM3 chapter 3 and 1,400 in LM3's section on aggregation, catastrophe models and disaster scenarios. In places the course goes further than the study text, mainly in the arithmetic: diversification, allocation, leverage and reading an exceedance curve. But it leaves out much of what the exam tests, which is the specific practice of the London Market, especially at Lloyd's.

LM2 is the oldest text, and parts of its solvency chapter are out of date: it describes Solvency II as new, gives a 50% loading for volatile classes from the regime before it, and quotes 2017 Central Fund contribution rates. Use LM2 for structure, not for current figures.

### C2. Capital

**What is good.** The course explains what capital is for, return periods, the three measures of capital (regulatory, economic, rating agency), the SCR and MCR ladder, standard formula and internal models, diversification, allocation, the cost of capital, leverage and the Lloyd's uplift. Most of that is beyond LM3, which treats capital mostly in words.

**What the syllabus covers that the course does not** (LM3 3A, 3C5 and 3D4; LM2 chapter 4):
- The regulator's rule that a firm's capital and liquidity must be adequate in **amount and quality** at all times (quoted in LM3 from the PRA's rules).
- What counts as capital: regulatory capital, and long-term debt that the PRA accepts as capital.
- What a firm must do when capital falls short: raise shares or eligible debt, write less of the classes that use most capital, or buy more good-quality reinsurance.
- The Lloyd's capital return, filed by each syndicate, and Lloyd's **loading** a syndicate's capital when its plan carries more risk, for example heavy reliance on low-rated reinsurers.
- The ORSA as Lloyd's frames it in its Principles 3 (capital) and 10 (governance, risk management and reporting), at foundation and advanced levels.
- Enterprise risk management as a cycle (identify, assess, address, review and report) with a risk register.
- "Black swans": the World Trade Center (2001), Tianjin (2015) and the pandemic (2020), and the argument over whether the pandemic was one.

**What is weak or wrong.**
- The capital curve measures capital as "worst-year claims minus expected claims". That ignores the premium margin, expenses and every risk other than claims, and the course never says so.
- The curve's shape and its "steady, moderate, volatile" settings are not explained or linked to real classes.
- The formulas are hidden. For example, the diversification figure of £109m comes from √(80² + 60² + 2 × 0.2 × 80 × 60), which is never shown.
- No real figures and no real cases.
- Value at Risk and Tail Value at Risk are never named, and the one-year and ultimate views are mentioned only in passing.

**How it will be fixed.** Rebuild as three chapters, using the running syndicate (B5).
1. **Why capital, and how much.** Purpose; the adequacy rule; the 1-in-200, one-year standard; Value at Risk and Tail Value at Risk with a worked table; one-year and ultimate views. Correct the capital model so capital is measured against the whole result (premium less claims less expenses), with the formula shown and the volatility settings tied to named classes.
2. **The regulatory and Lloyd's framework.** SCR and MCR; what counts as capital (amount, quality, eligible debt, with tiers in "read further"); the standard formula's risk modules and how they are combined (formula shown); internal models and the use test; the Solvency UK changes, dated and sourced. At Lloyd's: ultimate SCR, the 35% uplift and the Economic Capital Assessment; forms of Funds at Lloyd's (cash, securities, letters of credit); coming into line; the Lloyd's capital return; capital loadings from the plan review; the Central Fund and its current contribution rates (from Lloyd's, not LM2's 2017 figures).
3. **Managing capital.** Diversification (formula shown); allocation; the cost of capital; leverage; what to do when capital is short, with a worked example of the capital relief bought by reinsurance; third-party capital (links to C5); stress and reverse stress testing (the FCA's requirement, quoted in LM3); the ORSA at Lloyd's; black swans.

**Cases:** the Lloyd's losses of the late 1980s, Reconstruction and Renewal and Equitas (LM1); the collapse of Independent Insurance (cited in LM3); the World Trade Center, Tianjin and the pandemic (LM3); the 2017 catastrophe year (to be verified against Lloyd's results).

**Done when:** every point of LM3 learning outcome 3.3 appears in the coverage matrix (E4) with a step and a question; every model shows its formula; each chapter has a worked example and a practice set.

### C3. Business planning

**What is good.** The course builds a premium plan from retention, rate change, exposure change and new business; separates growth from rate; on-levels past loss ratios; splits the loss ratio into attritional, large and catastrophe (the same split the Lloyd's syndicate business forecast asks for); moves from gross to net with reinsurance; and covers reforecasting and the cost of remediation. That arithmetic is beyond LM3.

**What the syllabus covers that the course does not** (LM3 3B and 3C, learning outcomes 3.1 and 3.2):
- What a plan contains: classes, gross written premium, planned loss ratios, premium phasing, geographical spread, acquisition and operating costs, sources of business, investment strategy and expected returns, and reinsurance strategy.
- SMART targets and version control; the advantages and drawbacks of having a plan; that a good plan changes during the year.
- Regulatory expectations: the FCA's requirement to reverse stress test the business plan (SYSC); governance arrangements (SYSC 4.1); record keeping (SYSC 9.1.1); Lloyd's Principle 1, sub-principles 2 and 3, at foundation level.
- **The syndicate business forecast:** what goes into it (exchange rates set by Lloyd's, classes of business and risk-code mapping, distribution channels and maximum line sizes, the underwriting performance forecast, premium income development, loss ratio composition, type of placement, premium bridging analysis, capacity information on aligned and non-aligned capital, underwriting controls, realistic disaster scenarios, outwards reinsurance).
- **The timetable:** planning from about April; mid-year discussions with Lloyd's, including one-year and three-year plans; submission by early September; approval by the end of November. Also the light-touch, standard and high-touch categories; the 2023 requirement for an ESG strategy; the 2024 questions on delegated authority and property binders.
- **The review:** by the Syndicate Business Performance team and the Capital and Planning Group, which look for plans that are logical, realistic and achievable; Lloyd's market-wide view, for example several syndicates planning to grow the same class, or many relying on one reinsurer; capital loadings.
- **Monitoring returns to Lloyd's:** quarterly gross data (signed premium, paid and outstanding claims, IBNR), monthly performance management data (written premium, benchmark price, risk-adjusted rate change), quarterly class-of-business performance, the annual realistic disaster scenario return, and the quarterly reinsurance programme.
- Data accuracy (Lloyd's Principles 1, 10 and 12); changing the plan for good reasons, with approval obtained before acting; monitoring capital throughout the year.

**What is weak or wrong.**
- The plan never reaches capital or return on capital. It stops at the net result, so the reader never sees why investors care about the plan.
- The book is a single line, with no classes, no phasing, and no difference between written and signed or written and earned.
- There is no complete plan document to look at.
- The on-levelling formula is hidden.
- There are no real cases.
- "Each autumn the managing agent submits..." is imprecise against the actual timetable.

**How it will be fixed.** Rebuild as three chapters on the running syndicate.
1. **Building the plan.** Contents; premium build-up by class, with phasing and a premium bridging analysis; signed against written; the on-levelling formula shown; loss ratio by component; expenses split into acquisition and operating, including Lloyd's charges; reinsurance spend; investment return; the result; the capital requirement and the return on capital (links to C2 and C5); a stress test and a reverse stress test. Worked example: a complete one-page plan laid out like the syndicate business forecast.
2. **The plan at Lloyd's.** Each part of the syndicate business forecast explained with an example row; the timetable; the touch categories; who reviews it and against what criteria; the market-wide view; capital loadings; the ESG and delegated authority requirements, dated; what happens without approval.
3. **Monitoring and changing the plan.** Internal monitoring; the table of returns to Lloyd's; benchmark price and risk-adjusted rate change; data quality; good and bad reasons to change a plan; monitoring capital; remediation (kept from the current chapter).

**Cases:** Lloyd's results for 2017 and 2018 and its review of each syndicate's worst-performing business ("decile 10"), both to be verified against Lloyd's publications.

**Done when:** learning outcomes 3.1 and 3.2 are fully mapped in the coverage matrix, and the running syndicate's plan feeds the capital (C2) and investor-return (C5) chapters.

### C4. Exposure management

**What is good.** The course shows that well-priced risks can still make a dangerous portfolio; makes the reader hit an aggregate limit; explains the parts of a catastrophe model; reads an exceedance curve against capital; shows how reinsurance changes the net position; and covers clash and data quality.

**What the syllabus covers that the course does not** (LM3 4A3 and 4A4, learning outcome 4.3; LM2 chapters 1 and 7):
- How aggregation arises in each class: property, personal accident and travel (an air crash), marine cargo (a sinking), aviation (a hangar fire), professional indemnity and financial lines (a financial crisis), products (a contaminated product), yachts (a Caribbean hurricane). Also across classes, for example a storm producing property, liability and contingency claims; and Lloyd's cyber and pandemic scenario reports.
- Recording exposure: easy for property by postcode, hard for ships, cargo, aircraft and people. Rig locations are plotted; satellite insurers track which launch vehicle carries which satellites. Branch office controls; measuring capacity by aggregates.
- What catastrophe modelling is (many simulated events, each with an annual probability); its uses (the probable maximum loss used to set reinsurance; the risk premium for individual properties); deterministic and probabilistic approaches.
- **Lloyd's realistic disaster scenarios:** three sets. Compulsory scenarios, as listed in LM3: two consecutive Atlantic seaboard windstorms; Florida, Gulf of Mexico, European and Japanese windstorms; California, New Madrid and Japanese earthquakes; UK flood; cyber; terrorism in two places in New York. Specific scenarios reported above a threshold: marine, loss of a major complex, aviation collision, satellite, liability, political. And syndicate-defined windstorm and earthquake scenarios. The purpose is to stress test each syndicate and the market, protecting the Central Fund, and the return is filed yearly.
- Events that caught the market out: Deepwater Horizon (2010); the Japanese tsunami and Thai floods (2011); Superstorm Sandy (2012); the Arab Spring; the Tianjin port explosion (2015).

**What is weak or wrong.**
- The exceedance curve comes from an invented formula, loss = 6 × (ln T)^1.8, which is not shown or explained.
- Average annual loss is defined but never calculated.
- The reinsurance slider has no price, so more cover always looks better and there is no real decision to make. Reinstatements and reinsurer credit risk are not modelled.
- Disaster scenarios are described only in general terms.
- No real events are used.
- Probable maximum loss and disaster scenarios are taught in the LM2 underwriting chapter and again here, without the second building on the first.

**How it will be fixed.** Rebuild as three chapters.
1. **Aggregation.** How it arises in each class (table) and across classes; recording exposure for fixed and moving risks; zones; aggregate limits and capacity; branch controls; probable maximum loss, moved here from the underwriting chapter and linked back, with deterministic and probabilistic approaches. Cases: Tianjin, the Thai floods, Deepwater Horizon.
2. **Catastrophe models.** Simulated event sets; a worked event loss table (about ten events) from which the reader calculates the average annual loss and reads the exceedance points, replacing the invented curve; occurrence and aggregate curves; the average annual loss in the risk premium; the probable maximum loss in reinsurance buying; model limits and model change; non-modelled perils; climate change (the Lloyd's report LM3 cites).
3. **Disaster scenarios and control.** The three sets of Lloyd's scenarios, checked against the current Lloyd's specification before use; a worked scenario from gross to net by class; catastrophe excess of loss priced by rate on line, so buying cover becomes a real trade-off between cost and protection; reinstatements; reinsurer credit risk; clash; the list of events that caught the market out.

**Done when:** learning outcome 4.3 is fully mapped; every model is derived from a table the reader can see; at least five real events are used.

### C5. Return on capital for investors (new)

**What is wrong now.** There is no chapter on it. The subject is scattered across five chapters, and three of them use different hidden calculations:
- *The market framework* computes return on capital as (100 − combined ratio) × 1.5 + 3, with no explanation of the 1.5 or the 3.
- *Capital* computes it as (100 − combined ratio + 3) ÷ capital per £100 of premium (£30m, £60m or £120m by class).
- *Pricing a risk* has a slider labelled "Return on capital" that is actually a **profit margin as a percentage of premium**, which is a different quantity. A 10% margin on premium is not a 10% return on capital: if capital is 60% of premium, a 10% return on capital needs a margin of only 6% of premium.
- Tax, dividends and the investment return earned on the capital itself are ignored everywhere. The 10% hurdle rate is asserted, not derived.

**What the syllabus covers that the course does not** (LM3 1B, 3A1, 3D and 4B3; LM1 chapter 5):
- Who invests and from where (LM3 gives Lloyd's capital by source; use the latest Lloyd's annual report figures).
- Why invest in London, with the historical selling points: double-digit returns when interest rates were low, diversification, the Central Fund, licences, distribution, access to US surplus lines, expertise and regulation. And the challenges: growing overseas capacity, high expense ratios, the regulatory burden, and the competitiveness objective in the Financial Services and Markets Act 2023.
- Return on equity, capital or investment, together with acceptable volatility.
- At Lloyd's, investors can **use their assets twice**: Funds at Lloyd's can be provided by bank guarantee or secured on an investment portfolio, so the same assets earn investment returns and support underwriting.
- Aligned and non-aligned capacity; new routes for capital (insurance-linked securities, "syndicate in a box", algorithmic following such as Ki).
- Dividends and retained profit; return on capital employed and the combined ratio; LM3's rule of thumb that investors generally look for at least twice the bank deposit return; judging profitability over several years because reserves are estimates; gearing.
- The investor's risks in history: unlimited liability before 1994; the late-1980s losses (Hurricane Hugo, Piper Alpha, asbestos and pollution); reinsurance to close and open years; Reconstruction and Renewal and Equitas; corporate capital since 1994.

**How it will be fixed.** A new chapter, "Investing in insurance", placed after Capital, with:
1. **Who provides capital, and how.** Shareholders; Lloyd's members (corporate and individual); aligned and non-aligned capacity; insurance-linked securities and newer routes; the history of unlimited liability and Reconstruction and Renewal.
2. **How the return is made**, with one formula used everywhere in the course and shown to the reader: return on capital = (underwriting result + investment return on premiums and reserves + investment return on the capital itself − tax) ÷ capital. A worked example; return on equity and return on capital employed; dividends and retained profit.
3. **Return against risk.** Hurdle rates (LM3's twice-the-bank-rate rule of thumb, and the textbook approach of the risk-free rate plus a premium for risk); volatility and the 1-in-200 standard; judging over several years; how investors' money entering and leaving drives the insurance cycle.
4. **Investing at Lloyd's in practice.** Capacity; Funds at Lloyd's and using assets twice; the Economic Capital Assessment; the costs a member bears (managing agent's fee and profit commission, Lloyd's subscriptions and Central Fund contributions, members' agent fees, at current rates from Lloyd's); timing (year of account, reinsurance to close, open years). A worked example of a member's return, as a percentage of capacity and as a return on Funds at Lloyd's.
5. **The accounts as the investor's scorecard** (links to *Reading the accounts*): an income statement laid out as in LM3, gearing, and the Independent Insurance collapse.

**Corrections across the course:** replace the three conflicting calculations with the single formula; rename the pricing slider "Profit margin on premium", and show how it relates to return on capital (margin on premium = return on capital × capital ÷ premium).

**Done when:** one return-on-capital formula is used across the course and visible wherever it is used; LM3 sections 1B, 3A1, 3D9 and 4B3 are mapped in the coverage matrix; the chapter has worked examples and a practice set, sourced from the Lloyd's annual report and Lloyd's membership guidance.

---

## Track E. Further reviews still to make

Neither audit covered these. Each is worth doing before or alongside the content expansion.

### E1. Test on a real iPhone Duo
Every finding so far comes from Chromium at assumed sizes (890×626 unfolded, 466×678 folded, Safari toolbars estimated at about 90px). Measure the real viewport in Safari and as a Home Screen app, folded and unfolded, in both orientations. Check whether Safari reports the fold through the viewport-segments media query; if not, the layout depends entirely on the width rule. Re-run the A1 audit at the true sizes.

### E2. Watch real learners
Three to five people new to insurance, each doing one chapter while thinking aloud. Note where they hesitate, skip, misread a question or miss a slider. This tests what the scripted audit cannot: whether the explanations actually teach.

### E3. Expert review of the subject matter
An experienced London Market underwriter or broker for LM1 and LM2; an actuary for capital, pricing, reserving and exposure; a lawyer for the legal chapters (contract, principles, regulation, wordings). Each reviews accuracy, currency and what a practitioner would consider missing.

### E4. Map against the current CII syllabuses
*Lower priority since the change of purpose: use the syllabuses to check nothing important is missing, not as the target.*
First findings from the LM3 syllabus (75 multiple-choice questions in two hours): learning outcome 1, the framework, about 5 questions; 2, policy wordings, about 16; 3, business planning and capital, about 18; 4, pricing, about 12; 5, methods of writing business, distribution and delegated underwriting, about 24. Outcome 5 is the largest part of the exam, yet the course gives it one short LM3 chapter (about 950 words) and one short LM2 chapter on delegated underwriting. Outcome 2 has one chapter. Both need the same treatment as C2 to C5.

The LM2 text used is the 2018 study text. Obtain the current LM1, LM2 and LM3 syllabuses and their learning outcomes, build a coverage matrix (outcome against chapter and step), and fill the gaps. Check the current exam format for each unit, and add exam-style practice to match.

### E5. Accessibility
A WCAG 2.2 AA review: VoiceOver reading order and labels for charts and diagrams; text alternatives for every model; colour contrast in light and dark mode; meaning carried by colour alone (red and green answer states, chart tones); support for the iOS text size setting; reduced motion.

### E6. Diagrams
A review of all flow diagrams and charts for legibility on the folded screen, consistent use of colour, labels that collide, and whether each picture explains more than the text beside it. Replace diagrams that only restate a list.

### E7. Glossary
Check every definition for accuracy and consistency with the lessons, add the missing terms (B7), and cover terms introduced by the expansions.

### E8. Style guide
A short house style: British spelling, number and currency formats (£m, £bn, percentages), how statutes and cases are cited, how terms are introduced, tone for the main text, the slider commentary and the answer feedback. Apply it in one pass.

### E9. Keeping it current
An annual review, each spring, of figures that change: Ombudsman award limits, compensation scheme limits, insurance premium tax rates, Lloyd's capital uplift, regulatory reforms (Solvency UK, listing rules), market statistics. Keep a dated list of every such figure and where it appears.

### E10. Rights and attribution
The structure follows the CII study texts and must stay in our own words. Check that no passage is close to the texts, credit sources (B3), quote nothing beyond short extracts, and keep a disclaimer that the course is not affiliated with the CII or Lloyd's.

### E11. Automated checks in the repository
The audit scripts used so far (walk every step at several sizes; check every question and challenge; measure what is visible without scrolling) lived in a temporary workspace and have already been lost once. Put them in the repository with instructions, and run them before every release.

---

## Track F. Sources for the content

Use these to write, check and cite (B3). Paywalled works are noted. Always write in our own words.

### Law and regulation (primary, free)
- **Legislation:** [legislation.gov.uk](https://www.legislation.gov.uk) for the Marine Insurance Act 1906, Consumer Insurance (Disclosure and Representations) Act 2012, Insurance Act 2015, Third Parties (Rights against Insurers) Act 2010, Contracts (Rights of Third Parties) Act 1999, Consumer Rights Act 2015, FSMA 2000 and 2023, Bribery Act 2010, Proceeds of Crime Act 2002, Data Protection Act 2018.
- **Cases:** [BAILII](https://www.bailii.org) and the [UK Supreme Court](https://www.supremecourt.uk), including *FCA v Arch* [2021] UKSC 1.
- **FCA Handbook:** [handbook.fca.org.uk](https://handbook.fca.org.uk): PRIN (including the Consumer Duty), ICOBS (conduct and claims), CASS 5 (client money), PROD (product governance and fair value), DISP (complaints and Ombudsman limits), SYSC and COCON (governance and conduct rules).
- **PRA Rulebook and supervisory statements:** [Bank of England, prudential regulation](https://www.bankofengland.co.uk/prudential-regulation): Solvency UK, technical provisions and the risk margin, internal models, the ORSA, insurance stress tests.
- **Other authorities:** HMRC guidance on insurance premium tax; OFSI financial sanctions guidance; ICO guidance on personal data breaches; [Financial Ombudsman Service](https://www.financial-ombudsman.org.uk); [FSCS](https://www.fscs.org.uk).

### The London Market (free unless noted)
- **Lloyd's** ([lloyds.com](https://www.lloyds.com)): annual reports and results; Principles for doing business; market bulletins; realistic disaster scenario specifications; capital setting guidance; delegated authority guidance; Blueprint Two.
- **Market bodies:** [LMA](https://www.lmalloyds.com) (model clauses and wordings), [IUA](https://www.iua.co.uk) (London Company Market statistics report), the London Market Group (market size and "London Matters" reports), LIIBA, Velonetic (bureau processing).
- **Placing standards:** the Market Reform Contract standard and guidance; the General Underwriters' Agreement.

### Market data and catastrophe history
- **Swiss Re Institute** *sigma* reports (catastrophe losses, market size); **Munich Re** NatCat data.
- Reinsurance broker market reports (Gallagher Re, Aon, Howden, Guy Carpenter) for rate movements and renewals.
- Rating agency sector reports (AM Best, S&P, Fitch); some are free summaries, full reports paywalled.
- [Artemis](https://www.artemis.bm) for catastrophe bonds and insurance-linked securities.
- [Oasis Loss Modelling Framework](https://oasislmf.org): an open-source catastrophe modelling platform, useful for showing how a model works inside.

### Actuarial texts (free unless noted)
- Casualty Actuarial Society ([casact.org](https://www.casact.org)): Werner and Modlin, *Basic Ratemaking* (pricing); Friedland, *Estimating Unpaid Claims Using Basic Techniques* (reserving, triangles).
- Institute and Faculty of Actuaries ([actuaries.org.uk](https://www.actuaries.org.uk)): general insurance working party papers on reserving, pricing and capital.
- Klugman, Panjer and Willmot, *Loss Models* (paywalled): loss distributions, credibility.

### Textbooks and reference works (paywalled)
- Rejda and McNamara, *Principles of Risk Management and Insurance*; Harrington and Niehaus, *Risk Management and Insurance*: models of undergraduate textbook structure.
- Birds, *Birds' Modern Insurance Law*; Merkin, *Colinvaux's Law of Insurance*: insurance law.
- The current CII study texts for LM1, LM2 and LM3, and the CII's own syllabus documents (E4).

---

## Track D. Suggested order

Superseded by section 8 of [restructure.md](restructure.md). In short:

1. **Quick corrections**: the broken objectives screen (A3) and the factual and calculation errors (B8).
2. **Interface**: make every question and slider visible when a step opens, and fix the folded reading area (A1, A2).
3. **Start here**: the map of the business, the running case (Larkspur Specialty) and the chapter template, piloted on one chapter for review.
4. **Parts in the order the reader's conversations need them**:
   1. underwriting and classes, with portfolio management;
   2. exposure;
   3. capital and capital providers;
   4. reserving;
   5. governance and the panel;
   6. planning and finance;
   7. reinsurance;
   8. foundations.
5. **Alongside**: the remaining items in Tracks A, B and E as each part is rebuilt.
