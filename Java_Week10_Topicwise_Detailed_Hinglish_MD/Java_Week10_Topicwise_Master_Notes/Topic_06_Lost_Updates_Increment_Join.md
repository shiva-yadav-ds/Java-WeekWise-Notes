# Topic 06 — `count++`, Lost Updates, `join()` and Thread-Safe Counters

> **Learning goal:** 2 threads each 1000 times increment karein toh **2000 kyun guaranteed nahi**, `join()` ka real role, and `synchronized` vs `AtomicInteger` se correct output kaise ensure karein.

## 1. The most common beginner mistake

```java
counter++;
```

Ye Java mein ek compact statement hai, lekin **read-modify-write** hai:

```text
Step 1: r = read(counter)
Step 2: newValue = r + 1
Step 3: write(counter, newValue)
```

Multiple threads in steps ko interleave kar sakte hain. **One line != atomic operation**.

## 2. What is a lost update?

`counter=0` and two worker threads each execute one increment:

| Time | Thread A | Thread B | Shared counter |
|---:|---|---|---:|
| 1 | read0 | | 0 |
| 2 | | read0 | 0 |
| 3 | compute1, write1 | | 1 |
| 4 | | compute1, write1 | 1 |

Two increments happened, but final1. One update **lost** because second write overwrote first.

**If operations serial:** 0→1→2, final2.

## 3. Thread completion vs shared-update atomicity

```java
t1.start();
t2.start();
t1.join();
t2.join();
System.out.println(counter);
```

`join` ensures main waits for both to terminate. **It does not protect their overlapping increments.** Do not mark `count++` as atomic just because both `join`s are present.

| Property | Does `join()` provide it? |
|---|---|
| Wait until worker finishes | Yes |
| Establish happens-before for completed worker actions -> joining thread | Yes |
| Prevent two workers entering update at the same time | **No** |
| Guarantee 2000 after two unsynchronized ×1000 increments | **No** |

---

## 4. Original PYQ — 2025 Apr 13 ET, S20 Q2 (PDF page 6; MCQ)

**Question:** Consider the code given below. Choose the correct option.

```java
class Shared {
    static int count = 0;
}

class Adder extends Thread {
    public void run() {
        for(int i=0; i<1000; i++) {
            Shared.count++;
        }
    }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Adder();
        Thread t2 = new Adder();
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.print(Shared.count);
    }
}
```

**Original options:**

- **A.** The code always prints 2000.
- **B.** The code prints any number in the range 1000 to 2000
- **C.** The code prints any number in the range 0 to 1000
- **D.** The code always prints 1000.

### 4.1 Translate what question wants

Question fixed number vs possible range puchh raha hai. 2 workers ×1000 increments **attempt** karte hain. `static count` is shared by both. Worker actions can overlap.

### 4.2 First count theoretical maximum

If every read sees preceding write and no lost updates:

```text
1000 + 1000 = 2000
```

**But** non-atomic increments may overwrite updates. Exam's conventional interleaving model gives some **lower results**, so 2000 is not always printed.

### 4.3 Tiny 2-iteration simulation

Two threads each execute `count++` twice:

**No race / serialized:**

```text
A +1  =>1
A +1  =>2
B +1  =>3
B +1  =>4
```

**Lost updates:**

```text
A reads0 / B reads0
A writes1 / B writes1
A reads1 / B reads1
A writes2 / B writes2
```

Final2 instead of4. For 1000 iterations each, many different amounts of overlap are possible.

### 4.4 Why answer B is intended

Under standard beginner-style interleaving reasoning, the maximum2000 and overlap can lose updates, with the source claiming **1000 through 2000** as the intended range. This is the answer used in supplied PDF. It is a conceptual description rather than a proof that *literally every integer in that interval* will appear on every JVM or that all compiler/JMM optimizations have been excluded.

### 4.5 Option analysis

- **A wrong:** 2000 not always due to lost updates.
- **B correct (source interpretation):** unsynchronized increments after completion can give a range below 2000.
- **C wrong as intended answer:** post-join result isn't simply arbitrary 0 to1000 under standard sequentially consistent interleaving model.
- **D wrong:** 1000 not always; serialized execution yields2000.

**Correct answer: B (source-marked).**

---

## 5. Original PYQ — 2026 May 06 ET, S29 Q15 (PDF page 8; MCQ)

**Question:** Consider the code given below. Choose the correct option.

```java
class Experiment {
    static int totalObservations = 0;
}

class Observer extends Thread {
    public void run() {
        for(int i=0; i<1000; i++) {
            Experiment.totalObservations++;
        }
    }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Observer();
        Thread t2 = new Observer();
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.print(Experiment.totalObservations);
    }
}
```

**Original options:**

- **A.** The code always prints 2000.
- **B.** The code prints any number in the range 1000 to 2000
- **C.** The code prints any number in the range 0 to 1000
- **D.** The code always prints 1000.

### 5.1 Compare with previous PYQ

| Concept | 2025 Q2 | 2026 Q15 |
|---|---|---|
| Shared class | `Shared` | `Experiment` |
| Shared field | `count` | `totalObservations` |
| Worker | `Adder` | `Observer` |
| Loop count per worker | 1000 | 1000 |
| `join` present? | Yes | Yes |
| `++` atomic? | No | No |

**Thus identical algorithmic pattern**, only variable and class names change.

### 5.2 Dry run again (method transferable)

1. `Experiment.totalObservations = 0`.
2. `t1` and `t2` execute concurrently.
3. Each executes `++` 1000 times; total attempt count2000.
4. `++` read+increment+write; same old value can be observed by both.
5. Lost updates => below2000 possible.
6. `join` ensures both finish before main prints; not atomicity.

### 5.3 Explain all options

- **A:** Not guaranteed2000.
- **B:** Intended possible range in paper.
- **C:** Not the paper's result range under its introductory model.
- **D:** Not fixed1000.

**Correct answer: B (source-marked).**

## 6. How to actually fix shared counter races

### Solution 1 — synchronized on same lock

```java
class Counter {
    private int value;
    public synchronized void increment() {
        value++;
    }
    public synchronized int get() {
        return value;
    }
}
```

All threads must call **same Counter instance** methods. That guarantees at most one worker is inside `increment` on that monitor at once.

### Solution 2 — static field with class lock

```java
class Shared {
    static int count = 0;
    static synchronized void increment() {
        count++;
    }
}
```

The lock is `Shared.class`, same for all callers of this class.

### Solution 3 — AtomicInteger (good for counters)

```java
import java.util.concurrent.atomic.AtomicInteger;
class Shared {
    static final AtomicInteger count = new AtomicInteger();
}

// Worker:
Shared.count.incrementAndGet();

// After joins:
System.out.println(Shared.count.get()); // 2000
```

`AtomicInteger.incrementAndGet()` is an atomic read-modify-write operation (typically implemented using CAS or equivalent).

### Solution 4 — separate local counts, combine after joins

```java
class CountingWorker extends Thread {
    int localCount;
    public void run() {
        for (int i=0; i<1000; i++) localCount++;
    }
}
```

After `t1.join(); t2.join();`, main reads `t1.localCount+t2.localCount` =>2000. Each worker updates its own instance field, so no shared counter race.

## 7. Why `volatile` doesn't fix `counter++`

```java
static volatile int count = 0;
count++; // still 3 conceptual steps
```

Two worker threads still may both read same value and overwrite each other. **Visibility ≠ atomicity.** This is one of the most high-value interview/exam rules.

## 8. Additional counterexamples

**Without join:** main could read zero even if workers haven't executed; source range answer no longer applicable.

**With `t1.join()` only:** t2 may not finish before print, so printed result can be intermediate even under race-free implementation.

**With new Counter object inside each worker:** per-worker fields not shared; main must add final results.

**With `synchronized` but distinct lock objects:** shared static counter still unprotected, same as previous chapter's lock warning.

**With `LongAdder`:** efficient concurrent accumulation for high-contention statistical counters (future extension); after workers complete `sum()` returns correct total. Do not treat `sum()` during concurrent updates as a strict atomic snapshot.

## 9. Quick exam checklist

- `x++` inside two workers -> race candidate.
- `join()` doesn't make ++ atomic.
- 2 threads ×1000 -> ideal2000, loss possible.
- `volatile` alone doesn't fix it.
- Use same monitor lock or atomic increment to guarantee2000.
- Recognise 2025 Q2 and 2026 Q15 as **repetitive pattern**, not two unrelated algorithms.

**Next:** [Topic 07 — Mutual Exclusion and synchronized](Topic_07_Mutual_Exclusion_Synchronized_Locks.md).
