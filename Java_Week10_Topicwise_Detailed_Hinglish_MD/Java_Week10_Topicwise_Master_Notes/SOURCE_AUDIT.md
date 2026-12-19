# Week 10 — Source Audit, Original Coverage and Accuracy Notes

## Source inspected

- Uploaded document: `Java_week_10_QP(1).pdf` — 9 pages, each has one indexed question with complete visible Java code and options.
- All nine source questions have been manually transcribed into **standalone Markdown text** with code blocks and full A–D/E options. No embedded page images, no HTML files, no image paths.
- The PDF contains **nine distinct paper entries** but only **three broad algorithms**, repeated with changes of class names, numbers or sequences.

## Verified source index

| Source page | Year / paper | Question | Original correct answer shown | Included in |
|---|---|---|---|---|
| 1 | 2023 Apr30 ET | S05 Q6 MCQ | E | Topic02 |
| 2 | 2023 Dec24 ET | S07 Q4 MCQ | D | Topic03 |
| 3 | 2024 Apr28 ET | S11 Q20 MSQ | C,D | Topic04 |
| 4 | 2024 Sep01 ET | S19 Q24 MSQ | C,D | Topic04 |
| 5 | 2024 Dec22 ET | S14 Q2 MCQ | E | Topic03 |
| 6 | 2025 Apr13 ET | S20 Q2 MCQ | B | Topic06 |
| 7 | 2025 Aug31 ET | S21 Q23 MSQ | C,D | Topic05 |
| 8 | 2026 May06 ET | S29 Q15 MCQ | B | Topic06 |
| 9 | 2026 Sep13 ET | S30 Q22 MSQ | C,D | Topic05 |

## Important interpretation and source limitations

1. **Introductory race questions:** These questions use common interleaving-style reasoning to illustrate possible prints. Real Java Memory Model behaviour with plain unsynchronized fields is not fully captured by assuming perfect sequential consistency. Notes do not claim deterministic real-world outcomes where none are guaranteed.
2. **`count++` range answer B:** The source marks `[1000,2000]` as the intended range for 2 workers × 1000 unsynchronized increments with `join`. The notes explain this as the *source's exam model*, not as a theorem that the output must sample every number in that range across runtimes.
3. **Stop-flag questions:** `stopRequested` / `stopFlag` are **not volatile** and not monitor protected. Their updates have no relevant happens-before with worker reads; reliable termination is not guaranteed. Source answers C,D reflect potential prefixes and no-output outcome, but a real program may keep printing indefinitely. We explicitly teach correct cancellation approaches.
4. **No source question on test-and-set/monitors:** Despite being in requested syllabus, there is no directly matching original PYQ in this 9-page PDF. Notes provide original, clearly labelled teaching examples and questions instead of inventing PYQs.
5. **No hidden questions:** No page is missing or incomplete in this specific file; all nine are covered.
6. **Answered after explanation:** Each original PYQ's correct letter appears only **after** question analysis and wrong-option reasoning within its topic. The separate index and audit intentionally include a summary answer-key table for fast navigation.

## Clean Markdown validation targets

- All files should have proper H1/H2 headings.
- All fences closed; readable Java code blocks.
- No local images or relative screenshot dependencies.
- ZIP contains index, 10 topic files, audit, and combined Markdown.
- Runnable source PYQ code should compile separately; do not rely on any single observed race output as proof of possibility/impossibility.
