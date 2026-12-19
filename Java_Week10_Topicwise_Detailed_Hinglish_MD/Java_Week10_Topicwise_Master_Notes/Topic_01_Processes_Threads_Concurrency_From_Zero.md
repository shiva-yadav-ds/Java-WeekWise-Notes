# Topic 01 — Processes, Threads and Concurrency: From Absolute Zero

> **Learning goal:** Agar tumne kabhi thread nahi padha, phir bhi samajh paao: *program, process, thread, CPU scheduling, shared memory, race* kya hain aur inki zaroorat kyun padti hai.
>
> **Source coverage:** Week 10 syllabus—Threads and processes. Is topic mein original PYQ nahi; ye **foundation** hai jise samjhe bina baaki 9 PYQ correctly trace karna difficult hoga.

## 1. Sabse pehle: program chalna kya hota hai?

Suppose tum music app use karte hue browser mein notes padh rahe ho. Screen par dono applications **same time active** lagti hain. Computer multiple tasks manage karta hai, taaki UI freeze na ho.

Three separate terms ko mix mat karo:

1. **Program:** disk par saved code/instructions, e.g. `Test.class`.
2. **Process:** us code ka *running instance* with its own resources/address space.
3. **Thread:** process ke andar instructions execute karne ka **one path of execution**.

Text picture:

```text
Computer
├── Process: Browser
│   ├── Thread: UI
│   ├── Thread: Network
│   └── Thread: Background task
└── Process: Java application
    ├── Thread: main
    ├── Thread: Worker-1
    └── Thread: Worker-2
```

**Connection:** Java program start hota hai, normally `main` thread execute karta hai. `new Thread(...).start()` se extra worker execution paths add ho sakte hain.

## 2. Process vs thread — exam table

| Property | Process | Thread |
|---|---|---|
| Meaning | Running application instance | Execution path inside process |
| Memory | Normally separate virtual address space | Same process ke heap/static data share; own execution stack |
| Creation/switch cost | Usually comparatively expensive | Usually comparatively cheaper |
| Communication | IPC: sockets, pipes, etc. | Shared objects, guarded by synchronization |
| Isolation | Stronger process separation | One thread may corrupt shared data used by other threads |
| Failure | Process failure can isolate other processes | Uncaught exception terminates that thread; process may continue |

**Nuance:** Thread ke local primitives/method frames apne stack par hote hain, lekin local reference *same heap object* ko point kar sakta hai. Isliye **local reference != automatically independent object**.

```java
class Counter { int value = 0; }
Counter c = new Counter();
// Dono worker threads ko same c pass kiya => value is shared.
```

## 3. Concurrency vs parallelism

- **Concurrency:** multiple tasks progress kar rahe hain, possibly alternating on a single CPU core.
- **Parallelism:** different tasks actually same moment different CPU cores par execute ho rahe hain.

```text
Single core (concurrent interleaving):
Time:  1 2 3 4 5 6
CPU:   A A B A B B

Two cores (parallel possible):
Core1: A A A A
Core2: B B B B
```

**Counterexample:** Do `Thread` objects create karne se always parallel execution guarantee nahi hoti. Scheduler decide karta hai kab kaunsa thread run hoga.

## 4. Scheduler aur context switch

**Scheduler** OS/JVM environment mein execution time allocate karta hai. **Context switch** mein CPU current execution context save kar ke doosra resume kar sakta hai.

```text
main:  start(t1) ────── start(t2) ─── print(x)
t1:          [may run now] ─────── update x
t2:                      [may run] ─── update x
```

Code order mein `t1.start()` pehle aaya hai. **Isse ye conclusion mat nikaalo ki `t1` pehle finish karega.** Start sirf worker ko eligible banata hai; completion order unspecified hai.

## 5. Threads ki independent aur shared cheezein

```java
class Shared {
    static int total = 0;
}

class Task implements Runnable {
    public void run() {
        int local = 0;
        local++;         // each run invocation has its own local
        Shared.total++;  // one shared static variable
    }
}
```

| Name | Kahan belong | Shared between threads? |
|---|---|---|
| `local` | one method invocation | Typically no; each call has its own local variable |
| `Shared.total` | class-level static field | Yes, same class in same JVM/class loader |
| `obj.field` | heap object | Yes, **if same object is shared** |
| `Thread` reference `t1` | local reference | Reference locally stored; thread object's state independent |

**Important:** `static` shared *within the relevant class instance/class loader*, not across two independent JVM processes by default.

## 6. Thread states — Java `Thread.State`

| State | Plain meaning | Example cause |
|---|---|---|
| NEW | Thread object created but not started | `new Thread(task)` |
| RUNNABLE | Eligible to run / running in JVM view | after `start()` |
| BLOCKED | Waiting for another monitor lock | entering contested `synchronized` |
| WAITING | Waiting with no timeout | `join()`, `wait()` |
| TIMED_WAITING | Timed sleep/wait | `sleep(100)`, `join(100)` |
| TERMINATED | `run()` finished or thread terminated by uncaught error | method returns |

**Do not confuse:** `RUNNABLE` ka matlab CPU currently mil hi raha hai **nahi**. Also Java's `RUNNABLE` covers waiting on OS resources in some situations.

## 7. Why concurrency becomes difficult

Single thread mein usually clear order:

```text
x=0 -> x=x+1 -> print(x)  => 1
```

Two threads ke shared `x++` mein teen logical steps:

```text
read x -> compute x+1 -> write x
```

Valid interleaving:

| Time | Thread A | Thread B | Shared x |
|---|---|---|---:|
| 1 | read 0 | | 0 |
| 2 | | read 0 | 0 |
| 3 | compute 1, write 1 | | 1 |
| 4 | | compute 1, write 1 | 1 |

Expected 2 increments, actual result **1**. Is problem ka naam **lost update**, which is a type of race condition.

## 8. Core vocabulary — difference clear rakho

| Term | Exact intuition |
|---|---|
| Shared state | Data accessible to multiple threads |
| Race condition | Result depends on relative timing/interleaving |
| Data race (technical) | Conflicting unsynchronized accesses lacking happens-before |
| Critical section | Code touching shared state that must not overlap |
| Mutual exclusion | At most one thread executes protected critical section at a time |
| Atomicity | Operation behaves like a single indivisible step |
| Visibility | One thread's write becomes observable to another |
| Ordering | Reads/writes happen in required order |
| Liveness | Program eventually progresses/completes |
| Deadlock | Threads indefinitely wait for resources held by each other |

**Key connection:** Atomicity, visibility, ordering **three different problems** hain. `volatile` visibility/order help karta hai; `synchronized` mutual exclusion and happens-before provide karta hai; atomics (`AtomicInteger`) atomic operations support karte hain.

## 9. Exam pattern recognition

- `new Thread(...).start()` => multiple possible schedules.
- `Thread extends Thread` / `implements Runnable` => worker code `run()` mein.
- Shared `static int` => race candidate.
- `count++` => not atomic.
- `.join()` => wait for completion; **not a lock**.
- `stop = true` right after `start()` => zero/some/many output possible; without `volatile`, termination not guaranteed.
- `synchronized` => protected critical section.
- `wait()/notifyAll()` => coordination on monitor, **not thread sleeping only**.

## 10. Concept check (answers at the end)

**Q1.** Two Java worker threads both use the same `static int counter`. Is counter shared?

**Q2.** `Thread t = new Thread(task);` kya worker code immediately start hota hai?

**Q3.** Two threads on a single-core CPU concurrent ho sakte hain?

**Q4.** Can a thread have its own stack while referencing the same heap object as another thread?

### Answers with reasoning

- **Q1:** Yes. `static` same class-state ko refer karta hai.
- **Q2:** No. Object NEW state mein hai; start ke liye `t.start()` chahiye.
- **Q3:** Yes. Concurrency via time slicing possible; literal simultaneous parallelism zaroori nahi.
- **Q4:** Yes. Thread-local reference **shared heap object** ko point kar sakta hai.

**Next:** [Topic 02 — Runnable, `start`, `run`, `join`](Topic_02_Thread_Creation_Runnable_Start_Run_Join.md).
