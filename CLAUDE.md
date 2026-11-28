# Show Your Work — project brief

Read this first. It's the handoff from the chat where the page was researched and built.

## Intent

Erik's American host father (from his 2011–2012 high school exchange year) is a math teacher and former dean in the Illinois school system. He was debating colleagues about math assessment: much US testing is multiple choice and rewards recognising answers, while Swedish math tests are problem-based and require students to show their work, with very little multiple choice at higher levels. He asked for background research and, above all, **real examples from Swedish tests** (nationella proven).

The goal is a shareable website that:
- lets a US teacher **try the same task in both formats** (pick an answer vs. write a full solution) and see what each format can and can't reveal
- is **backed by sources** throughout, so it holds up when passed around a math department
- is **fair to both sides**: not a hit piece on multiple choice. Sweden's format has real weaknesses (marking reliability, falling PISA results) and the page says so
- helps him **facilitate further discussion** (discussion questions for the department)

Audience: US math teachers and administrators, middle/high school level. Language: English.

## Current state

- `index.html`: a complete single-file static page, no build step. Fonts come from Google Fonts.
- Deployment plan: GitHub repo `erikjsun/show-your-work` → Vercel import on Erik's **personal** Vercel account, Framework Preset "Other", no build command.
- An earlier version was also published as a private Claude artifact.

## Page structure

1. Hero: title, one-line framing, section nav
2. **Try a task**: three tabs, each a real task from Sweden's 2019 year-9 national test, Delprov D, shown as an Illinois-style bubble sheet (left) and Swedish squared paper with a solution box (right)
3. What's actually on each test: composition bars for ACT, SAT, IAR, plus the four parts of the Swedish test
4. How the two systems grade: comparison table
5. International scores: PISA 2025, PISA 2022, TIMSS 2023 as HTML bars, with averages as tick lines
6. Honest trade-offs: the case for each format
7. Questions for the department
8. Sources

## Facts used (verified during research, Nov 2026)

**Sweden, year 9 national test in math (PRIM-gruppen, Stockholm University, for Skolverket)**
- Four parts: A oral (groups of 3–4, about 30 min); B short answer, no calculator or formula sheet, only answers scored; C one longer investigative problem-solving task, calculator allowed; D full written solutions, 100 min, calculator allowed.
- Every task carries E/C/A points, e.g. (1/1/1). Scoring is positive (points for what's shown, partial credit). Five abilities: problem solving, concepts, procedures, reasoning, communication.
- 2025: 89 points max. Thresholds E≥22, D≥36, C≥50, B≥62, A≥74. Sample grade distribution F 16%, E 30%, D 21%, C 13%, B 11%, A 9%. The 2025 report mentions no multiple-choice tasks. It calls 2025 "the last fully analog national test", but the government then postponed digital tests (Feb 2026), so tests stay on paper for now.
- Most parts are secret for about 6 years, then the full test plus marking guides are released (2013–2019 available, plus older ones).
- Marked by the students' own teachers. Skolinspektionen's re-marking of 2019 tests: original markers more generous in 35% of cases and stricter in 21% (on the parts chosen as highest risk of disagreement). Earlier rounds found much smaller deviations on short-answer parts.

**The three tasks (2019 Delprov D, paraphrased; numbers are from the test)**
- Task 26 water park (1/1/1): 2 adults + 3 teens pay 1,025 kr; teens get 30% off; adult ticket = 250 kr.
- Task 32 bottles (0/2/2): large 15 kr, small 9 kr, 93 bottles for 1,065 kr → 38 large.
- Task 31 probability (0/0/2): P(win twice) = 0.04 → P(win, then lose) = 0.16.
- **Not official:** the multiple-choice versions and their distractors were written for the page. The point-by-point E/C/A notes are a simplified guide in the test's style, *not* the official marking guide (Bedömningsanvisningar 2, 2019, which wasn't opened during research). The page says this explicitly; keep it that way.

**Illinois / US**
- IAR (Illinois Assessment of Readiness), grades 3–8: grades 4–8 math = 31 items / 52 points. Type I (concepts/skills, 1–2 pts) = 30 pts (≈58%); Type II reasoning (3–4 pts) = 10 pts; Type III modeling (3–6 pts) = 12 pts. Type I mixes MC, multi-select, fill-in, tech-enhanced. Constructed responses are human-scored. ISBE: a correct answer without work "will not receive the top score point". Online in TestNav, three 60-min sections. Scale 650–850; cut scores reset from 2025–26.
- High school: Illinois switched from SAT to **ACT** for grade 11 starting spring 2025. Enhanced ACT math: 45 questions, 50 min, all multiple choice, 4 options (down from 5).
- SAT (Illinois' grade 11 test 2017–2024): digital SAT math 44 questions, ≈75% MC, ≈25% student-produced (typed) response.

**International scores**
- PISA 2025 (released 8 Sept 2026) math: Sweden 464 (−18 vs 2022, record low), US 463, OECD average 463. About 34% of Swedish 15-year-olds below Level 2, US about 35%. Sampling flags: Sweden's exclusions 7.4% exceeded tolerance but data judged fit; US missed exclusions, response-rate and school-participation targets.
- PISA 2022 math: Sweden 482, US 465, OECD 472.
- TIMSS 2023 grade 8 math: Sweden 517, US 488, EU/OECD participants' average 506.
- Rodriguez (2003) meta-analysis, 67 studies: MC and open-ended items with the same stem correlate near 1.0 (disattenuated); still above .90 when the items aren't stem-equivalent but tap the same content.

All source links are in the page's Sources section.

## Principles to keep

- Every number needs a source; be explicit about what's official and what's illustrative.
- Balance: show the strongest case for both formats. No causal claims linking test format to PISA/TIMSS results.
- Don't reproduce copyrighted ACT/SAT/IAR items; link to official practice items instead. Swedish tasks stay paraphrased, with links to the original PDFs.

## Design notes

- Idea: two answer sheets on one desk, the US bubble form (red ink) and Swedish squared exam paper (blue grid).
- Colours: white ground, graphite ink #1d2125, bubble red #c8423a, grid blue #2a64c4; dark-mode variants via `light-dark()`. Chart palette validated for colour-blind separation (Sweden blue vs US red; averages are tick lines, not a third colour).
- Type: Literata (headings/body), Atkinson Hyperlegible (UI/labels), Kalam (handwritten solutions only).
- Tested at 1280px and 390px, light and dark, with no horizontal overflow.

## Ideas for next steps

- Add more released tasks (e.g. 2018 Delprov C: prove a relationship for arithmetic sequences, an A-level reasoning example) and a task from Delprov B to show the short-answer part
- Pull the official 2019 marking guide and replace the illustrative scoring with the real one, including scored student solutions
- Embed or link a released IAR Type II/III item for a fairer US example of written reasoning
- Open Graph image and meta description, so links look good when shared
- Custom domain on Vercel
