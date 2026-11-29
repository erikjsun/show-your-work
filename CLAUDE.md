# Show Your Work — project brief

Read this first. It's the handoff for the page: what it's for, what's verified, and what to keep true.

## Intent

Erik's American host father (from his 2011–2012 high school exchange year) is a math teacher and former dean in the Illinois school system. He was debating colleagues about math assessment: much US testing is multiple choice and rewards recognising answers, while Swedish math tests are problem-based and require students to show their work. He asked for background research and, above all, **real examples from Swedish tests** (nationella proven).

The goal is a shareable website that:
- lets a US teacher **try the same real task in both formats** and **mark real students' work** against the official Swedish marking guide
- is **backed by sources** throughout, so it holds up when passed around a math department
- is **fair to both sides**: not a hit piece on multiple choice
- helps him **facilitate discussion** (questions for the department, reading list)

Audience: US math teachers and administrators, middle/high school. Language: English.

## Current state

- `index.html`: single static file, no build step, fonts from Google Fonts. `og.png`: share image. `img/`: cleaned scans of real NAEP student responses (public domain).
- Live at https://show-your-work-pearl.vercel.app/ (Vercel, Erik's personal account, Framework Preset "Other"). Vercel deploys from the repo's default branch.
- **The page's argument:** the debate isn't bubbles vs. writing. One problem can be scored three ways, and they pay for different things: a bubble sheet pays for the answer, the US written-response rubric (NAEP) pays for a complete process, Sweden's guide holds its A-points for an efficient, well-communicated method.
- **Middle school / High school toggle** (sticky top bar; `?level=hs`, remembered in localStorage). Each level is built on a Sweden/US **twin pair**: the same math, asked on both national tests.
  - Middle school: Sweden year 9, 2019, task 32 (bottles) ⇄ NAEP 2003 grade 8, question 2003-8M7 #19 (letters and postcards). Extra Swedish tasks: 26 (water park), 30b (Antarctica).
  - High school: Sweden Math 1c, spring 2017, task 27c (doubling in 14 years) ⇄ NAEP 2009 grade 12, question 2009-12M7 #3 (doubling in 11 years). Extra Swedish tasks: 22 (prizes), 23 (opinion poll).

## Page structure

Sections are headed like parts of a test booklet ("Part 1 … Time … Aids").

- Hero "Same answer. Different score." Level-aware exhibit: real student work, bubble sheet vs squared paper, two stamps.
- Part 1, Two countries, one problem (dark "desk" band): the twin tasks side by side with real national results.
- Part 2, Mark the work (desk band): task picker; for twins a switch between "Swedish students · Swedish guide" and "American students · NAEP rubric" (real scans). Bubble version + "On the real test" facts; rubric beside a swipeable card carousel; tally.
- Part 3, What each system pays for: matrix of kinds of answer × bubble / NAEP / Sweden. **Every cell cites an official rubric line or an officially scored response.** Two findings + an aside. This is the heart of the page.
- Part 4, From points to grades: interactive grade machine using the real limits (2019 year 9; 1c 2017), real 2019 grade distribution.
- Part 2 also has: a banner + "read the whole booklet" links that open a side panel (`<dialog class="peek">`) with every page of the official English Part D (`tests/*.webp`, PDFs in `tests/`, © Skolverket, re-hosted because the English versions are only in ZIPs); "Check it yourself" links to the Swedish PDF page and marking-guide pages for every task (NAEP: Questions Tool + question ID); a squared-paper panel with real E-, C- and A-level answers per task (`tiers` in the data; gaps say so or use our labelled worked solution).
- Part 5, The two tests side by side (IAR or ACT vs the Swedish test) + "Why Sweden nearly moved toward bubbles, and why it stopped" (plan + timeline, government sources, SOU 2025:18).
- Part 6, Trade-offs by criterion (validity, reliability, cost, coverage, washback), each with citations; PISA/TIMSS dot plot; "Where the gap is" (TIMSS benchmark bands, US/Sweden/Finland); Finland spotlight; reference list.
- Layout rule: US / bubble on the left, Sweden / written work on the right, everywhere.
- Part 7, Use it with your department: 30-minute agenda, printable handout (current task; twin appendix), five questions, an E/C/A tier summary (ours, labelled as such).
- Sources and method.

## Where the task material comes from (all downloaded and read, Nov 2026)

PRIM-gruppen (Stockholm University) moved its files in 2025–26; old `polopoly_fs` links are dead. Current pages:
- Year 9: https://www.su.se/enheter/prim-gruppen/nationella-prov/arskurs-9 — 2019 English ZIP, 2019 Part D (Swedish), **2019 Bedömningsanvisningar 2** (criteria pp. 11–12; scored student solutions pp. 31–39; 2019: 90 points, E≥21 … A≥75).
- Math 1 (upper secondary): https://www.su.se/enheter/prim-gruppen/nationella-prov/niva-1-kurs-1 — "Ma 1c VT 2017 (Hela materialet inklusive engelsk version).zip" has the English test and Bedömningsanvisningar 2 (criteria pp. 13–14; student solutions pp. 28–31). 1c 2017: parts A oral (~25–30 min/group), B 60 min no digital tools, C 60 min one large task, D 120 min; 87 points, E≥19, A≥66.
- Task wording on the page is **verbatim from the official English translations**. Criteria, comments and student work are **our translations** of the Swedish guides; handwriting retyped, decimal commas → points, mistakes kept (one student's "23.9" is marked [sic]).
- **Multiple-choice options**: options marked "real student answer" are answers students actually gave in the guide (e.g. all four wrong options on 30b). Others are ours and labelled "Distractor we wrote". Keep this labelling.

## Facts used (verified Nov 2026)

**Sweden**
- 2026 year-9 test (PRIM Report 2026:1): four written parts, no oral. A answers only, 40 min, no calculator; B full solutions, 80 min; C answers only, 40 min; D full solutions, 80 min. 82 points; E≥21, D≥34, C≥48, B≥58, A≥68. Sample: F 22%, E 26%, D 22%, C 12%, B 9%, A 8%. The planned digital version would have had "a larger share" of multiple-choice/short-answer tasks; the government cancelled digital tests in December 2025 and the test ran on paper.
- Marking: students' own teachers using the official guide. **Skolinspektionen's 2019 re-marking (35% more generous / 21% stricter) covered Swedish, English and science, NOT math.** The page says so. Its 2012 report included math and says math has "firmer frames for right and wrong", with fewer deviations than essay subjects.

- 2019 year-9 results report (PRIM, "Nationella provet i matematik i årskurs 9, 2019"): national sample n = 2,295. Solution proportions (average share of points): task 26 = 0.27, 30b = 0.24, 31 = 0.19, 32 = 0.18 (lowest in Part D). Grades: F 17.4%, E 33.6%, D 21.0%, C 13.5%, B 9.5%, A 5.1%. 57% had the same preliminary final grade as test grade, 37% a higher final grade. Students with 67 points got a C for lack of 5 A-points. Teacher survey: 86–94% found the marking guides a support; 98% said the test assessed what was taught; quote about wanting the test "1–2 weeks earlier" to co-mark. 2019 test: 90 points = 37 E + 34 C + 19 A; parts A 15, B 23, C 14, D 38 points; Part D = tasks 22–32, 100 min.
- 2019 grade limits: E ≥21; D ≥37 with ≥10 at C-level or above; C ≥51 with ≥19 at C or above; B ≥64 with ≥5 A; A ≥75 with ≥10 A. 1c 2017: 87 points = 26 E + 37 C + 24 A; E ≥19; D ≥32 (≥12 C+); C ≥43 (≥22 C+); B ≥55 (≥7 A); A ≥66 (≥13 A).
- No national item statistics exist for Math 1c spring 2017 (PRIM's report that term covers 1a and 1b only). The page says so.

**NAEP (public domain; read from the NAEP Questions Tool, https://www.nationsreportcard.gov/nqt/, Nov 2026)**
- 2003-8M7 #19 (M092001), grade 8, extended constructed response. Rubric levels Extended / Satisfactory / Partial / Minimal / Incorrect; "Correct response of 8 but shows no work or incomplete work" = Partial. National: Extended 11%, Satisfactory 4%, Partial 7%, Minimal 20%, Incorrect 41%, Omitted 13%, Off task 4%. Five sample responses with levels; the full-credit sample is guess-and-check, the algebra sample is Satisfactory.
- 2009-12M7 #3 (M1899E1), grade 12, short constructed response (answers only; "Solution (not required in response)"; accepts 6%–7%). Correct 9%, Partial 1 (a only) 46%, Partial 2 (b only) 1%, Incorrect 34%, Omitted 8%, Off task 2%. Sample comments are quoted verbatim.
- NAEP asks for this acknowledgment when items are published: "SOURCE: U.S. Department of Education, Institute of Education Sciences, National Center for Education Statistics, National Assessment of Educational Progress (NAEP), [year] Mathematics Assessment." It's in the Sources section.
- The tool's API can't be scripted from a cloud session (blocked); browse it with Playwright like a visitor instead.

**Illinois / US**
- IAR grade 8 (Tech Report 2024–25): 31 items, 52 points. Type I 25 items = 30 pts; Type II 3 items = 10 pts; Type III 3 items = 12 pts. Blueprint: reasoning 19%, modeling 23%. Three 60-min sections, section 1 non-calculator. Human + automated scoring of constructed responses. ISBE: "The correct answer, with no work shown or explanation provided, will not receive the top score point."
- ACT: Illinois' grade 11 state test from 2024–25 (ISBE HS Assessment page). Enhanced ACT math: 45 questions, 50 min, 4 options (down from 5); ACT says the enhanced version reached state/district testing in spring 2026.
- SAT (Illinois 2017–2024): ≈25% student-produced responses.

**Spread (verified)**: TIMSS 2023 grade 8 benchmarks (Advanced/High/Intermediate/Low): Sweden 9/36/69/91, US 8/26/55/82, Finland 7/29/64/90, int'l median 7/28/55/81; SD Sweden 82, US 94, Finland 82 (Exhibits 1.2.1, 1.2.4). PISA 2025: US 65% at Level 2+, 8% top performers (OECD 8%) per the OECD US country note PDF; Sweden 34% below Level 2 (Skolverket press release). Sweden's PISA top-performer share NOT verified (OECD pages block scripts). Finland PISA 2025 math 469 (Finnish ministry/JYU release: Sweden "at the same level"; gaps widened). Finland: sample-based national evaluations (5–10% of age group) in basic education, matriculation exam marked by teacher then the Board (Eurydice).

**Digitisation story (verified)**: assignment change U2026/00283 (20 Feb 2026: paper "until further notice"; earlier assignment to make as much as possible machine-scored, from 2017); press releases 4 Apr 2025 (platform flaws, 82 MSEK) and 28 Nov 2025 (postponement); SVT 7 Nov 2025 (practice test failures, close to 700 MSEK, not 800); SOU 2025:18 ("the only possible common yardstick … marked centrally").

**International**: PISA 2025 math Sweden 464, US 463, OECD 463; PISA 2022 Sweden 482, US 465, OECD 472; TIMSS 2023 grade 8 Sweden 517, US 488, EU/OECD 506. About 34% (SE) / 35% (US) below Level 2.

**Literature** (each checked via DOI/Crossref/ERIC): Rodriguez 2003 (**56 correlations from 29 studies**, not "67 studies"); Bridgeman 1992; Katz, Bennett & Berger 2000; Hancock 1994; Lind Pantzare 2015 (open access); Boesen, Lithner & Palm 2010; Au 2007; Roediger & Marsh 2005.

## Principles to keep

- Every number needs a source; be explicit about what's official, translated, or written by us.
- Balance: show the strongest case for both formats. No causal claims linking test format to PISA/TIMSS results.
- Don't reproduce copyrighted ACT/SAT/IAR items; link to official practice items.

## Design notes

- Idea: a marker's desk. Three inks: red = bubble sheet, violet = US written-response rubric (NAEP), blue = Sweden's guide. Amber only for A-level chips, the oral part and handwritten margin notes.
- Parts 1–2 sit on a dark "desk" band with paper cards on it (`.desk` re-points the colour tokens; `.pp` restores them inside a paper). Other sections are a warm paper ground.
- Type: Literata (reading + display), Schibsted Grotesk (UI and numbers), Kalam (handwriting only). Swedish student work is retyped in Kalam, as the Swedish guide itself prints it retyped; fractions are stacked with `{{a//b}}` in the data. American student work is shown as the real scans.
- Voice: plain, specific, no cute headings, no bold-lead bullet lists. Say what's official, what's translated and what's ours. Two rounds of feedback from Erik (Nov 2026): first "too generic, feels like AI slop", then this rebuild. Don't add sections; deepen or cut.
- Tested at 1280px and 390px, light and dark: no horizontal overflow, no console errors, all images load. Reduced motion respected.

## Ideas for next steps

- More tasks per level (e.g. 2019 task 28 mean/median/mode puzzle; 1c 2017 task 21, judging three proofs of the exterior angle theorem — needs the figures)
- A Part B (answer-only) example to show Sweden's short-answer side too
- A released IAR Type II/III rubric (structure only) next to the NAEP one, since IAR is what Illinois students sit
- Marking time and cost in Sweden: no trustworthy source found yet
- A byline or short "why this exists" note from Erik, if he wants one
- Custom domain on Vercel
