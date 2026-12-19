# Topic 09 — Visibility, volatile, Atomicity aur Advanced Thread Traps

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 0 sourced entries: No direct Week 11 PYQ (syllabus theory + original practice).

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. Four properties ko alag rakho

| Property | Meaning | Tool |
|---|---|---|
| Mutual exclusion | Ek time ek owner critical section mein | `synchronized`, `ReentrantLock` |
| Visibility | Ek thread ke writes doosre ko reliable dikhna | `volatile`, locks, `join` |
| Atomicity | Update read+write split na ho | `AtomicInteger`, lock |
| Ordering | A action B se pehle visible ho | Happens-before, `join` |

`volatile int count; count++;` still race-prone. `AtomicInteger.incrementAndGet()` atomic hai. `join` only completion/visibility after termination deta hai, concurrent increments pe lost updates solve nahi karta.

## 2. Happens-before intuition

`Thread.start()` call ke pehle main ke writes worker ko visible honge. Worker ke actions us thread ko `join()` successfully karne wali thread ke post-join actions se pehle happen-before hote hain. `synchronized` unlock/next acquire of same monitor bhi ordering guarantee karta hai.

## 3. Shared lock must match

```java
Object a = new Object(), b = new Object();
synchronized (a) { /* writes x */ }
synchronized (b) { /* reads x */ } // different monitor: no mutual exclusion
```

## 4. Check-then-act trap

```java
if (balance >= 10) balance -= 10;
```

Two threads check simultaneously ho sakte hain. Agar requirement **balance never negative**, poora check+subtraction same lock mein chahiye. Collections thread-safe hone se arbitrary multi-step business operation automatically atomic nahi ban jaata.

## 5. Thread state vs actual output

Ek thread ka `start()` call ho chuka matlab woh finish ho gaya aisa nahi; `sleep(1)` dusre thread ko finish karva dega aisa bhi nahi. Real code mein deterministic results ke liye `join`, locks, atomics ya higher-level concurrency primitives choose karo.

**Counterexample:** `CountDownLatch` se worker completion signal karne par busy-spin aur guessed sleep timings ki zaroorat kam padti hai.


## 6. `volatile` kya solve karta hai, kya nahi?

```java
class Worker implements Runnable {
    private volatile boolean stop;
    public void requestStop() { stop = true; }
    public void run() {
        while (!stop) doUnitOfWork();
    }
    private void doUnitOfWork() { /* work */ }
}
```

Stop flag ke updates visible hone mein `volatile` help karta hai. Lekin if thread blocked in `wait()` or I/O, flag read ho hi nahi raha; interruption/wakeup additional needed ho sakta hai.

`volatile int total; total++;` lost update still possible: volatile read aur write individually visible operations hain, whole read+add+write atomic nahi.

## 7. AtomicInteger vs synchronized vs ReentrantLock

| Requirement | Typical tool |
|---|---|
| Atomic one-number increment | `AtomicInteger.incrementAndGet()` |
| Complex resource invariant across many fields | `synchronized` or `ReentrantLock` |
| Cooperative stop visibility | `volatile boolean` + interruption when needed |
| Wait until result ready | `Thread.join`, `CountDownLatch`, Future, blocking queues |
| Concurrent map updates | `ConcurrentHashMap.compute/merge` |

**Unseen-case drill:** Two workers do `volatileCount++` 1000 times each and main joins both. `2000` guaranteed? **No**, volatile doesn't eliminate lost increments. If `AtomicInteger` used, then `2000` guaranteed (assuming no other operations/errors).


---

## Original PYQ coverage

Is sub-topic ka direct question supplied Week 11 bank mein nahi mila. Upar ki theory **supplementary syllabus teaching** hai; invented PYQ nahi.


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
