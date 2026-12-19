# Topic 05 — Thread Visibility, `volatile`, Stop Requests and Safe Cancellation

> **Learning goal:** `boolean stop` par based code ka output explain karne ke saath **ye kyun unreliable hai**, `volatile` kya karta hai, `volatile` kya **nahi** karta, aur thread ko safely stop karna kaise hota hai.

## 1. Visibility problem — simple everyday intuition

Imagine two employees shared whiteboard ka data use kar rahe hain, lekin ek ko doosre ka update immediately nahi dikhta. Multi-core CPUs ke caches aur compiler optimizations ke context mein **memory visibility** ka concept important hota hai.

**Java Memory Model (JMM)** defines which writes can be seen by other threads, and under which ordering guarantees. `Thread` object creation alone does not magically make later shared-variable updates synchronized.

```java
class Task implements Runnable {
    boolean stop = false;
    public void run() {
        while (!stop) { /* work */ }
    }
}
```

Main `task.stop=true` set kare, phir bhi worker may not observe it promptly or at all because no required happens-before edge for that later write. For tight loops compiler may legally optimize some reads; **do not build program correctness on lucky scheduling**.

## 2. Three separate ideas: visibility, atomicity, ordering

| Property | Question it solves | Tool example |
|---|---|---|
| Visibility | Other thread mera updated field dekh paayega? | `volatile`, synchronized |
| Atomicity | Update ke beech doosra thread interfere karega? | lock, `AtomicInteger.incrementAndGet()` |
| Ordering | Which actions become observable before which? | happens-before via volatile, lock, join |

**Exam trap:** `volatile int count; count++;` still non-atomic. Visibility doesn't combine read, compute, write into one operation.

## 3. `volatile` keyword — what it guarantees

```java
class StopTask implements Runnable {
    private volatile boolean stop;
    public void requestStop() { stop = true; }
    public void run() {
        while (!stop) {
            // do useful work
        }
    }
}
```

A write to a volatile field **happens-before** later reads of that field observing the synchronization order. In a cooperating running worker that repeatedly checks the flag, stop updates are correctly communicated. `volatile` does **not** mean instantaneous scheduling or strict timing, and it cannot automatically make a blocking I/O call return.

### When `volatile` is appropriate

Single Boolean status like `shutdownRequested` is classic simple use. Not enough for transactions involving multiple values or `counter++`.

### Alternative — `AtomicBoolean`

```java
import java.util.concurrent.atomic.AtomicBoolean;
class StopTask implements Runnable {
    private final AtomicBoolean stopped = new AtomicBoolean(false);
    public void requestStop() { stopped.set(true); }
    public void run() { while (!stopped.get()) { /* work */ } }
}
```

AtomicBoolean useful for atomic state transitions (e.g. compareAndSet), not only simple visibility.

## 4. Proper interruption — what `interrupt()` really does

```java
class Job implements Runnable {
    @Override public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            // do bounded work; check interrupt periodically
        }
    }
}
```

`interrupt()` ek *cooperative signal* hai. Worker must check or respond. Blocking `sleep()/wait()/join()` often throw `InterruptedException`, clearing interrupt status. Best practice is to restore interrupt status or stop appropriately:

```java
try {
    Thread.sleep(100);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

Deprecated `Thread.stop()` unsafe hai; prefer cooperative cancellation.

---

## 5. Original PYQ — 2025 Aug 31 ET, S21 Q23 (PDF page 7; MSQ)

**Question:** Consider the Java code given below. Choose the correct option(s).

```java
class SequencePrinter implements Runnable {
    private boolean stopFlag = false;
    private String[] sequence = {"Red", "Green", "Blue", "Yellow"};
    private int idx = 0;
    public void run() {
        while (!stopFlag) {
            System.out.print(sequence[idx] + " ");
            idx = (idx + 1) % sequence.length;
        }
    }
    public void requestStop() {
        stopFlag = true;
    }
}
public class ColorTest {
    public static void main(String[] args) throws InterruptedException {
        SequencePrinter sp = new SequencePrinter();
        Thread thread = new Thread(sp);
        thread.start();
        sp.requestStop();
    }
}
```

**Original options:**

- **A.** The program will always output: Red Green Blue Yellow
- **B.** The program will always output: Red
- **C.** The output may be any prefix of the sequence Red Green Blue Yellow Red Green..
- **D.** It is possible that no output is produced at all.

### 5.1 Identify the concept without solving immediately

Two execution paths: main thread and worker thread. Both access **same SequencePrinter object**. `stopFlag` is ordinary field, not `volatile`. The worker prints sequence via **one** `run()` loop so its local printing order preserved. `main` calls `requestStop` **immediately after** `start`.

### 5.2 Small truth table for loop condition

| `stopFlag` value seen by worker | `!stopFlag` | Action |
|---|---|---|
| false | true | print one item, advance idx |
| true | false | exit loop |

### 5.3 Trace zero and nonzero cases

**Case zero:**

```text
main:  thread.start() -> sp.requestStop() [sets true]
worker:                                    sees true -> no print
```

**Case one or more:**

```text
worker: sees false -> print Red -> idx=1
worker: sees false -> print Green -> idx=2
main:   sets stopFlag true
worker: sees updated true -> exits
```

Output `Red Green `, or any other prefix depending timing.

**Wraparound:** idx3 gives Yellow, next idx=(3+1)%4=0 -> Red again.

### 5.4 Eliminate every option

- A false: exactly four values not guaranteed.
- B false: exactly Red not guaranteed.
- C true: if worker prints, output follows ordered prefixes; may cycle.
- D true: stop request may be visible before first loop evaluation.

**Correct answers: C and D (source-marked).**

### 5.5 Practical correction to real code

Make `stopFlag` `volatile` or use AtomicBoolean. Otherwise a **nonterminating loop** is permitted (the source options do not discuss this subtlety). Also main method returning does **not** automatically kill a running non-daemon worker; program can continue running.

---

## 6. Original PYQ — 2026 Sep 13 ET, S30 Q22 (PDF page 9; MSQ)

**Question:** Consider the Java code given below. Choose the correct option(s).

```java
class DownloadMonitor implements Runnable {
    boolean stopRequested = false;
    String[] status = {"Starting", "Downloading", "Processing", "Finishing"};
    int index = 0;

    public void run() {
        while (!stopRequested) {
            System.out.print(status[index] + " ");
            index = (index + 1) % status.length;
        }
    }

    public void stopDownload() {
        stopRequested = true;
    }
}

public class DownloadStatus {
    public static void main(String[] args) throws InterruptedException {
        DownloadMonitor monitor = new DownloadMonitor();
        Thread t1 = new Thread(monitor);
        t1.start();
        monitor.stopDownload();
    }
}
```

**Original options:**

- **A.** The program will always generate the output: Starting Downloading Processing Finishing
- **B.** The program will always generate the output: Starting
- **C.** The output can be Starting or Starting Downloading or Starting Downloading Processing or Starting Downloading Processing Finishing and can also cycle back and start again.
- **D.** The program may not generate any output.

### 6.1 Question ka mental model

Even though class name is `DownloadMonitor`, ye Java **monitor / synchronized monitor** construct nahi hai. Sirf **class ka name** monitor hai. Isme koi `synchronized` nahi, koi `wait/notify` nahi, `volatile` bhi nahi. True monitor synchronization ko [Topic 09](Topic_09_Monitors_Wait_Notify_Producer_Consumer.md) mein padhenge.

### 6.2 Index trace

| Iteration | Before index | Printed | After index |
|---:|---:|---|---:|
| 1 | 0 | Starting | 1 |
| 2 | 1 | Downloading | 2 |
| 3 | 2 | Processing | 3 |
| 4 | 3 | Finishing | 0 |
| 5 | 0 | Starting | 1 |

Thread first scheduled after stop flag changed? => possible **no output**. Worker sees false for some checks? => one or multiple prefixes. Plain flag is unsafely published, so loop may also continue indefinitely.

### 6.3 All options reviewed

- **A wrong:** not always entire sequence.
- **B wrong:** not always first word alone.
- **C correct:** listed prefixes and cycles possible.
- **D correct:** zero output possible.

**Correct answers: C and D (source-marked).**

## 7. Four source questions are fundamentally the same

| Paper | Worker name | Sequence | Stop name | Correct source options |
|---|---|---|---|---|
| 2024 Apr28 S11 Q20 | Pattern | Sa, Ri, Ga, Ma, Pa | setStop | C,D |
| 2024 Sep01 S19 Q24 | Pattern | One, Two, Three, Four, Five | setStop | C,D |
| 2025 Aug31 S21 Q23 | SequencePrinter | Red, Green, Blue, Yellow | requestStop | C,D |
| 2026 Sep13 S30 Q22 | DownloadMonitor | Starting, Downloading, Processing, Finishing | stopDownload | C,D |

**What changed?** Names and array values only. **What stays same?** schedule uncertainty, `start` then stop, no volatile flag, prefix output, possible empty output.

## 8. Counterexamples that change the outcome

**Counterexample A — stop before `start`:**

```java
sp.requestStop();
thread.start();
```

The start call safely publishes prior changes; worker sees stop=true, prints nothing.

**Counterexample B — a properly synchronized stop loop:**

```java
private volatile boolean stopFlag;
```

Now cancellation visibility improved, but **how many prints before first observation** still scheduler dependent.

**Counterexample C — `Thread.sleep(100)` used:** Sleeping can delay threads but does not itself protect shared variables; you need appropriate visibility/ordering.

**Counterexample D — no `volatile`, program hangs:** Java can legally keep observing stale false in an unsynchronized busy loop. A correct answer in systems programming must warn about this, even if exam focuses on finite prefixes.

## 9. Mini exam checklist

1. Is stop flag `volatile`/atomic/guarded by monitor?
2. `stop()` call before `start()` or after?
3. Worker first loop condition checks which value?
4. Is printing order fixed *inside worker*?
5. Can zero prints happen? Can it cycle?
6. Can termination itself be unguaranteed?

**Next:** [Topic 06 — Lost updates and `join`](Topic_06_Lost_Updates_Increment_Join.md).
