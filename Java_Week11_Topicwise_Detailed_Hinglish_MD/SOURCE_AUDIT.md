# Source Audit — Week 11 PYQ bank

PDF file: `Java_week_11_QP.pdf` (35 pages), transcribed from visible original question pages. **29 / 29 source entries have text question, code, and options.** The original source answer is retained and the reasoning explains exam-intended behavior versus stricter Java semantics when relevant. Some imports/whitespace are normalized in typed code; omitted constructor bodies are preserved as placeholders.

| PYQ | Source reference | PDF page(s) | Primary topic | Source answer |
|---:|---|---|---|---|
| 01 | S01 Q20 | 1 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | **B, D** |
| 02 | S01 Q23 | 2 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **C, D** |
| 03 | S02 Q2 | 3 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 04 | S02 Q13 | 4–5 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **B** |
| 05 | S02 Q22 | 5 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **C** |
| 06 | S05 Q16 | 6 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **B** |
| 07 | S05 Q21 | 7 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, D** |
| 08 | S07 Q17 | 8 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 09 | S07 Q21 | 9–10 | Java Monitors, synchronized aur Lock Ownership | **C, D** |
| 10 | S11 Q21 | 11 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 11 | S11 Q23 | 12 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 12 | S19 Q21 | 13 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 13 | S19 Q22 | 14 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **B, C** |
| 14 | S14 Q9 | 15–16 | ReentrantLock, try/finally aur Atomic Resource Updates | **B, C** |
| 15 | S14 Q13 | 16 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | **B** |
| 16 | S20 Q19 | 17–18 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A, C** |
| 17 | S20 Q20 | 19–20 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 18 | S21 Q11 | 21 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **B** |
| 19 | S21 Q12 | 22 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | **B** |
| 20 | S21 Q22 | 23 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, B** |
| 21 | S33 Q1 | 24 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 22 | S33 Q8 | 25 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 23 | S33 Q9 | 26 | Java Monitors, synchronized aur Lock Ownership | **B, C** |
| 24 | S29 Q19 | 27 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 25 | S29 Q23 | 28–29 | Java Monitors, synchronized aur Lock Ownership | **A, B** |
| 26 | S30 Q15 | 30–31 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **A** |
| 27 | S30 Q18 | 32–33 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 28 | S30 Q21 | 33–34 | Processes, Threads, Runnable aur Execution Model | **D** |
| 29 | S30 Q23 | 34–35 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |

## Important source limitations and technical caveats

1. **Source placeholders / fill-in-the-blank (not compilable as-is):** PYQ 02, 03, 04, 05, 08, 14, 28. The original comments say constructors/batches have been defined, but they are omitted in the displayed code. Their expected answer assumes intended initialization; PYQ 28 requires the LINE 1 keyword phrase to be filled. Topic files preserve these placeholders instead of inventing original code.
2. **PYQ 04 busy-wait:** Source marks B (`||`) as correct logical waiting condition. But the field `max` is non-volatile and the loop has no happens-before guarantee. To guarantee correctness on real Java, join both worker threads. This distinction is explained.
3. **CHM output permutations:** API contract guarantees weakly consistent, non-fail-fast iterators; **not every arbitrary key permutation is necessarily observable in every JDK implementation**. Source outputs indicate alternate exam-intended sequences; don't treat those examples as fixed runtime promises.
4. **PYQ 18 English wording:** Source B describes 20/30 “in an interleaved manner”; this is the general concurrency category, but strict alternation isn't guaranteed and one may finish first. Notes explain B as exam intent.
5. **Fail-fast caution:** Ordinary map's `ConcurrentModificationException` is best-effort, *not* automatic for every concurrent mutation. Concurrent use without synchronization is not safe just because an exception didn't occur.
6. **`synchronized` object identity:** All booking questions share the same resource object. Changing resource to separate instances changes outcomes entirely.

## Compilation spot-check

22 source-code transcriptions without intentional omissions/blanks were compiled successfully with Java 17. The other 7 were intentionally excluded from compilation because the question source supplies an omitted constructor/batch or a fill-in-the-blank keyword. Compile success is a syntax check only, not proof of a unique concurrent output.

## Exact repetition links

- PYQ 03 and PYQ 08 are effectively the same `D=4` concurrent map problem.
- PYQ 10, 12 and 29 are 1-seat ticket-booking variants.
- PYQ 15 and 19 both use `LinkedHashMap` and `join()` before traversal.
- PYQ 11, 21, 24, 27 change only key/value categories of the concurrent-map question.

## What is source vs extra teaching?

- Source-derived: displayed PYQ statement, code, options, source answer and pages.
- Added pedagogy: Java conceptual theory, step-by-step traces, counterexamples, `wait/notifyAll`, `AtomicInteger`, visibility rules and extra questions. These are supplementary lessons, not claimed to have been in the PDF.
