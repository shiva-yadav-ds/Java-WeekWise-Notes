# Week 9 — Source Audit and Transcription Notes

**Source:** `Java_week_9_QP.pdf` (24 pages, one question per page). This audit distinguishes original source material from added theory and practice.

- **24/24 question entries** represented in topic-wise Markdown with typed code, statement, options and separately explained answers.
- PYQs in the uploaded bank are arranged chronologically rather than topic-wise. They are regrouped by tested concept, not original filename section labels.
- Some original code screenshots replace constructor declarations with comments `//Constructor to initialize instance variables` (notably questions 4, 13, 15, 22). Such code is incomplete as printed and requires appropriate constructors before it can compile. The explanation describes intended behaviour with constructor values shown in `new ...(...)`.
- Many sample programs omit explicit stream `close()`. In actual Java code, use try-with-resources where appropriate; notes preserve educational source structure rather than silently replacing code.
- **Question 10** is `nextLine()` → `next()` → `nextLine()`; this splits the second line, matching source answer C. Do not mistake its middle call for another `nextLine()`.
- **Question 4** custom code stores `pin*1000` and restores `pin=in.readInt()/1000` (not addition/subtraction). Source answer C is consistent.
- `FileOutputStream(..., false)` truncates; `true` appends. All file-contents examples assume file paths are accessible per question assumptions.
- Original choices sometimes include spacing variations that are hard to express in monospace text; trailing and leading spaces are made explicit in explanation where relevant.
- Original source's answer letters are recorded, but exam strategy is to derive from code rather than memorize letters.
- The self-created mixed-practice topic is **not** original source material.

**Verification:** Original screenshot files were read and question outputs derived by Java semantics. Selected detailed examples can be run locally once the source's omitted constructors are supplied; this package should not be construed as a claim that every incomplete source snippet compiles unchanged.
