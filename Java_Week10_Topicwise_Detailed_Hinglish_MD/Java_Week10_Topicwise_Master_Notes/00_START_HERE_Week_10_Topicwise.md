# Java Week 10 — Concurrent Programming 1

> **Topic-wise Master Notes | Roman Hinglish | Beginner to exam level | Standalone Markdown | No images**
>
> Source: user-provided `Java_week_10_QP(1).pdf` (9 pages, 9 indexed questions, 2023–2026). Original PYQ text/code/options typed directly into the relevant topic files.

## Ye notes kaise padhein?

In notes ko **sirf PYQ answer bank** ki tarah mat padho. Pehle poore topic ka explanation, real example, rules, counterexamples aur small examples samjho. Uske baad original PYQ dekho, **question exactly kya demand kar raha hai** identify karo aur pen-paper dry run karo. Answer aur option elimination **explanation ke bilkul end** mein diya hai.

**Recommended learning path:**

| Order | File | What you will learn | Original PYQs |
|---|---|---|---|
| 01 | [Processes, Threads and Why Concurrency](Topic_01_Processes_Threads_Concurrency_From_Zero.md) | Process vs thread; shared vs private memory; scheduling; concurrency vs parallelism; life cycle | Prerequisite |
| 02 | [Creating Threads, Runnable, start, run and join](Topic_02_Thread_Creation_Runnable_Start_Run_Join.md) | Runnable/Thread; three timelines; start/run/join, scheduling | 2023 Apr 30 S05 Q6 |
| 03 | [Race Conditions and Interleaving](Topic_03_Race_Conditions_Shared_State_Interleaving.md) | Static state, non-atomic read-modify-write, possible output tracing | 2023 Dec 24 S07 Q4; 2024 Dec 22 S14 Q2 |
| 04 | [Stopping Threads and Output Prefixes](Topic_04_Stop_Flags_Output_Prefixes.md) | Why start+stop can yield 0, 1 or many prints; modulo/index; stop timing | 2024 Apr 28 S11 Q20; 2024 Sep 01 S19 Q24 |
| 05 | [Visibility, volatile and Cancellation](Topic_05_Memory_Visibility_Volatile_Cancellation.md) | Why a plain boolean is not a reliable stop signal; volatile/synchronization/interruption | 2025 Aug 31 S21 Q23; 2026 Sep 13 S30 Q22 |
| 06 | [count++, Lost Updates and join](Topic_06_Lost_Updates_Increment_Join.md) | ++ = read+add+write; happens-before; fixing counters | 2025 Apr 13 S20 Q2; 2026 May 06 S29 Q15 |
| 07 | [Mutual Exclusion and synchronized](Topic_07_Mutual_Exclusion_Synchronized_Locks.md) | Critical sections; intrinsic locks; atomicity; lock mistakes and deadlock | Core syllabus + new practice |
| 08 | [Test-and-Set, CAS and Atomics](Topic_08_Test_And_Set_CAS_Atomic_Variables.md) | Test-and-set semantics, spinlocks, compare-and-set, AtomicInteger | Core syllabus + new practice |
| 09 | [Monitors, wait, notify and Producer–Consumer](Topic_09_Monitors_Wait_Notify_Producer_Consumer.md) | Monitor = lock + condition waiting; wait vs sleep; notifyAll; bounded buffer | Core syllabus + new practice |
| 10 | [Mixed Practice and Pattern Recognition](Topic_10_Mixed_Practice_Exam_Strategy.md) | Which tool/rule to apply; counterexamples; solved unseen questions | All 9 cross-linked |

## Complete original question tracker

| PDF page | Original paper and ID | MCQ/MSQ | Concept | Source-marked answer |
|---|---|---|---|---|
| 1 | 2023 Apr 30, S05 Q6 | MCQ | Runnable and race output | E |
| 2 | 2023 Dec 24, S07 Q4 | MCQ | Shared result + condition interleaving | D |
| 3 | 2024 Apr 28, S11 Q20 | MSQ | Pattern printing, stop flag | C, D |
| 4 | 2024 Sep 01, S19 Q24 | MSQ | Pattern printing, stop flag | C, D |
| 5 | 2024 Dec 22, S14 Q2 | MCQ | Shared decrement and conditions | E |
| 6 | 2025 Apr 13, S20 Q2 | MCQ | Increment race + join | B |
| 7 | 2025 Aug 31, S21 Q23 | MSQ | Colour sequence and stop flag | C, D |
| 8 | 2026 May 06, S29 Q15 | MCQ | Increment race + join | B |
| 9 | 2026 Sep 13, S30 Q22 | MSQ | Download status + stop flag | C, D |

**Important technical accuracy note:** PDF answer keys express the *intended introductory exam interpretation*. For races, a real Java program may exhibit behaviour influenced by the Java Memory Model and lack of a happens-before relationship. For non-`volatile` stop flags, successful termination is **not guaranteed**, even though introductory PYQs describe finite prefixes. The notes mark these distinctions instead of promising determinism.

## Learning target — tumhe khud kya aana chahiye?

- Code mein **threads kitne hain** count karna, including `main`.
- Identify `start()` vs `run()` vs `join()` vs `sleep()`.
- Identify **shared variable** and **per-thread/local variable**.
- Break `x++`, `x = x + 3` into atomic-looking but actually multi-step actions.
- Construct two valid interleavings and identify whether output **guaranteed**, **possible**, or **impossible**.
- Understand why `volatile` visibility deta hai but `count++` atomic nahi banata.
- Choose `synchronized`, `AtomicInteger`, CAS or monitor depending on problem.
- Explain deadlocks, data races, starvation, spurious wakeups and `while` for `wait()` at a beginner level.

## Golden examination order

1. **Compilation check:** legal Java or compile error?
2. **Threads:** main kaunsa hai, workers kaun hain?
3. **Shared state:** which variables are common to all?
4. **Ordering:** `start`, `join`, locks, volatile, wait/notify?
5. **Split complex statements:** read, compute, write separately.
6. **Construct traces:** fastest main, fastest worker, interleaving, delayed write.
7. **Classify options:** always/never/can/may ka difference.
8. **Explain each wrong choice.** Correct answer option **explanation ke baad**.

## Source conventions

- **Original PYQ:** text and code transcribed from supplied PDF (normal indentation; no invented problem statements).
- **Worked educational example:** new code written to teach the underlying concept, clearly marked.
- **Source-marked answer:** option letter shown in PDF.
- When a statement is a pedagogical simplification, the notes say so.
- All examples use the Java standard library only; JDK 17+ is convenient. No images, HTML, or external attachments required.
