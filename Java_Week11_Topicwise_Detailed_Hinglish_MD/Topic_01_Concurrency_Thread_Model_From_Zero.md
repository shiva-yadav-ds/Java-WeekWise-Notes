# Topic 01 — Processes, Threads, Runnable aur Execution Model

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 1 sourced entries: S30 Q21.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. Hum concurrency kyun padh rahe hain?

Socho ek online ticket-booking system hai. Sirf **1 ticket** bacha hai, lekin Ram aur Ravi dono same time booking request bhejte hain. Sequential application mein pehle ek request complete hogi aur doosri wait karegi. Concurrent program mein dono requests overlap kar sakti hain; isi wajah se shared data ko protect karna padta hai.

**Concurrency** ka matlab: multiple tasks ki progress overlapping period mein ho sakti hai. **Parallelism** ka matlab: actual same moment par multiple CPU cores tasks execute kar rahe hain. Concurrency ek scheduling model hai; parallel execution ho bhi sakta hai, nahi bhi.

| Word | Simple meaning | Example |
|---|---|---|
| Process | Running program + apna address space | Browser aur Java app alag processes |
| Thread | Process ke andar execution path | Main thread + worker thread |
| Shared heap | Same Java process ke threads objects share karte hain | Dono booking threads ek `TicketCounter` use karen |
| Local stack | Har thread ka apna call stack | Dono ke local `int n` independent |
| Scheduler | Kis thread ko kab CPU mile, choose karta hai | `start()` pehle likhne se pehle run guarantee nahi |
| Race condition | Result execution timing/interleaving par depend karta hai | Two threads change same counter |
| Critical section | Shared state access/update wala sensitive portion | `if(stock>=n) stock-=n` |

## 2. Thread banana — `Thread` vs `Runnable`

```java
class Task implements Runnable {
    @Override
    public void run() { System.out.println("Task running"); }
}
public class Main {
    public static void main(String[] args) {
        Thread t = new Thread(new Task());
        t.start();
    }
}
```

Line-by-line: `Task` actual kaam define karta hai, `new Thread(...)` execution unit banata hai, `start()` JVM ko alag thread schedule karne ko bolta hai. `run()` direct call karne se **naya thread nahi** banta. `Thread` ko directly `extends` karna bhi possible hai, lekin `Runnable` task aur thread ko separate rakhta hai.

### Mental model

```text
Main thread:   create Task → create Thread → start() → continues
                                            \
Worker thread:                                run() → completes
```

### Common beginner confusion

`Thread t = new Thread(new Task())` mein **outer `Thread` object** alag hai aur `Task` implements `Runnable` hai. `start()` outer thread par call hota hai. Ek `Thread` instance ko second time `start()` nahi kar sakte (`IllegalThreadStateException`).

## 3. Shared object kaise identify karna hai?

```java
Counter c = new Counter();
Thread a = new Thread(new Job(c));
Thread b = new Thread(new Job(c));
```

Dono `Job` ko **same `c` reference** diya, isliye state common. Agar `new Counter()` har job ke liye alag hota, instance state separate hoti. `static` fields class-level shared hote hain. Ye choice har PYQ mein sabse pehle check karo.

## 4. Race vs data race vs deterministic output

```java
int x = 0;   // shared
// Worker A: x = x + 1
// Worker B: x = x + 1
```

`x++` ek conceptual single expression hai, lekin uske steps `read → compute → write` ho sakte hain. Dono same old value padh sakte hain aur update lose ho sakta hai. Har concurrent program wrong output nahi deta; synchronization se deterministic result mil sakta hai.

**Exam method:** `main` ke `start`, `join`, shared references, aur synchronized boundaries identify karo; phir sirf allowed schedules simulate karo.

> Connection: Topic 02 ordering samjhata hai; Topic 03–05 shared state ko protect karna; Topic 06–07 concurrent collections ke iteration contracts.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 28 — S30 Q21 (2026-09-13) · Source PDF page(s) 33–34

**Original question statement**

> Identify the appropriate option at LINE 1 so that threads t1 and t2 execute show() in parallel.

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class ProdList {
    private String[] items = {"pen","pencil","paper"};
    public void show() {
        for(String s : items) System.out.print(s + " ");
    }
}
class PrlProdList __________________ { // LINE 1
    public void run() { show(); }
}
public class FClass {
    public static void main(String[] args) {
        Thread t1 = new Thread(new PrlProdList());
        Thread t2 = new Thread(new PrlProdList());
        t1.start();
        t2.start();
    }
}
```

**Original options**

**A.**

implements Runnable

**B.**

extends ProdList

**C.**

extends ProdList, Thread

**D.**

extends ProdList implements Runnable

#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

Need two independent requirements:

1. `show()` method `ProdList` instance method hai. `PrlProdList` ko **inherit** karna hoga → `extends ProdList`.
2. `new Thread(new PrlProdList())` constructor ko `Runnable` instance chahiye → `PrlProdList implements Runnable`. `run()` ko public implement karna hoga (code already public).

Therefore **D: `extends ProdList implements Runnable`**. A alone `show()` absent → compile error. B alone `Thread(Runnable)` accepts nahin; class isn't Runnable. C invalid Java syntax and multiple class inheritance allowed nahi.

**Counterexample:** `class ProdList` mein `show()` static hota, then inheritance strictly needed nahi hota, but source has instance `show`.

#### Counterexample / naya question ka pattern

Alternative: `class PrlProdList extends ProdList implements Runnable`. Each new instance has own items array, so output interleaving can occur but individual println? Here `print` per token atomic at call level, combined sequences can mix.

**Answer key (explanation ke baad): D**  
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
