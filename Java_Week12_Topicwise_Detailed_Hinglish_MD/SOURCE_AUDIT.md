# Source Audit — Week 12 PDF

## What was inspected

Original uploaded file `Java_week_12_QP.pdf`, 28 PDF pages; 17 numbered PYQs. Each question includes original code, options (sometimes continued on next page), source answer, and often GUI screenshots. All question content in the notes is **text-only reconstruction**; illustrations are described in words. The source PDF remains the authority for exact formatting.

## Important transparency

- The typed questions preserve source code structure and complete option choices. Some whitespace, brace styling, and source comments have been normalized to readable Markdown. Where source intentionally uses `// CODE BLOCK` or `// ... created` placeholders, they stay identified as placeholders, not runnable code.
- Several source files lack complete component setup (e.g., panel `add` steps represented by comments). For running independently, add the setup, imports and separate public class files as required; don't assume a question fragment is a ready project.
- Source Q16 **material mismatch**: PDF page 25 says `pnlLbl` contains From and `pnlTxt` contains To, while target picture shows To above From. Option C is source-marked, but code would put From at top. **Option A matches visual**, so source answer and visual requirements conflict. Notes explicitly preserve both interpretations and do not silently invent a correction.
- Source Q02 answer A can produce overwriting if checkbox remains selected and button clicked again. It is valid for the depicted interactions but a robust handler should differentiate event sources.
- GUI screenshots replaced with text descriptions so Markdown does not depend on image rendering.
- Java Swing source questions are desktop GUI programs: do not expect runnable GUI on a headless server.

## Page-to-question map

- Q01: PDF p. 1–2 — 2022 Aug07 ET — S01 Q18 — MSQ; key **A, C**.
- Q02: PDF p. 3–4 — 2022 Dec11 ET — S02 Q8 — MCQ; key **A**.
- Q03: PDF p. 5–6 — 2023 Apr30 ET — S05 Q15 — MCQ; key **B**.
- Q04: PDF p. 7–8 — 2023 Dec24 ET — S07 Q19 — MSQ; key **A, C**.
- Q05: PDF p. 9–10 — 2024 Apr28 ET — S11 Q22 — MSQ; key **A, B**.
- Q06: PDF p. 10–11 — 2024 Apr28 ET — S11 Q24 — MCQ; key **A**.
- Q07: PDF p. 12–13 — 2024 Sep01 ET — S19 Q19 — MCQ; key **C**.
- Q08: PDF p. 13–14 — 2024 Sep01 ET — S19 Q23 — MSQ; key **A, C**.
- Q09: PDF p. 15–16 — 2024 Dec22 ET — S14 Q23 — MSQ; key **A, B**.
- Q10: PDF p. 17–18 — 2025 Apr13 ET — S20 Q17 — MCQ; key **C**.
- Q11: PDF p. 19–20 — 2025 Apr13 ET — S20 Q24 — MSQ; key **A, C**.
- Q12: PDF p. 21 — 2025 Aug31 ET — S21 Q20 — MCQ; key **B**.
- Q13: PDF p. 22 — 2025 Aug31 ET — S21 Q24 — MSQ; key **A, C**.
- Q14: PDF p. 23 — 2025 Dec18 ET — S33 Q6 — MCQ; key **A**.
- Q15: PDF p. 24 — 2025 Dec18 ET — S33 Q7 — MSQ; key **A, D**.
- Q16: PDF p. 25–26 — 2026 May06 ET — S29 Q20 — MCQ; key **C**.
- Q17: PDF p. 27–28 — 2026 Sep13 ET — S30 Q19 — MCQ; key **A**.
