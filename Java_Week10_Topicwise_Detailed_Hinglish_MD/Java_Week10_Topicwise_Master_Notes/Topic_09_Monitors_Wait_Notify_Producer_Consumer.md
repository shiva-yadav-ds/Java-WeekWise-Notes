# Topic 09 — Monitors, `wait()`, `notify()`, `notifyAll()` and Producer–Consumer

> **Learning goal:** Monitor kya hai, lock kab acquire/release hota hai, `wait()` vs `sleep()` mein exact difference, `notify()` kya guarantee karta hai, aur producer–consumer safely kaise coordinate karte hain.
>
> **Source mapping:** Week 10 syllabus includes *Monitors*. Original 9 PYQs don't directly test `wait/notify`, so examples here are clearly marked **new concept-teaching examples**.

## 1. Problem: locking alone is not always enough

Suppose ek producer data generate karta hai aur consumer use process karta hai.

- Buffer empty hai toh consumer ko **wait** karna chahiye, repeatedly burn CPU nahi.
- Buffer full hai toh producer ko **wait** karna chahiye, overwrite nahi.
- Jab state change ho, waiting thread ko **signal** milna chahiye.

**Mutual exclusion** ensures one at a time update. **Coordination** ensures thread starts only when required condition satisfied. Monitor concept both needs ko organize karta hai.

## 2. Monitor — what exactly is it?

Java mein every object has an **intrinsic monitor lock** used by `synchronized`. `Object.wait()/notify()/notifyAll()` are condition-wait operations associated with that monitor.

```text
One shared object monitor
┌────────────────────────────────────────┐
│ intrinsic lock                         │
│ protected state (e.g. hasData, value)  │
│ wait set: threads waiting for signal   │
└────────────────────────────────────────┘
```

**Don't confuse:** A class named `DownloadMonitor` (source PYQ) is not automatically a synchronized monitor. The keyword `synchronized` and correct sharing/locking determine monitor use, not the class name.

## 3. `synchronized (obj)` and intrinsic lock

```java
Object lock = new Object();
synchronized (lock) {
    // only one owner of lock at a time
}
```

Other thread trying to enter same monitor waits in `BLOCKED` state until monitor available.

**Key requirement:** `wait()`, `notify()`, `notifyAll()` must be called while owning the **same object's monitor**, otherwise `IllegalMonitorStateException`.

## 4. `wait()` — release lock and become waiting

```java
synchronized (lock) {
    lock.wait();
}
```

Sequence:

1. Thread enters synchronized, acquires `lock`.
2. It calls `lock.wait()`.
3. **Releases lock** and moves to waiting state.
4. Another thread acquires lock and modifies state.
5. Another thread calls `lock.notify()` / `notifyAll()` while holding lock.
6. Waiting thread becomes eligible to reacquire lock; it must obtain monitor again before returning from `wait()`.

**Important:** `notify` does **not** immediately transfer lock or force thread to run. Signalling thread typically retains monitor until it exits `synchronized`.

## 5. `sleep()` vs `wait()` — comparison table

| Property | `Thread.sleep(ms)` | `obj.wait()` |
|---|---|---|
| Class | Thread (static method) | Object instance method |
| Main use | timed pause | coordination/condition wait |
| Requires owning monitor? | No | Yes |
| Releases monitor held? | **No** | **Yes**, releases specified object's monitor |
| Return condition | time expires / interrupt | notified / timeout / spurious wakeup / interrupt |
| Exception | InterruptedException | InterruptedException |
| Which thread pauses | current calling thread | current calling thread |

**Counterexample:** If thread sleeps 2s while holding synchronized lock, other worker cannot acquire it for those 2s. If it calls `wait`, monitor is released.

## 6. Why always use a `while` around wait?

Correct pattern:

```java
synchronized (lock) {
    while (!condition) {
        lock.wait();
    }
    // safe to act now (under lock)
}
```

Wrong:

```java
synchronized (lock) {
    if (!condition) lock.wait();
    // may continue when condition is false!
}
```

**Reasons for while:**

- **Spurious wakeups** permitted: wait may return without notify.
- Another thread may consume resource before this thread reacquires monitor.
- `notifyAll` awakens multiple waiters with different predicates.

The condition must be rechecked after reacquiring monitor.

## 7. Producer–consumer: one-slot buffer (complete runnable example)

```java
class OneSlot {
    private int value;
    private boolean full = false;

    public synchronized void put(int n) throws InterruptedException {
        while (full) {
            wait();
        }
        value = n;
        full = true;
        notifyAll();
    }

    public synchronized int take() throws InterruptedException {
        while (!full) {
            wait();
        }
        int answer = value;
        full = false;
        notifyAll();
        return answer;
    }
}
```

**Why these fields?**

- `value`: actual stored item.
- `full`: condition/predicate controlling producer and consumer.
- `synchronized`: protects both together.
- `wait`: releases monitor while waiting for state to change.
- `notifyAll`: signals waiting threads to recheck state.

### Detailed trace (consumer arrives first)

| Step | Consumer thread | Producer thread | `full` | Monitor |
|---:|---|---|---|---|
| 1 | enters `take`, acquires lock | | false | Consumer |
| 2 | `while(!full)` true, invokes wait | | false | released |
| 3 | waiting | enters `put(42)`, acquires | false | Producer |
| 4 | waiting | sets value=42, full=true | true | Producer |
| 5 | waiting/woken | calls notifyAll; exits synchronized | true | released |
| 6 | reacquires, rechecks `!full` false | | true | Consumer |
| 7 | reads42, sets full=false, notifies, returns42 | | false | released |

Correctly moves one item without busy waiting.

### Opposite schedule (producer first)

Producer puts42 and exits. Consumer later calls `take` and returns42 immediately, no wait needed. Same correct result.

## 8. `notify()` vs `notifyAll()`

- `notify()` wakes **one arbitrary** waiting thread on the monitor.
- `notifyAll()` wakes **all** waiters; each must compete to reacquire monitor, and recheck condition.
- Neither chooses exact next running thread nor guarantees fairness.

With multiple producers/consumers and conditions, `notifyAll` is simpler and often safer for correctness. For advanced efficient coordination, separate `Condition`s with `ReentrantLock` can be used.

## 9. Common runtime errors and traps

### Calling wait outside synchronized

```java
Object lock = new Object();
lock.wait(); // IllegalMonitorStateException (also handle InterruptedException)
```

The call is illegal because current thread doesn't own `lock` monitor.

### Calling wait on wrong object

```java
synchronized (lockA) {
    lockB.wait(); // doesn't own lockB monitor
}
```

Owning `lockA` does not grant ownership of `lockB`.

### Waiting without signal

```java
synchronized (lock) {
    lock.wait();
}
```

Without signal, timeout, interruption or spurious wakeup, a thread may remain waiting. This is a **liveness problem**.

### Lost notification mistake

Do not use `notify()` as a substitute for a durable condition. If signal happens **before** a thread waits, the signal isn't stored for later; use state flag + while loop.

## 10. Monitor vs test-and-set vs `volatile`

| Need | Suitable primitive | Explanation |
|---|---|---|
| Single Boolean stop request | `volatile boolean` / AtomicBoolean | visibility/cancellation |
| Atomic counter increment | `AtomicInteger` or lock | no lost updates |
| Several related fields in one transaction | `synchronized`/Lock | full critical-section mutual exclusion |
| Wait for condition without CPU spinning | monitor wait/notify or blocking queue | coordination |
| Primitive low-level acquisition | atomic test-and-set/CAS | build lock/lock-free algorithms |

A monitor combines lock and condition waiting; CAS is a low-level atomic update.

## 11. Exam-style new questions with reasoning

**Q1.** Thread A in `synchronized(lock)` calls `Thread.sleep(500)`. Can B acquire same lock during the sleep? **No**.

**Q2.** A in `synchronized(lock)` calls `lock.wait()`. Can B acquire the lock now? **Yes**, wait releases it.

**Q3.** `obj.notifyAll()` without synchronized on obj: exception? **IllegalMonitorStateException**.

**Q4.** `while (!ready) lock.wait();` ke badle `if` kyun unsafe? **Condition can be false after wakeup**, including spurious wakeup.

**Q5.** `notify` instantly runs awakened thread? **No**. It must reacquire monitor.

**Q6.** A monitor and a class named `DownloadMonitor` same meaning? **No**. Name doesn't imply locking.

**Q7.** Consumer waits while buffer empty; producer writes value then notifyAll **under same lock**. What happens after consumer reacquires? It checks condition again, then consumes value.

## 12. Follow-on learning

`BlockingQueue` from `java.util.concurrent` implements common producer–consumer coordination more safely and conveniently, e.g. `ArrayBlockingQueue`. For Week 10 exam, understand monitor mechanism **first**, then library abstraction.

**Next:** [Topic 10 — Master practice and pattern recognition](Topic_10_Mixed_Practice_Exam_Strategy.md).
