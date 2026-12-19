# Topic 08 — Test-and-Set, Compare-and-Swap (CAS), Spinlocks and Atomics

> **Learning goal:** *Test-and-set* naam ka hardware-level synchronization concept **exactly** samjho. Atomicity kis problem ko solve karti hai, race-free locking kaise hoti hai, spinlocks ke limitations, and Java `AtomicBoolean` / `AtomicInteger` ka relation.
>
> **Source mapping:** Week 10 syllabus includes **Test and set**. Uploaded 9-page PDF mein direct test-and-set PYQ nahi hai; is lesson ke code and exercises **new teaching material** hain.

## 1. Problem: naive Boolean lock unsafe hai

```java
boolean locked = false;

// Wrong mutual-exclusion attempt by two threads:
if (!locked) {
    locked = true;
    // critical section
    locked = false;
}
```

Issue: two threads **both see false** before either writes true.

```text
T1: read locked=false
T2: read locked=false
T1: locked=true  -> enters
T2: locked=true  -> also enters!  [MUTUAL EXCLUSION BROKEN]
```

Thus mere flag check + assignment independent steps cannot make lock.

## 2. What test-and-set means (atomic operation)

**Test-and-set** ek atomic read-and-write primitive hai. Conceptually:

```text
atomicTestAndSet(flag):
    old = flag
    flag = true
    return old
```

**Critical word: atomic**. Kisi doosre thread ko operation ke beech ke incomplete state ko observe/modify karne ka chance nahi milta.

When `flag=false`:

- First calling thread receives `old=false`, and sets true => wins lock.
- Second receives `old=true`, so must wait.

### Truth table

| Before atomic operation | Returned old value | Flag after | Meaning |
|---|---|---|---|
| false | false | true | Successfully acquired |
| true | true | true | Already locked; try again |

Atomicity is **not** same as a language's `volatile` ordinary read/write pair.

## 3. Spinlock — busy waiting

Conceptual algorithm:

```text
while (testAndSet(lock) == true) {
    // spin: repeatedly try
}
// only winning thread enters critical section
criticalWork();
lock = false; // release with proper memory semantics
```

**Spin** means CPU repeatedly checking, not sleeping. Useful if lock is held for very short time in low-level systems; wasteful if long wait. Memory ordering/atomic primitives must be correct. Real Java production code generally prefer established `java.util.concurrent` utilities.

## 4. Java analogue with `AtomicBoolean.getAndSet()`

```java
import java.util.concurrent.atomic.AtomicBoolean;

class SpinLock {
    private final AtomicBoolean busy = new AtomicBoolean(false);

    public void lock() {
        while (busy.getAndSet(true)) {
            Thread.onSpinWait(); // a hint, not correctness requirement
        }
    }

    public void unlock() {
        busy.set(false);
    }
}
```

**Teaching demonstration only:** A simplistic spinlock is not reentrant, fair, interrupt-friendly, or robust like a standard `Lock`. If owner throws before unlocking, other threads may spin forever. Prefer `ReentrantLock` / `synchronized` for normal Java application code.

Use in a disciplined try/finally:

```java
lock.lock();
try {
    // protected shared-state update
} finally {
    lock.unlock();
}
```

## 5. CAS — Compare-And-Set

```text
compareAndSet(expected, update):
    if current == expected (atomically):
        set current = update
        return true
    else:
        return false
```

Difference from test-and-set:

- **Test-and-set:** set to true, return old value.
- **CAS:** only set if current expected matches; return success/failure.

### Java demo

```java
import java.util.concurrent.atomic.AtomicInteger;
AtomicInteger counter = new AtomicInteger(5);
System.out.println(counter.compareAndSet(5, 8)); // true
System.out.println(counter.get());                // 8
System.out.println(counter.compareAndSet(5, 9)); // false
System.out.println(counter.get());                // 8
```

**Dry run table:**

| Operation | Expected | Actual before | Success | After |
|---|---:|---:|---|---:|
| CAS(5,8) | 5 | 5 | true | 8 |
| CAS(5,9) | 5 | 8 | false | 8 |

## 6. AtomicInteger vs ordinary `int`

```java
AtomicInteger a = new AtomicInteger(0);
System.out.println(a.incrementAndGet()); // 1
System.out.println(a.getAndIncrement()); // prints 1; a becomes 2
System.out.println(a.get());             // 2
```

| Method | Return value | New stored value (from x) |
|---|---|---|
| `get()` | x | x |
| `set(y)` | void | y |
| `incrementAndGet()` | x+1 | x+1 |
| `getAndIncrement()` | x | x+1 |
| `addAndGet(n)` | x+n | x+n |
| `getAndAdd(n)` | x | x+n |
| `compareAndSet(x,y)` | true (if equals) | y |

These atomic methods help solve Week 10 `count++` race problems.

## 7. How CAS retries produce an atomic increment

Simplified pseudocode:

```java
while (true) {
    int old = counter.get();
    int next = old + 1;
    if (counter.compareAndSet(old, next)) {
        break;
    }
}
```

Two threads start at old0:

```text
T1 reads0 -> CAS(0,1) succeeds -> counter=1
T2 reads0 -> CAS(0,1) fails    -> reads1 -> CAS(1,2) succeeds
```

Result2, no lost update.

**Important:** Actual JDK implementation may use specialized JVM intrinsics, but atomicity guarantee is what matters.

## 8. Is CAS same as a monitor?

No.

- CAS is a **single atomic conditional update**.
- Monitor / synchronized protects an **entire critical section**, allowing a group of statements to execute with mutual exclusion.
- AtomicInteger can support lock-free counter design. For several related fields requiring one transaction, monitor/lock or more advanced coordination may be simpler.

## 9. Advanced awareness — ABA and fairness

CAS checking value can face **ABA problem**: state changes A→B→A, so expected A matches even though changes occurred. `AtomicStampedReference` can track a version to detect this pattern. Not necessary for Week10 basic PYQs, but helps when new test-and-set/CAS variations appear.

Spinlock may cause **starvation** under contention; no fairness guarantee in basic test-and-set.

## 10. New practice questions and answers

**Q1:** Two threads both execute `if (!flag) flag=true` on shared ordinary boolean. Guaranteed mutual exclusion? **No.** Both may read false.

**Q2:** `getAndSet(true)` returns false. Did thread obtain lock? **Yes**, false was old state.

**Q3:** `compareAndSet(4,9)` on value7 returns? **false**, value remains7.

**Q4:** `AtomicInteger x=5; x.getAndIncrement()` returns? **5**, stored becomes6.

**Q5:** Does `volatile boolean locked` make `if(!locked){locked=true;}` atomic? **No**. Volatile accesses are individual; check-and-set needs atomic primitive.

**Q6:** Is spinlock ideal for long-running I/O inside critical section? **Generally no**, busy-wait wastes CPU. Use blocking coordination/locks.

**Next:** [Topic 09 — Java Monitors and wait/notify](Topic_09_Monitors_Wait_Notify_Producer_Consumer.md).
