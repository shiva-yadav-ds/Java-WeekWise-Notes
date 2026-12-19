# Topic 05 — ReentrantLock, try/finally aur Atomic Resource Updates

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 1 sourced entries: S14 Q9.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. `ReentrantLock` ki zaroorat kyun?

`ReentrantLock` explicit lock API hai: `lock.lock()` aur `lock.unlock()`. Intrinsic `synchronized` similar mutual exclusion deta hai, lekin explicit lock `tryLock`, interruptible acquisition, fairness option, multiple `Condition` objects jaisi flexibility de sakta hai.

```java
import java.util.concurrent.locks.ReentrantLock;
class Wallet {
    private final ReentrantLock lock = new ReentrantLock();
    private int amount = 5;
    public void buy(int n) {
        lock.lock();
        try {
            if (amount >= n) amount -= n;
        } finally {
            lock.unlock();
        }
    }
}
```

`finally` critical hai: exception aaye ya early return ho, held lock release hota rahe. **Source exam logic:** 5 items mein requests 3 aur 4, order hi decide karega kiska purchase possible.

## 2. Lock ownership aur misuse

- Same `Wallet` → same `lock` field → mutual exclusion.
- Two wallet instances → separate locks → two independent resources.
- Lock acquire karne wali thread hi unlock kare; wrong thread ka `unlock` IllegalMonitorStateException de sakta hai.
- `tryLock()` return boolean; failure handle karo, successful acquire par hi unlock.

## 3. `synchronized` vs `ReentrantLock`

| Feature | synchronized | ReentrantLock |
|---|---|---|
| Auto-release on block exit | Yes | No, `finally` needed |
| Reentrant | Yes | Yes |
| Try without waiting | Not directly | `tryLock()` |
| Interrupt lock acquisition | `monitorenter` ordinary acquisition non-interruptible | `lockInterruptibly()` |
| Condition wait | `wait/notifyAll` | `newCondition().await()/signalAll()` |

Counterexample: `lock.lock(); if (bad) return; lock.unlock();` deadlock risk—`finally` ke bina release bypass ho sakta hai.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 14 — S14 Q9 (2024-12-22) · Source PDF page(s) 15–16

**Original question statement**

> Which options are possible results of this ReentrantLock program?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.concurrent.locks.ReentrantLock;
class Warehouse {
    int stock = 5;
    private final ReentrantLock lock = new ReentrantLock();
    public void buy(String name, int quantity) {
        lock.lock();
        try {
            if (stock >= quantity) {
                stock -= quantity;
                System.out.println(name + " bought " + quantity + " items");
            } else {
                System.out.println(name + " cannot buy " + quantity + " items");
            }
        } finally { lock.unlock(); }
    }
}
class Customer implements Runnable {
    private Warehouse warehouse;
    private String name;
    private int quantity;
    // Constructor is defined here
    public void run() { warehouse.buy(name, quantity); }
}
public class Shopping {
    public static void main(String[] args) throws InterruptedException {
        Warehouse wh = new Warehouse();
        Customer c1 = new Customer(wh,"Ram",3);
        Customer c2 = new Customer(wh,"Ravi",4);
        Thread t1 = new Thread(c1), t2 = new Thread(c2);
        t2.start(); t1.start();
    }
}
```

**Original options**

**A.**

```text
Ram bought 3 items
Ravi bought 4 items
```


**B.**

```text
Ram bought 3 items
Ravi cannot buy 4 items
```


**C.**

```text
Ravi bought 4 items
Ram cannot buy 3 items
```


**D.**

This code generates InterruptedException

> **Source limitation / accuracy note:** Constructor omitted; field assignment required to compile/run.

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Initial stock 5, requests 3+4=7.** Lock ensures whole check/subtract/print mutually exclusive. **Ram first:** 5→2, Ravi 4 cannot buy → B. **Ravi first:** 5→1, Ram 3 cannot buy → C. A overselling would require 7 units, not allowed. D no `interrupt` invocation and no blocking interruptible op in code; declaring throws in main doesn't mean it will be thrown.

**Answer B,C.** Source constructor is placeholder; assume correct initialization.

#### Counterexample / naya question ka pattern

Move `lock.unlock()` before quantity check: protection disappears and both may read stock=5, so overselling possible. Leaving `unlock` outside `finally` creates lock leak on exception.

**Answer key (explanation ke baad): B, C**  
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
