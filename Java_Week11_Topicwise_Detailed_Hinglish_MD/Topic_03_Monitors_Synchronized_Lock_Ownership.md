# Topic 03 — Java Monitors, synchronized aur Lock Ownership

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 3 sourced entries: S07 Q21, S33 Q9, S29 Q23.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. Monitor kya hota hai?

Java mein har object ke saath ek **intrinsic monitor lock** associated hota hai. `synchronized` method ya block same monitor use karke critical section mein ek samay par ek hi owning thread allow karta hai. `synchronized` **object identity** par dependent hai: same method ke two calls agar alag instances par hain, toh ek doosre ko block nahi karenge.

```java
class SafeCounter {
    private int count;
    public synchronized void increase() { count++; }
    public synchronized int get() { return count; }
}
```

`increase()` enter karne ke liye receiver object `this` ka lock chahiye. Method exit (including exception exit) lock release karta hai.

### Same lock vs different lock

```java
SafeCounter x = new SafeCounter();
new Thread(x::increase).start();
new Thread(x::increase).start(); // same x lock

SafeCounter y = new SafeCounter();
new Thread(y::increase).start(); // y ka alag lock
```

## 2. Critical section ko correctly protect karna

```java
synchronized (lock) {
    if (tickets >= requested) {
        tickets -= requested;
    }
}
```

`if` + update **poora ek atomic logical operation** hona chahiye. Sirf `tickets -= requested` ko synchronized karna sufficient nahi—check stale ho sakta hai.

## 3. Monitor ke three interlinked properties

1. **Mutual exclusion:** same monitor lock at a time one owner.
2. **Visibility:** unlock → subsequent successful lock acquire creates happens-before for protected writes.
3. **Reentrancy:** owner thread same lock ko nested acquire kar sakta hai; self deadlock nahi hota.

`static synchronized` method ka lock `ClassName.class` object par hota hai, instance `this` par nahi. `synchronized (someObject)` explicitly usi object ka lock use karta hai.

## 4. `synchronized` vs `volatile`

`volatile` latest writes ki visibility/order support karta hai, **compound update `x++` atomic nahi banata**. `synchronized` mutual exclusion + visibility deta hai. `AtomicInteger` update ke liye atomic methods deta hai.

## 5. Monitor wait-set (`wait`/`notify`)

`synchronized(lock) { lock.wait(); }` mein `wait()` current monitor **release** karta hai aur notification/interrupt/spurious wakeup tak wait karta hai. Wake-up ke baad lock **reacquire** karna padta hai. `sleep()` monitor release nahi karta. `notifyAll()` waiting threads ko eligible karta hai; unhe immediately lock nahi milta. Full producer/consumer Topic 08 mein.

**One-question checklist:** Kaunsa lock? Kaunse threads share karte hain? `if`+mutation lock ke andar hain? Print lock ke andar hai? Isse valid output sequences derive hoti hain.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 09 — S07 Q21 (2023-12-24) · Source PDF page(s) 9–10

**Original question statement**

> Choose all the options that would NEVER occur as a result of execution of this code.

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
class GiftBasket {
    private int giftsCount;
    public synchronized void removeGifts(int count) {
        if (giftsCount > count)
            giftsCount = giftsCount - count;
        System.out.println("After removing gifts, remaining count = " + giftsCount);
    }
    public synchronized void addGifts(int count) {
        giftsCount = giftsCount + count;
        System.out.println("After adding gifts, total count = " + giftsCount);
    }
}
class Child extends Thread {
    GiftBasket giftBasket;
    public Child(GiftBasket g) { this.giftBasket = g; }
    public void run() {
        giftBasket.removeGifts(2);
        giftBasket.addGifts(5);
    }
}
public class Test {
    public static void main(String[] args) {
        GiftBasket giftBasket = new GiftBasket();
        Child c1 = new Child(giftBasket);
        Child c2 = new Child(giftBasket);
        c1.start(); c2.start();
    }
}
```

**Original options**

**A.**

```text
After removing gifts, remaining count = 0
After adding gifts, total count = 5
After removing gifts, remaining count = 3
After adding gifts, total count = 8
```


**B.**

```text
After removing gifts, remaining count = 0
After removing gifts, remaining count = 0
After adding gifts, total count = 5
After adding gifts, total count = 10
```


**C.**

```text
After removing gifts, remaining count = 0
After adding gifts, total count = 5
After adding gifts, total count = 10
After removing gifts, remaining count = 5
```


**D.**

```text
After adding gifts, total count = 5
After removing gifts, remaining count = 3
After removing gifts, remaining count = 5
After adding gifts, total count = 10
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Read carefully:** `giftsCount` defaults 0 (instance int). Condition is `if (giftsCount > count)` **strictly >**, not >=. Every `Child`: `remove(2)` must happen before **its own** `add(5)`. `remove` and `add` are separate synchronized methods: lock can switch *between* them.

**Option A trace:** R1 at 0 prints 0 → A1 adds 5 prints 5 → R2 at 5 reduces to 3 prints 3 → A2 adds 5 prints 8. Valid.

**Option B:** R1 prints 0 → R2 prints 0 → A1 prints 5 → A2 prints 10. Valid.

**Option C:** second add appears before second removal; to make R2 print 5 after total10, it would have to subtract 5, but code removes **2**, so would print 8. Invalid.

**Option D:** Before any `add(5)`, no thread could add (each must `remove` first). D first line add impossible. Also after 5→3, subsequent `remove(2)` results **1**, not 5. Invalid.

**Correct NEVER options C,D.**

#### Counterexample / naya question ka pattern

If `if (giftsCount >= count)` instead of `>` then removing 2 from 2 would be allowed. If `remove` and `add` wrapped together in a single synchronized `run`? `run` itself needs synchronized on the **shared basket**, not separate Child instances.

**Answer key (explanation ke baad): C, D**  
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

### PYQ 23 — S33 Q9 (2025-12-18) · Source PDF page(s) 26

**Original question statement**

> Which of the following is/are possible output(s)?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class BankAccount {
    static int balance = 100;
    static Object lock = new Object();
}
class Withdraw30 implements Runnable {
    public void run() {
        synchronized (BankAccount.lock) {
            if (BankAccount.balance >= 100) {
                BankAccount.balance -= 30;
            }
        }
    }
}
class Withdraw50 implements Runnable {
    public void run() {
        synchronized (BankAccount.lock) {
            if (BankAccount.balance >= 80) {
                BankAccount.balance -= 50;
            }
        }
    }
}
public class Transaction {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(new Withdraw30());
        Thread t2 = new Thread(new Withdraw50());
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println(BankAccount.balance);
    }
}
```

**Original options**

**A.**

100

**B.**

70

**C.**

50

**D.**

20

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Key:** Both synchronized blocks use exact **same `BankAccount.lock` object**. Conditions different: W30 allowed only balance>=100; W50 allowed only balance>=80.

| First lock owner | First result | Second check | Final |
|---|---|---|---:|
| Withdraw30 | 100→70 | Withdraw50 needs 80, fails | 70 |
| Withdraw50 | 100→50 | Withdraw30 needs 100, fails | 50 |

No path to 20 (both withdrawals cannot pass conditions), no path to 100 (first arriving withdrawal always passes). `join()` makes main print after both attempted operations. **B,C.**

#### Counterexample / naya question ka pattern

Change second condition to `balance>=50`: W30-first 70→20 possible. The exact condition thresholds matter more than method names.

**Answer key (explanation ke baad): B, C**  
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

### PYQ 25 — S29 Q23 (2026-05-06) · Source PDF page(s) 28–29

**Original question statement**

> Four threads: two stock adders, two removers, all share a Warehouse. Which outputs would NEVER occur?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
class Warehouse {
    int stock;
    public synchronized void remove(int amount) {
        if (stock > amount) {
            stock = stock - amount;
            System.out.println("After removing, stock = " + stock);
        }
    }
    public synchronized void add(int amount) {
        stock = stock + amount;
        System.out.println("After adding, stock = " + stock);
    }
}
class Threadutil extends Thread {
    Warehouse wh;
    public Threadutil(Warehouse obj, String t_name) {
        super(t_name);
        wh = obj;
    }
    public void run() {
        if (Thread.currentThread().getName().contains("remover"))
            wh.remove(500);
        else
            wh.add(1000);
    }
}
public class TClass {
    public static void main(String[] args) {
        Warehouse my_wh = new Warehouse();
        Threadutil t1 = new Threadutil(my_wh,"adder1");
        Threadutil t2 = new Threadutil(my_wh,"remover1");
        Threadutil t3 = new Threadutil(my_wh,"adder2");
        Threadutil t4 = new Threadutil(my_wh,"remover2");
        t1.start(); t2.start(); t3.start(); t4.start();
    }
}
```

**Original options**

**A.**

```text
After adding, stock = 1000
After removing, stock = 500
After adding, stock = 1000
After removing, stock = 500
```


**B.**

```text
After removing, stock = -500
After removing, stock = -1000
After adding, stock = 0
After adding, stock = 1000
```


**C.**

```text
After adding, stock = 1000
After adding, stock = 2000
After removing, stock = 1500
After removing, stock = 1000
```


**D.**

```text
After adding, stock = 1000
After removing, stock = 500
After adding, stock = 1500
After removing, stock = 1000
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Starting stock = 0**, since non-initialized instance `int`. Two adders each +1000, two removers each attempt -500 **only if `stock > 500`** (strict greater!). Each method synchronized on same Warehouse object.

**Option A:** After 1000→500, next add must 500→1500, not “1000”; hence impossible. **Option B:** At 0 both removers fail (`0 > 500` false) and **print nothing**; cannot print negative stock. Impossible.

**Option C:** +1000,+1000,-500,-500 → `[1000,2000,1500,1000]` valid. **D:** +1000,-500,+1000,-500 → `[1000,500,1500,1000]` valid. **Answer A,B.**

**Subtle trap:** `if` check is `stock > amount`, not `>=`. At stock=500, `remove(500)` fails silently, so line count may be less than 4 depending schedule.

#### Counterexample / naya question ka pattern

Change `>` to `>=`: removal at stock=500 becomes allowed, 0 result and printed zero possible. Change synchronization to instance methods on separate `Warehouse` objects: there is no common shared stock to reason about.

**Answer key (explanation ke baad): A, B**  
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
