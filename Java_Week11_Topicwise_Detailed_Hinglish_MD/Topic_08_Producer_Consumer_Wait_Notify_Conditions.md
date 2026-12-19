# Topic 08 — Monitors, wait(), notifyAll(), Condition aur Producer–Consumer

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 0 sourced entries: No direct Week 11 PYQ (syllabus theory + original practice).

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. `synchronized` mutual exclusion deta hai, lekin waiting condition ka kya?

Producer-consumer mein queue empty hone par consumer ko wait karna hai. `while(empty) {}` lock ke andar karoge toh producer lock hi nahi le paayega! Isliye Java monitors mein `wait()` hai jo monitor lock release karta hai.

```java
class Box {
    private int value;
    private boolean full;
    synchronized void put(int v) throws InterruptedException {
        while (full) wait();
        value = v; full = true; notifyAll();
    }
    synchronized int take() throws InterruptedException {
        while (!full) wait();
        int x = value; full = false; notifyAll(); return x;
    }
}
```

## 2. Trace table

| Event | `full` | Consumer/producer effect |
|---|---:|---|
| Initially | false | Consumer `wait` → releases lock |
| Producer puts 25 | true | `notifyAll()` wakes waiters |
| Consumer reacquires | true | Reads 25; sets false |
| Next producer | false | Can put again |

## 3. Why `while`, not `if`?

Spurious wake-ups possible, ya notify ke baad kisi **different** consumer ne value le li. Always condition dobara check karna chahiye. `wait()`/`notifyAll()` **same object's monitor** ke andar invoke karo, nahi toh `IllegalMonitorStateException`.

## 4. Java `Condition` equivalent

With `ReentrantLock`, `condition.await()` lock release + wait karta hai; `signalAll()` waiting parties signal karta hai. Unlike `wait/notifyAll`, Conditions can use multiple wait queues per lock.

## 5. Thread-safe collection ka higher-level solution

`BlockingQueue<Integer> q = new ArrayBlockingQueue<>(1)` ka `put`/`take` required waiting internally manage karta hai—manual wait/notify ka boilerplate kam, bugs bhi kam.

## 6. Related exam patterns

Given Week 11 PYQ mostly synchronized and collection iteration par hain. Is chapter ke producer-consumer examples **supplementary conceptual teaching** hain, original PDF ke PYQs ka fake transcription nahi.


## 7. Three everyday coordination mistakes

**Mistake A: busy-waiting inside lock**

```java
synchronized (box) {
    while (!box.isReady()) { }
}
```

Producer ko same `box` lock chahiye toh producer kabhi ready set hi nahi kar paayega. Use `box.wait()` inside condition loop: lock temporarily release hota hai.

**Mistake B: if instead of while around `wait()`**

```java
synchronized (box) {
    if (!ready) box.wait();
    useResource(); // may no longer be ready after waking
}
```

Spurious wakeup aur competing consumers ki wajah se resuming ka matlab ready state guarantee nahi. **Always while**.

**Mistake C: mixing two different locks**

Consumer waits on `queue`, but producer notifies `otherLock`; no useful coordination. Shared monitor identity must match for `wait/notifyAll`.

## 8. Interruption and shutdown

`wait()` and `BlockingQueue.take()` generally throw `InterruptedException`; ye cooperative cancellation ka signal ho sakta hai. Typical strategy interruption ko propagate karo, ya interrupted status restore karo:

```java
try {
    queue.take();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

Exception ko silently ignore karne par thread stop/shutdown behavior broken ho sakta hai.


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
