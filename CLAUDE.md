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

1. Hero: real student solution (2019 task 32, student 3) stamped "bubble sheet 1/1" vs "Swedish guide 0/1/0"
2. Try a task: task text quoted from the official English translation → bubble sheet (left) + squared paper with the official criteria as a self-marking checklist (right) → "Mark real students' work" cards (guess E/C/A points, reveal official mark + comment + what a bubble sheet would record) → scoreboard per task
3. What's on each test (level-specific) + "plot twist" box on Sweden's 2026 digital plans
4. Grading table (level-specific Illinois column)
5. PISA/TIMSS bars
6. Trade-offs
7. Questions for the department (copy button)
8. Research: 8 verified studies
9. Sources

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

- Two answer sheets on one desk: US bubble form (red) and Swedish squared paper (blue). Official marks appear as blue stamps.
- Colours via `light-dark()` tokens; amber only for the oral part and the "plot twist" box.
- Type: Literata (reading), Atkinson Hyperlegible (UI), Kalam (handwriting only).
- Tested at 1280px and 390px, light and dark, no horizontal overflow, no console errors. Reduced motion respected.

## Ideas for next steps

- More tasks per level (e.g. 2019 task 28 mean/median/mode puzzle; 1c 2017 task 21, judging three proofs of the exterior angle theorem — needs the figures)
- A Part B (answer-only) example to show Sweden's short-answer side too
- A released NAEP item (public domain) as a US constructed-response example
- Custom domain on Vercel
