# The Slip

A field guide to how an MGA works, team by team, for a finance business partner who is new to insurance. It is an iPhone web app designed for the iPhone Duo: you can add it to your home screen, and it works offline.

## What it is for

The reader works in finance at an MGA and needs to hold their own with every team: underwriters, exposure management, capital and reserving, FP&A, underwriting governance, and the carriers and investors behind the capacity. So the course is arranged like the business, one part for each team you talk to, not like an exam syllabus. Each chapter is tagged with the teams it helps you talk to: **UW**, **EM**, **C&R**, **FP&A**, **GOV**, **CAP**, or all teams.

The running case is your own kind of MGA: fifteen specialty classes in seven families, and a panel of four carriers (a company market with a right of first refusal, Syndicates A and B at Lloyd’s, and a Lloyd’s consortium). Figures in the models are invented to teach; real cases are dated and sourced.

## What it covers

| Part | Chapters |
| --- | --- |
| **Start here** · The map and your panel | S.1 How an MGA works · S.2 Your panel |
| **Part 1** · Foundations | 1.1 Risk, insurance and the policy · 1.2 The London Market and where an MGA sits · 1.3 The MGA business model |
| **Part 2** · Underwriting | 2.1 Classes of business · 2.2 How an underwriter decides · 2.3 Pricing and rate adequacy · 2.4 The market cycle |
| **Part 3** · Exposure management | 3.1 Accumulation and aggregates · 3.2 Catastrophe models and what their outputs mean · 3.3 Disaster scenarios and limits across a panel |
| **Part 4** · Reinsurance and the portfolio | 4.1 Reinsurance: how carriers protect themselves · 4.2 Reading and steering the portfolio |
| **Part 5** · Claims and reserving | 5.1 Claims under delegated authority · 5.2 Reserving: estimating what claims will cost · 5.3 Underwriting, accident and calendar years |
| **Part 6** · Appetite and capital | 6.1 Risk appetite and limits · 6.2 Capital: how much a carrier needs · 6.3 Return on capital and the cost of your book · 6.4 Capacity providers and what they want |
| **Part 7** · Planning and performance | 7.1 Building the plan · 7.2 Reading the numbers · 7.3 The economics of a binder · 7.4 Monitoring against plan |
| **Part 8** · Governance and the carriers | 8.1 Running a panel of carriers · 8.2 Governance of delegated authority · 8.3 Regulation and the MGA · 8.4 Sanctions, data and financial crime · 8.5 Renewing capacity, and running off |

In total: 30 chapters (about seven hours), 129 questions, 121 interactive models with 75 challenges, 75 scenario checks with model answers, 86 questions to ask by team, and 28 dated real cases.

**Reference shelf.** Background the main path does not need, kept for when a meeting does: 12 short topics on contract law and wordings, consumers and complaints, how a slip is placed, brokers and agency, distribution, the market’s institutions and traditional divisions, reinsurance and solvency calculations, and statistics.

**Tools for the day job.** *Before a meeting*: 8 team cards and 15 class cards, each with the team’s or class’s numbers, what to ask and the red flags. A question bank of every question in the course, by team. 34 measures (KPIs) with formula, meaning and what to watch. A daily review. A searchable glossary of 169 terms.

## How a chapter works

Every chapter has the same shape:

1. **In one minute.** The main points first, and what you should be able to do by the end.
2. **The steps.** Each makes one point, with a picture. Most either **ask first** (you commit to an answer before the explanation; a wrong option says why *that* answer is wrong) or **let you move something** (a slider or switch wired to the picture, usually with a challenge to find something, ticked when you get there).
3. **In the numbers.** Where the chapter shows up in the figures you work with, and who else it touches.
4. **Questions to ask.** Pick who you are meeting. Each question says what a good answer sounds like, and what to ask next if you do not get one.
5. **Red flags**, and **a real case**: a dated, sourced event.
6. **Check yourself.** Two or three scenarios from an MGA finance seat: think it through, compare with a model answer, and say how you did.
7. **Take it to work.** What to find out about how your MGA does it, and one way to use the idea on your own book.

Questions and scenarios you answer come back in the **daily review** after one, two, four and eight days, and at longer intervals while you keep getting them right; a miss sends one back to the start. Progress is saved on your device, and the contents page shows where you stopped.

## Designed for the iPhone Duo

Unfolded, the app opens like a book. The picture sits on the left page; the text, question and controls sit on the right, with Back and Next at your thumb. The gap between the pages lies on the fold, so nothing is printed on the crease. Folded, and on other phones, the picture stays pinned at the top while the text scrolls beneath it. Folding or unfolding keeps your place. Swipe left or right to change step.

The app uses the iPhone’s own fonts, follows light and dark mode, and loads nothing from the network after the first visit.

## Put it on your iPhone

The app is plain static files, so any static host works. With GitHub Pages:

1. In the repository on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick the branch and `/ (root)`, and save.
3. After a minute, open the Pages URL in **Safari** on your iPhone.
4. Tap **Share → Add to Home Screen**.

## Run it locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Project layout

| Path | What it is |
| --- | --- |
| `index.html` | App shell, iOS home-screen metadata, and the scripts in load order |
| `css/app.css` | All styles, with light and dark themes |
| `js/kit.js` | Picture builders the chapters share: bars, columns, line plots, waterfalls, flow diagrams, tables, stat tiles |
| `js/chapters/` | The step library: the original 29 chapters (`c01.js`…`c29.js`) and the two Start here chapters (`g01.js`, `g02.js`) |
| `js/extra.js` | Scenario checks written for the library chapters |
| `js/course.js` | The composer: builds each course chapter from library steps and new ones, and adds the shared opening and closing |
| `js/course/start.js`, `p1.js` … `p8.js`, `shelf.js` | The course: one file per part, declaring its chapters |
| `js/ref/` | Team cards, class cards and measures |
| `js/glossary.js` | Glossary entries |
| `js/app.js` | Routing, saved progress, the step player, daily review, reference cards and the glossary |
| `sw.js` | Service worker for offline use |
| `manifest.webmanifest`, `icons/` | Install metadata and icons |
| `scripts/build-artifact.mjs` | Inlines everything into one HTML file |
| `docs/restructure.md` | Why the course is arranged by team, and how it was built |

### Editing content

**A course chapter** is declared in its part file with `SL.chapter({...})`: an `id` (it keys saved progress, so keep it stable), `part`, `num`, `teams`, `title`, `blurb`, a one-paragraph `lead`, four `gist` points and four `aims` for the opening, starting values for its controls in `init`, and `steps`. The closing screens come from `numbers` and `links` (In the numbers), `qs` (Questions to ask: team `t`, question `q`, a `good` answer and what to ask `next`), `flags` and an `example` (`when`, `title`, `text`, `src`), `checks`, and `local` and `work` (Take it to work). Reading time is worked out from the steps.

**Steps** are either borrowed from the library or written in place:

- `use("risk", "Peril and hazard")` borrows one library step by its heading; a third argument replaces fields, such as `{ h: "New heading" }` or `{ say: "..." }`, and keeps any saved answer. `all("risk")` borrows a whole library chapter.
- A new step has a heading `h`, text `say`, and a `scene` function that returns the picture for the current values. It may add an `ask` (question `q`, `opts`, the index `a` of the right answer, and `why`; an option can be `[text, why it is wrong]`), `ctl` (a slider `{k, label, min, max, step, fmt}` or options `{k, label, opts}`), a `goal` (a challenge with a `test` on the values, and text for before and after), and `live`, a sentence that changes with the controls. Text can use `**bold**` and `*italic*`, and a blank line starts a new paragraph.
- `chk("mga", 1)` borrows a library scenario check; `K(who, situation, question, model answer, numbers)` writes a new one.

**Reference shelf** topics use the same call in `shelf.js`, with a `group`, a `lead` and three `gist` points, and usually no closing screens. Answers there are not added to the daily review.

When you change any app file, bump `VERSION` in `sw.js` so installed copies pick up the update. If you add a script, add it to both `index.html` and the `SHELL` list in `sw.js`.

## A note on accuracy

The market practice and law follow the Chartered Insurance Institute’s London Market study texts and the primary sources named in each real case; the words, examples and numbers are The Slip’s own. Law, regulation and market conditions change, and the class cards’ market notes are dated. The Slip is a learning aid, not legal, actuarial or professional advice.
