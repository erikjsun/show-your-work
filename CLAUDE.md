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

- `index.html`: single static file, no build step, fonts from Google Fonts. `og.png`: 1200×630 share image.
- Live at https://show-your-work-pearl.vercel.app/ (Vercel, Erik's personal account, Framework Preset "Other"). Vercel deploys from the repo's default branch.
- **Middle school / High school toggle** (sticky top bar; `?level=hs` in the URL, remembered in localStorage). It swaps the tasks, the test comparison and parts of the grading table.
  - Middle school: Sweden year-9 national test 2019, Part D (tasks 26, 30b, 32) vs Illinois IAR grade 8.
  - High school: Sweden Mathematics 1c national test, spring 2017, Part D (tasks 22, 23, 27c) vs the ACT (Illinois grade 11).

## Page structure

1. Hero "Same answer. Different score." — level-aware desk exhibit: condensed task line, bubble sheet + the same student's squared paper, two stamps. MS: 2019 task 32 student 3 (bubble full marks vs 1 of 4). HS: 1c 2017 task 27c student 2 (bubble wrong vs 1 of 2).
2. Try it: E/C/A explainer → task picker → task card (verbatim English) → A. bubble sheet + squared paper (optional textarea, "Show a full-marks solution") → B. mark real students: rubric (sticky on desktop, collapsible on mobile) + swipeable card carousel, "Reveal all" → C. verdict: split-screen bubble vs Swedish guide counts, rows fill in as cards are revealed, plus the visitor's agreement with the official marker
3. Tale of the tape (level-specific head-to-head table, replaces the old formats section and grading table) + "plot twist" box
4. Scores as one dot plot (PISA 2025, TIMSS 2023; PISA 2022 in the note)
5. Trade-offs ("best case for each", level-neutral)
6. Department: 6 questions, "Print the current task as a handout" (task, criteria, student work; official marks on page 2), copy button
7. Research: 3 featured quotes + 5 more in a collapsible list
8. Sources (collapsible) + fine print

## Where the task material comes from (all downloaded and read, Nov 2026)

PRIM-gruppen (Stockholm University) moved its files in 2025–26; old `polopoly_fs` links are dead. Current pages:
- Year 9: https://www.su.se/enheter/prim-gruppen/nationella-prov/arskurs-9 — 2019 English ZIP, 2019 Part D (Swedish), **2019 Bedömningsanvisningar 2** (criteria pp. 10–11; scored student solutions pp. 31–39; 2019: 90 points, E≥21 … A≥75).
- Math 1 (upper secondary): https://www.su.se/enheter/prim-gruppen/nationella-prov/niva-1-kurs-1 — "Ma 1c VT 2017 (Hela materialet inklusive engelsk version).zip" has the English test and Bedömningsanvisningar 2 (criteria pp. 13–14; student solutions pp. 28–31). 1c 2017: parts A oral (~25–30 min/group), B 60 min no digital tools, C 60 min one large task, D 120 min; 87 points, E≥19, A≥66.
- Task wording on the page is **verbatim from the official English translations**. Criteria, comments and student work are **our translations** of the Swedish guides; handwriting retyped, decimal commas → points, mistakes kept (one student's "23.9" is marked [sic]).
- **Multiple-choice options**: options marked "real student answer" are answers students actually gave in the guide (e.g. all four wrong options on 30b). Others are ours and labelled "Distractor we wrote". Keep this labelling.

## Facts used (verified Nov 2026)

**Sweden**
- 2026 year-9 test (PRIM Report 2026:1): four written parts, no oral. A answers only, 40 min, no calculator; B full solutions, 80 min; C answers only, 40 min; D full solutions, 80 min. 82 points; E≥21, D≥34, C≥48, B≥58, A≥68. Sample: F 22%, E 26%, D 22%, C 12%, B 9%, A 8%. The planned digital version would have had "a larger share" of multiple-choice/short-answer tasks; the government cancelled digital tests in December 2025 and the test ran on paper.
- Marking: students' own teachers using the official guide. **Skolinspektionen's 2019 re-marking (35% more generous / 21% stricter) covered Swedish, English and science, NOT math.** The page says so. Its 2012 report included math and says math has "firmer frames for right and wrong", with fewer deviations than essay subjects.

**Illinois / US**
- IAR grade 8 (Tech Report 2024–25): 31 items, 52 points. Type I 25 items = 30 pts; Type II 3 items = 10 pts; Type III 3 items = 12 pts. Blueprint: reasoning 19%, modeling 23%. Three 60-min sections, section 1 non-calculator. Human + automated scoring of constructed responses. ISBE: "The correct answer, with no work shown or explanation provided, will not receive the top score point."
- ACT: Illinois' grade 11 state test from 2024–25 (ISBE HS Assessment page). Enhanced ACT math: 45 questions, 50 min, 4 options (down from 5); ACT says the enhanced version reached state/district testing in spring 2026.
- SAT (Illinois 2017–2024): ≈25% student-produced responses.

**International**: PISA 2025 math Sweden 464, US 463, OECD 463; PISA 2022 Sweden 482, US 465, OECD 472; TIMSS 2023 grade 8 Sweden 517, US 488, EU/OECD 506. About 34% (SE) / 35% (US) below Level 2.

**Literature** (each checked via DOI/Crossref/ERIC): Rodriguez 2003 (**56 correlations from 29 studies**, not "67 studies"); Bridgeman 1992; Katz, Bennett & Berger 2000; Hancock 1994; Lind Pantzare 2015 (open access); Boesen, Lithner & Palm 2010; Au 2007; Roediger & Marsh 2005.

## Principles to keep

- Every number needs a source; be explicit about what's official, translated, or written by us.
- Balance: show the strongest case for both formats. No causal claims linking test format to PISA/TIMSS results.
- Don't reproduce copyrighted ACT/SAT/IAR items; link to official practice items.

## Design notes

- Two answer sheets on one desk: US bubble form (red, dashed top strip) and Swedish squared paper (blue grid). The motif carries through: bubble-shaped section numbers and list markers, a row of bubbles as section divider, stamps for official marks, split red/blue panels for the verdict and trade-offs.
- Colours via `light-dark()` tokens; amber only for the oral part and the "plot twist" box.
- Type: Literata (reading + display), Schibsted Grotesk (UI and numbers; Atkinson Hyperlegible was dropped because its slashed zeros made prose look like code), Kalam (handwriting only).
- An outside review (Nov 2026) drove the redesign: lead with the verdict, explain E/C/A, keep the rubric next to the cards, cut repetition, mobile carousel. Keep the page lean; prefer collapsing over adding.
- Tested at 1280px and 390px, light and dark, no horizontal overflow, no console errors. Reduced motion respected.

## Ideas for next steps

- More tasks per level (e.g. 2019 task 28 mean/median/mode puzzle; 1c 2017 task 21, judging three proofs of the exterior angle theorem — needs the figures)
- A Part B (answer-only) example to show Sweden's short-answer side too
- A released NAEP item (public domain) as a US constructed-response example
- Custom domain on Vercel
