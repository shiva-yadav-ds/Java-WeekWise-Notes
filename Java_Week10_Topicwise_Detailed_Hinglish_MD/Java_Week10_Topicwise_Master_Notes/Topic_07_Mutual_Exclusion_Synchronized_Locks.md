# Topic 07 — Mutual Exclusion, Critical Sections, `synchronized` and Locks

> **Learning goal:** Data race ko fix karne ka correct reasoning seekhna: *critical section* identify karna, **which lock protects which data**, `synchronized` object vs class monitor, deadlock and lock visibility guarantees.
>
> **Source mapping:** Week 10 syllabus explicitly includes *mutual exclusion*. Uploaded 9-question PDF mein direct `synchronized` PYQ nahi hai; is chapter ke runnable examples **new teaching examples** hain, original source PYQs nahi.

## 1. Why mutual exclusion exists

Two people ek bank balance modify karte hain. Agar dono same time balance read karke independently update kar dein, ek transaction lost ho sakta hai. Hume kuch part **one at a time** execute karna hai.

**Critical section:** Code touching shared state for which concurrent interference would break correctness.

**Mutual exclusion:** At most **one thread at a time** enters a particular protected critical section.

```text
Thread A ──[ acquire lock ]── update balance ──[ release lock ]──
Thread B ───────────── waiting ───────────────[ acquire ]── update
```

## 2. Java `synchronized` — first runnable example

```java
class SafeCounter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int value() {
        return count;
    }
}
```

For two worker threads using **same SafeCounter object**, `increment()` executes one at a time. Inside block read-modify-write is protected by same object's intrinsic lock.

### Step-by-step lock trace

| Time | Worker A | Worker B | count |
|---|---|---|---:|
| 1 | acquires counter lock | waits | 0 |
| 2 | read0, write1 | waits | 1 |
| 3 | releases lock | acquires lock | 1 |
| 4 | | read1, write2 | 2 |

No lost update.

## 3. Two ways to write synchronized

**Method form:**

```java
public synchronized void increment() { count++; }
```

Equivalent lock intent to:

```java
public void increment() {
    synchronized (this) {
        count++;
    }
}
```

**Block form with private lock object:**

```java
class Account {
    private final Object lock = new Object();
    private int balance = 0;

    void deposit(int amount) {
        synchronized (lock) {
            balance += amount;
        }
    }
}
```

**Why private lock?** External code cannot accidentally acquire your internal lock and disrupt your code as easily.

## 4. Most important rule: **same lock** required

```java
class Unsafe {
    static int shared;
    synchronized void inc() { shared++; }
}

Unsafe a = new Unsafe();
Unsafe b = new Unsafe();
// worker1 calls a.inc(); worker2 calls b.inc();
```

`a` and `b` different objects. Each synchronized instance method locks its own `this`. **Static shared variable is not protected by a common lock.**

### Correct version for static data

```java
class Fixed {
    static int shared;
    static synchronized void inc() { shared++; }
}
```

Static synchronized acquires lock of `Fixed.class` Class object.

**Another correct version:**

```java
synchronized (Fixed.class) {
    Fixed.shared++;
}
```

## 5. `synchronized` provides more than atomicity

Java synchronized monitor entry/exit also establish **happens-before** visibility for access guarded with same monitor lock. It helps:

- **Mutual exclusion:** only one synchronized owner at a time.
- **Visibility:** writes before unlock become visible to later lock on same monitor.
- **Ordering:** ordering relation across releases/acquires.

**Caution:** Lock protects code following locking protocol. A thread that accesses same shared field **without lock** can still race with protected code.

## 6. Reentrancy — lock same thread dobara le sakta hai

```java
class Example {
    synchronized void outer() {
        inner();
    }
    synchronized void inner() {
        System.out.println("OK");
    }
}
```

`outer()` holds this object's lock; `inner()` also needs same lock. Java intrinsic monitors are **reentrant**—same thread can re-acquire it. Otherwise this simple method nesting would deadlock.

## 7. Atomicity vs critical-section size

```java
synchronized (lock) { balance = balance + 100; }
synchronized (lock) { balance = balance - 50; }
```

Each individual update guarded, but the *pair* is **not one transaction**; another thread can execute between them. If both operations must be indivisible as a pair, use **one surrounding synchronized block**.

**Counterexample:** `if (balance >= 50)` outside lock followed by locked subtraction is unsafe check-then-act:

```java
if (balance >= 50) {          // not locked
    synchronized(lock) {
        balance -= 50;
    }
}
```

Two threads both may see `balance=50` and each deduct50 -> -50. Correct fix: put **check and deduction in same lock**.

## 8. Deadlock — mutual waiting

```java
Object lockA = new Object();
Object lockB = new Object();

// Thread 1
synchronized (lockA) {
    synchronized (lockB) { /* work */ }
}
// Thread 2
synchronized (lockB) {
    synchronized (lockA) { /* work */ }
}
```

If T1 holds A and waits B, T2 holds B and waits A => **deadlock**. Common prevention: everyone acquires locks in **same global order** (e.g. A then B).

Definitions:

- **Deadlock:** cycle of threads waiting on locks indefinitely.
- **Starvation:** one thread repeatedly denied progress.
- **Livelock:** threads active but collectively make no progress.

## 9. Runnable solved example (new, not PYQ)

```java
class Counter {
    int value;
    synchronized void inc() { value++; }
}
public class SafeDemo {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();
        Thread t1 = new Thread(() -> {
            for (int i=0; i<1000; i++) c.inc();
        });
        Thread t2 = new Thread(() -> {
            for (int i=0; i<1000; i++) c.inc();
        });
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.println(c.value);
    }
}
```

### Step-by-step

1. Both refer to **same** `Counter c`.
2. `inc()` locks `c` monitor.
3. At most one worker inside increment at a time.
4. Each completes1000 increments with no overlap of read-modify-write critical section.
5. Both `join` calls complete and main sees final state.
6. Output **2000**, guaranteed under normal execution.

## 10. Wrong-pattern counterexamples

| Incorrect belief | Why wrong |
|---|---|
| `volatile int counter; counter++;` is atomic | volatile doesn't combine read+write |
| `join` prevents races between workers | join waits in the caller; workers still overlap |
| every `synchronized` method shares one lock | object instance methods have different monitors if objects differ |
| `Thread.sleep()` releases monitor | sleep does **not** release monitor |
| a synchronized reader is safe if writers never lock | same locking discipline needed |
| `synchronized(this)` inside two distinct objects protects one static value | different locks |

## 11. Practice questions (new) — try before answers

**Q1:** Two distinct instances call `synchronized void inc()` updating a static field. Is shared update protected?

**Q2:** A class uses `static synchronized` increment. Which monitor lock?

**Q3:** `synchronized(lock)` surrounds `if(balance>=50) balance-=50;`. Is check-then-act atomic to threads using same lock?

**Q4:** A thread owns monitor `obj`. Can it invoke another synchronized method on same `obj`?

**Q5:** Does `Thread.sleep()` inside synchronized release monitor?

### Answers with reasoning

- **Q1:** No. `this` differs across instances.
- **Q2:** Class monitor, e.g. `Counter.class`.
- **Q3:** Yes, if every contender uses the same lock.
- **Q4:** Yes, Java intrinsic locks are reentrant.
- **Q5:** No. `Object.wait()` releases the monitor, but `sleep` doesn't.

**Next:** [Topic 08 — Test-and-Set and CAS](Topic_08_Test_And_Set_CAS_Atomic_Variables.md).
