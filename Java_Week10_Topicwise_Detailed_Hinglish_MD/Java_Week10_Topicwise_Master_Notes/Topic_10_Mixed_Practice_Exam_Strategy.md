# Topic 10 — Mixed Practice, Pattern Recognition and Unseen Questions

> **Learning goal:** PYQ mein **kaunsa concept use hoga** automatically identify karna; new-type concurrency code par confidently reasoning apply karna. Answers **all questions ke baad** diye hain.

## 1. A compact decision tree for any concurrency question

```text
Read Java question
      |
      v
Does code compile?
  | NO -> compile-error explanation
  | YES
      v
How many threads? Is Thread.start() used or only run()?
      |
      v
What is shared? static / same object / same array?
      |
      v
Is there a happens-before/lock relation?
      |
      +-- join: caller waits for worker completion
      +-- synchronized same monitor: mutual exclusion for protected code
      +-- volatile: visibility + ordering for that field
      +-- AtomicInteger: atomic updates
      +-- wait/notify: condition coordination on monitor
      +-- none: scheduler/race/visibility risk
      |
      v
What does question ask?
  |-- exact output
  |-- all possible outputs
  |-- first/last statement
  |-- which fix makes it deterministic
  |-- error or deadlock
      |
      v
Build explicit timeline -> eliminate each option
```

## 2. Match the source's 9 PYQs to just 3 patterns

| Pattern | PDF page and question | Core action | Main trap |
|---|---|---|---|
| Shared conditional arithmetic | p1 S05 Q6 | `*2`, `*3` | main print before workers |
| Shared conditional arithmetic | p2 S07 Q4 | `+3`, `*2` | initial/intermediate outcomes |
| Shared conditional arithmetic | p5 S14 Q2 | `-3`, `-2` | condition read != arithmetic read |
| Immediate stop request | p3 S11 Q20 | Sa Ri Ga ... | prefix/no output |
| Immediate stop request | p4 S19 Q24 | One Two Three ... | prefix/cycle/no output |
| Immediate stop request | p7 S21 Q23 | Red Green Blue ... | prefix/no output + visibility |
| Immediate stop request | p9 S30 Q22 | Starting Downloading ... | name `Monitor` isn't actual lock |
| Shared increments + join | p6 S20 Q2 | 2 × 1000 `++` | join doesn't make updates atomic |
| Shared increments + join | p8 S29 Q15 | 2 × 1000 `++` | identical algorithm under renamed classes |

**Important:** User-supplied PDF mein **9 complete indexed PYQs** hain, but several are **variations** of same 3 algorithms. Notes keep **all 9 full code + options**, not only one representative.

## 3. Exam vocabulary — wording matters

- **Always:** every legal execution must satisfy it. One counterexample makes it false.
- **Never:** not a single legal execution can produce it. One valid trace makes it false.
- **Can/may:** at least one legal schedule is sufficient.
- **Must:** requires a guarantee backed by program ordering/synchronization.
- **MSQ:** all true choices, not just one. Prove/disprove each independently.

A source saying “any number between” often describes a broad intended range, not necessarily a formal proof that every number is attainable on every machine. Avoid promising a particular schedule in real production systems.

## 4. Unseen practice set — attempt independently

### Question 1 — Difference between `run()` and `start()`

```java
Thread t = new Thread(() -> System.out.print("X"));
t.run();
System.out.print("Y");
```

What prints? Why?

### Question 2 — `start()` timing

```java
Thread t = new Thread(() -> System.out.print("X"));
t.start();
System.out.print("Y");
```

Can `YX` print? Can `XY` print?

### Question 3 — `join()` timing

```java
Thread t = new Thread(() -> System.out.print("X"));
t.start();
t.join();
System.out.print("Y");
```

Does `YX` remain possible?

### Question 4 — Lost update with mini counter

```java
static int count = 0;
// T1 does count++ once
// T2 does count++ once
// main joins both and prints count
```

Can answer1? Can answer2? Is0 normally possible in the standard interleaving explanation?

### Question 5 — `volatile` alone

```java
static volatile int count = 0;
// T1 + T2 each execute count++
```

Does volatile guarantee2?

### Question 6 — Correct stop logic

```java
class Task implements Runnable {
    volatile boolean done = false;
    public void run() {
        while (!done) { /* finite work each iteration */ }
    }
}
```

Main sets `done=true` after start. Is exact number of iterations guaranteed? What property improved?

### Question 7 — Wrong monitor

```java
Object a = new Object();
Object b = new Object();
synchronized (a) {
    b.notify();
}
```

What goes wrong?

### Question 8 — `wait` vs `sleep`

Thread owns `lock`, then executes `lock.wait()`; is lock released? Replace with `Thread.sleep(1000)`; released?

### Question 9 — `AtomicInteger` method

```java
AtomicInteger n = new AtomicInteger(7);
System.out.print(n.getAndIncrement() + "," + n.get());
```

What prints?

### Question 10 — two different synchronized objects

```java
class Shared {
    static int count;
    synchronized void inc() { count++; }
}
Shared a = new Shared();
Shared b = new Shared();
// t1 uses a.inc(), t2 uses b.inc()
```

Guaranteed race-free? Why?

### Question 11 — test-and-set

Atomic `getAndSet(true)` on a flag initially false. Thread A calls first, Thread B second. What do they receive?

### Question 12 — Critical section check-then-act

```java
if (balance >= 100) {
    synchronized (lock) { balance -= 100; }
}
```

Is this race-free if all threads perform same code? Which line must move?

### Question 13 — `Thread` run twice

```java
Thread t = new Thread(() -> {});
t.start();
t.start();
```

Compile error or runtime error? Which exception?

### Question 14 — `notifyAll` guarantee

Two threads waiting on one monitor. A thread calls `notifyAll()` inside synchronized block. Must both waiters execute their critical code immediately?

### Question 15 — Counter case with no join

Two worker threads attempt 1000 increments each, but main prints immediately after `.start()`. Can print0 even though both will eventually finish? Why?

---

## 5. Worked answer key — step by step

**A1.** `XY`. Direct `.run()` is an ordinary same-thread method call. First X printed, method returns, then Y.

**A2.** Both `XY` and `YX` possible. `.start()` does not block until worker completes; main and worker scheduling variable.

**A3.** `XY` required (assuming normal completion): `join` ensures worker's X print occurs before main's Y print. `YX` not possible.

**A4.** 1 or2 possible. Two reads can both see0 and both write1 => lost update. Serial updates =>2. Main after joins doesn't print initial0 in standard execution.

**A5.** No. `volatile` makes individual accesses visible/ordered but `++` still read+add+write, so both can read0 and both store1.

**A6.** No exact loop iteration count guarantee. `volatile` improves stop visibility/happens-before; cannot control thread scheduling or guarantee instantaneous stopping.

**A7.** `IllegalMonitorStateException`: thread owns `a` lock, not `b` lock; calling `b.notify()` requires owning `b` monitor.

**A8.** `lock.wait()` releases the monitor while waiting; `Thread.sleep` does not release held monitor.

**A9.** `7,8`. `getAndIncrement` returns old value7 and atomically changes stored to8; `get` reads8.

**A10.** No. The instance synchronized methods lock different `this` objects (`a` and `b`), so static `count` update remains race-prone.

**A11.** A gets false and acquires, B gets true and must wait/retry. Because getAndSet is atomic, both cannot observe false simultaneously.

**A12.** Unsafe. Both threads can check balance100 before either deducts. Put **both the check and subtraction inside same lock**:

```java
synchronized (lock) {
    if (balance >= 100) balance -= 100;
}
```

**A13.** Runtime `IllegalThreadStateException`. Same thread object cannot be started twice.

**A14.** No. `notifyAll` wakes contenders but they must reacquire monitor; no immediate execution guarantee; correct code checks predicate in while loop.

**A15.** Yes. Main may print before either worker begins. `start()` does not wait, unlike `join()`.

## 6. One-page revision table

| You see this syntax | Immediately think | What not to conclude |
|---|---|---|
| `Thread t = new Thread(task)` | NEW object | thread already running |
| `t.start()` | asynchronous execution | worker finishes first |
| `t.run()` | ordinary call | new worker automatically spawned |
| `t.join()` | caller waits for finish | `count++` atomic |
| `static int x` shared by workers | one variable | one update per worker automatically preserved |
| `if(x...) x=x+...` | separate condition/read/write | one indivisible operation |
| `volatile boolean stop` | visibility/ordering | exact scheduling |
| `volatile int x; x++` | visibility only | atomic increment |
| `synchronized(this)` | lock current object | locks all objects or all class instances |
| `static synchronized` | class-level monitor | magically covers unguarded writes |
| `AtomicInteger.incrementAndGet` | atomic increment | whole multi-field transaction |
| `testAndSet`/`getAndSet(true)` | atomic acquisition primitive | fair, efficient blocking |
| `obj.wait()` | release obj lock + wait | same as `sleep()` |
| `obj.notifyAll()` | signal all waiters | they run instantly |

## 7. Beyond the source — how to revise efficiently

- **Day 1:** Topic01–03; trace source Q1,Q2,Q5 three times without answers.
- **Day 2:** Topic04–05; trace four stop-flag PYQs, identify zero print case + visibility caveat.
- **Day 3:** Topic06–08; produce lost-update timeline, implement lock and AtomicInteger fixes, test test-and-set.
- **Day 4:** Topic09; trace one-slot producer–consumer and compare wait/sleep.
- **Day 5:** Solve all 15 new practice problems, then repeat incorrect ones.

**Revision principle:** `always` statement prove karna difficult, but `always` ko wrong prove karne ke liye **one valid counterexample schedule** enough hai.
