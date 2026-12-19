# Week 11 — Concurrent Programming 2 · Topic-wise Master Notes

**Syllabus:** Monitors in Java, Threads in Java, Thread-safe Collections. **Format:** Roman Hinglish explanations + original English Java questions/code/options. **Source:** `Java_week_11_QP.pdf`, 35 pages, **29 indexed PYQs**; repeated cases preserve each original question separately.

## Recommended study sequence

| No. | Topic | Sourced PYQs |
|---:|---|---:|
| 01 | [Processes, Threads, Runnable aur Execution Model](Topic_01_Concurrency_Thread_Model_From_Zero.md) | 1 |
| 02 | [Thread Lifecycle, start(), join(), sleep() aur Output Ordering](Topic_02_Thread_Lifecycle_Start_Join_Ordering.md) | 4 |
| 03 | [Java Monitors, synchronized aur Lock Ownership](Topic_03_Monitors_Synchronized_Lock_Ownership.md) | 3 |
| 04 | [Shared Object Booking, Inventory aur Atomic Check-Then-Act](Topic_04_Atomic_Booking_Systems_Shared_Object.md) | 9 |
| 05 | [ReentrantLock, try/finally aur Atomic Resource Updates](Topic_05_ReentrantLock_Lock_Unlock_Finally.md) | 1 |
| 06 | [ConcurrentHashMap, Weakly Consistent Iteration aur Ordering](Topic_06_ConcurrentHashMap_Weakly_Consistent_Iteration.md) | 8 |
| 07 | [HashMap, LinkedHashMap, Fail-Fast Iterators aur join()](Topic_07_HashMap_LinkedHashMap_FailFast_Iteration.md) | 3 |
| 08 | [Monitors, wait(), notifyAll(), Condition aur Producer–Consumer](Topic_08_Producer_Consumer_Wait_Notify_Conditions.md) | 0 |
| 09 | [Visibility, volatile, Atomicity aur Advanced Thread Traps](Topic_09_Visibility_Volatile_Atomic_Advanced_Traps.md) | 0 |
| 10 | [Mixed PYQ Strategy, Counterexamples aur Unseen Practice](Topic_10_Mixed_PYQ_Reasoning_New_Patterns.md) | 0 |

## Why this order works

**Topics 01–02:** Understanding `Thread`, `Runnable`, scheduling and `join`. Without these, you can't say which output is guaranteed.  
**Topics 03–05:** Shared monitor locks, ticket-booking atomicity, explicit `ReentrantLock`; almost every concurrency resource question uses these concepts.  
**Topics 06–07:** `ConcurrentHashMap` versus `LinkedHashMap` iterator guarantees, where similar-looking source options behave differently.  
**Topics 08–09:** Independent monitor wait/notify and visibility teaching. Important for syllabus even when the uploaded paper repeats booking and map questions.  
**Topic 10:** Mixed new-type exam questions with worked key.

### PYQ family connection map

- **ConcurrentHashMap iterator without join:** PYQ 03, 08, 11, 13, 21, 24, 27.
- **ConcurrentHashMap two workers and final `join`:** PYQ 16.
- **`LinkedHashMap` and safe/unsafe iteration:** PYQ 01, 15, 19.
- **Synchronized booking/one resource:** PYQ 02, 05, 10, 12, 17, 20, 22, 29.
- **Capacity/stock and locks:** PYQ 07, 09, 14, 23, 25.
- **Thread ordering / `join`:** PYQ 04, 06, 18, 26.
- **Inheritance + Runnable:** PYQ 28.

### How many times same pattern appeared?

Question bank 29 entries ka hai; identical family ke repeated papers bhi independently included. Questions ko source `Sxx Qyy` IDs se map kiya hai. Ye frequency official future exam marks weightage nahi hai.

### Accuracy and PDF constraints

- PDF ka code kuch places **intentionally incomplete** hai (`constructor is defined here`), aur do batches ka declaration comment mein diya hai. Aise code ko directly compilable claim nahi kiya.
- All **29** question IDs, original available Java code and options are present in relevant topic files. Question layout Markdown-friendly normalized hai; source spelling/case note in audit where needed.
- Thread outputs can vary. Source-marked answers preserve kiye gaye; where original answer assumes simplified scheduling or map order, a source/Java-behavior distinction is added.
- **No images, URLs, HTML or image-folder dependencies**. Plain text Markdown; VS Code `Ctrl+Shift+V` preview.

Read [SOURCE_AUDIT.md](SOURCE_AUDIT.md) for every question's source page and answer key.
