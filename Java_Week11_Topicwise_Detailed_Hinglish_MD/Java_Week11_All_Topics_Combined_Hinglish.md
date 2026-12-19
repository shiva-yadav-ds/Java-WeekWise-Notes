# Java Week 11 — All Topic-wise Notes (Combined)

> Roman Hinglish · 29 original PDF PYQs in complete typed text · no images



---

# File: 00_START_HERE_Week_11_Topicwise.md

# Week 11 — Concurrent Programming 2 · Topic-wise Master Notes

**Syllabus:** Monitors in Java, Threads in Java, Thread-safe Collections. **Format:** Roman Hinglish explanations + original English Java questions/code/options. **Source:** `Java_week_11_QP.pdf`, 35 pages, **29 indexed PYQs**; repeated cases preserve each original question separately.

## Recommended study sequence

| No. | Topic | Sourced PYQs |
|---:|---|---:|
| 01 | Processes, Threads, Runnable aur Execution Model | 1 |
| 02 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | 4 |
| 03 | Java Monitors, synchronized aur Lock Ownership | 3 |
| 04 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | 9 |
| 05 | ReentrantLock, try/finally aur Atomic Resource Updates | 1 |
| 06 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | 8 |
| 07 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | 3 |
| 08 | Monitors, wait(), notifyAll(), Condition aur Producer–Consumer | 0 |
| 09 | Visibility, volatile, Atomicity aur Advanced Thread Traps | 0 |
| 10 | Mixed PYQ Strategy, Counterexamples aur Unseen Practice | 0 |

## Why this order works

**Topics 01–02:** Understanding `Thread`, `Runnable`, scheduling and `join`. Without these, you can't say which output is guaranteed.  
**Topics 03–05:** Shared monitor locks, ticket-booking atomicity, explicit `ReentrantLock`; almost every concurrency resource question uses these concepts.  
**Topics 06–07:** `ConcurrentHashMap` versus `LinkedHashMap` iterator guarantees, where similar-looking source options behave differently.  
**Topics 08–09:** Independent monitor wait/notify and visibility teaching. Important for syllabus even when the uploaded paper repeats booking and map questions.  
**Topic 10:** Mixed new-type exam questions with worked key.

### PYQ family connection map

- **ConcurrentHashMap iterator without join:** PYQ 03, 08, 11, 13, 21, 24, 27.
- **ConcurrentHashMap two workers and final `join`:** PYQ 16.
- **`LinkedHashMap` and safe/unsafe iteration:** PYQ 01, 15, 19.
- **Synchronized booking/one resource:** PYQ 02, 05, 10, 12, 17, 20, 22, 29.
- **Capacity/stock and locks:** PYQ 07, 09, 14, 23, 25.
- **Thread ordering / `join`:** PYQ 04, 06, 18, 26.
- **Inheritance + Runnable:** PYQ 28.

### How many times same pattern appeared?

Question bank 29 entries ka hai; identical family ke repeated papers bhi independently included. Questions ko source `Sxx Qyy` IDs se map kiya hai. Ye frequency official future exam marks weightage nahi hai.

### Accuracy and PDF constraints

- PDF ka code kuch places **intentionally incomplete** hai (`constructor is defined here`), aur do batches ka declaration comment mein diya hai. Aise code ko directly compilable claim nahi kiya.
- All **29** question IDs, original available Java code and options are present in relevant topic files. Question layout Markdown-friendly normalized hai; source spelling/case note in audit where needed.
- Thread outputs can vary. Source-marked answers preserve kiye gaye; where original answer assumes simplified scheduling or map order, a source/Java-behavior distinction is added.
- **No images, URLs, HTML or image-folder dependencies**. Plain text Markdown; VS Code `Ctrl+Shift+V` preview.

Read SOURCE_AUDIT.md for every question's source page and answer key.


---

# File: Topic_01_Concurrency_Thread_Model_From_Zero.md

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
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_02_Thread_Lifecycle_Start_Join_Ordering.md

# Topic 02 — Thread Lifecycle, start(), join(), sleep() aur Output Ordering

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 4 sourced entries: S02 Q13, S05 Q16, S21 Q11, S30 Q15.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. Thread lifecycle ko zero se samjho

`NEW → RUNNABLE → (scheduler selects) execution → TERMINATED`. Thread kisi lock ka wait, `join()`, `sleep()` ya `wait()` par `BLOCKED`, `WAITING` ya `TIMED_WAITING` mein ja sakta hai. `RUNNABLE` ka matlab **currently executing** guarantee nahi—eligible to execute bhi ho sakta hai.

| Method | Calling thread ko kya hota hai? | Guarantees |
|---|---|---|
| `t.start()` | Naya worker eligible hota hai | Worker aur caller may overlap |
| `t.run()` | Ordinary method call | New thread **nahi** banta |
| `t.join()` | Caller `t` ke finish hone tak waits | `join()` return ke baad `t` ke writes visible |
| `Thread.sleep(ms)` | Current thread temporarily pauses | Dusra thread finish **guarantee nahi** |
| `Thread.yield()` | Scheduler ko hint | Execution order guarantee nahi |
| `Thread.currentThread()` | Current running thread ka object | Main se call karne par main |

## 2. Guaranteed ordering example

```java
class Task extends Thread {
    public void run() { System.out.print("A "); }
}
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Task t = new Task();
        t.start();
        t.join();
        System.out.print("B");
    }
}
```

**Always:** `A B`. Main `join` ke baad hi `B` print karta hai. Counterexample: `join()` hatao → `A B` ya `B A` dono scheduling ke according possible.

## 3. `join()` kiske upar invoke hua—bahut important

```java
Thread mainThread = Thread.currentThread();
Thread worker = new Thread(() -> {
    try { mainThread.join(); } catch (InterruptedException e) { return; }
    System.out.println("worker done");
});
worker.start();
System.out.println("main done");
```

Worker main thread ke finish hone ka wait karta hai. `main done` pehle; `worker done` baad mein. Lekin agar main worker `join()` kare aur worker main `join()` kare, deadlock-type indefinite waiting possible.

## 4. Spin waiting vs correct joining

```java
while (task.getResult() == -1) { }
```

Ye *busy-wait* hai: CPU waste, aur `getResult()` mein ordinary non-volatile field ho toh **Java Memory Model ke under reliable visibility guarantee nahi**. `join()` ya other synchronization better hai. Source PYQ kabhi logical condition `||` vs `&&` test karta hai; notes mein source-intended logic aur production-safe logic alag diye gaye hain.

## 5. Line-by-line trace ki strategy

- Same thread ke statements apne code order mein rehte hain.
- Two threads ke statements interleave ho sakte hain, unless lock/`join` relation constrain kare.
- `join()` jis thread par hai, uske termination ke baad hi caller move karega.
- `start()` order final completion order nahi decide karta.

> New-type clue: agar question mein “always”, “guaranteed”, “before”, “only possible” aaye, sabse pehle synchronization/joins dekho, average execution timing nahi.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 04 — S02 Q13 (2022-12-11) · Source PDF page(s) 4–5

**Original question statement**

> A teacher has to find the maximum marks in a subject for a class of students. The teacher splits the class into two equal groups, and computes the maximum in each group simultaneously, and then finds the maximum of the two. Based on this information, consider the Java code given below. What should be added at LINE-1 such that the program will always give the correct result?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
class MaxCompute implements Runnable {
    ArrayList<Integer> half_batch = new ArrayList();
    int max;
    public MaxCompute(ArrayList<Integer> hb) {
        half_batch = (ArrayList<Integer>)hb.clone();
        max = -1;
    }
    public void run() { max = Collections.max(half_batch); }
    public int getMax() { return max; }
}
public class MaxMarks {
    public static void main(String[] args) {
        int max = -1;
        // Accept marks into two ArrayList<Integer> objects: batch1 and batch2
        MaxCompute sc1 = new MaxCompute(batch1);
        MaxCompute sc2 = new MaxCompute(batch2);
        Thread t1 = new Thread(sc1);
        Thread t2 = new Thread(sc2);
        t1.start();
        t2.start();
        // -------- LINE-1
        if (sc1.getMax() >= sc2.getMax()) max = sc1.getMax();
        else max = sc2.getMax();
        System.out.println(max);
    }
}
```

**Original options**

**A.**

Thread.sleep(1000);

**B.**

while(sc1.getMax() == -1 || sc2.getMax() == -1) {}

**C.**

while(sc1.getMax() == -1 && sc2.getMax() == -1) {}

**D.**

No code is required at LINE-1. The code always generates the correct output.

**E.**

No line of code at LINE-1 can ensure this code will always generate correct output.

> **Source limitation / accuracy note:** PDF comments omit batch1/batch2 creation; transcribed placeholder. Source B has JMM visibility caveat; safest completion is join().

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Question kya hai?** Main final maxima tabhi compare kare jab **both workers completed**. Initial `max=-1` ka matlab not calculated. Agar `sc1` ready but `sc2=-1`, `&&` false ho jayega: C wrong. `||` tab tak true rakhta hai jab tak **at least one unready**; logical intended answer B.

| sc1 ready? | sc2 ready? | `(sc1==-1 || sc2==-1)` |
|---|---|---|
| No | No | true → wait |
| Yes | No | true → wait |
| No | Yes | true → wait |
| Yes | Yes | false → proceed |

**Important Java-correctness note:** Fields `max` non-volatile hain, loop mein synchronisation nahi; bare busy-spin **reliable visibility** guarantee nahi deta. Additionally sentinel `-1` valid max hua toh loop kabhi end nahi. Source B introductory boolean-logic answer hai, but a **robust actual fix** `t1.join(); t2.join();` hai.

**Source answer B (intended exam logic); robust fix use join.**

#### Counterexample / naya question ka pattern

If `getMax()` returns `0` for a valid empty result and `-1` sentinel for pending, check sentinel meaning carefully. `join()` waits correctly regardless of result value.

**Answer key (explanation ke baad): B**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 06 — S05 Q16 (2023-04-30) · Source PDF page(s) 6

**Original question statement**

> Consider the code below. What will be the possible output?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Example extends Thread {
    Thread t;
    Example(Thread t) { this.t = t; }
    public void run() {
        try { t.join(); } catch (InterruptedException ex) { }
        for (int i = 1; i < 3; i++) System.out.print(i + " ");
    }
}
public class FClass {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = Thread.currentThread();
        Example t2 = new Example(t1);
        t2.start();
        for (int i = 3; i <= 5; i++) System.out.print(i + " ");
    }
}
```

**Original options**

**A.**

1 2 3 4 5

**B.**

3 4 5 1 2

**C.**

3 4 5

**D.**

All of these

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Step 1:** `Thread.currentThread()` `main` thread return karta hai. `Example(t1)` mein worker ke field `t` ko **main** pass hua.

**Step 2:** Worker `run()` mein `t.join()` execute karta hai: worker main ki termination ka wait karta hai. **Step 3:** Main prints `3 4 5` in its own for loop, exits. **Step 4:** Worker returns from join, prints `1 2`.

**Always:** `3 4 5 1 2` → option B. This is opposite of common `main.join(worker)` pattern.

#### Counterexample / naya question ka pattern

If main creates worker then immediately `worker.join()`, main waits worker and output `1 2 3 4 5` possible/guaranteed for ordered simple case. Always mark **who invokes join and who is being joined**.

**Answer key (explanation ke baad): B**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 18 — S21 Q11 (2025-08-31) · Source PDF page(s) 21

**Original question statement**

> Consider the code. Choose the correct option.

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class NumberPrinter extends Thread {
    private int number;
    public NumberPrinter(int n) { number=n; }
    public void run() {
        for (int i=0; i<4; i++) {
            System.out.print(number + " ");
            try { sleep(200); }
            catch (InterruptedException e) { e.printStackTrace(); }
        }
    }
}
public class SequenceTest {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new NumberPrinter(10);
        Thread t2 = new NumberPrinter(20);
        Thread t3 = new NumberPrinter(30);
        t1.start();
        t1.join();
        t2.start();
        t3.start();
    }
}
```

**Original options**

**A.**

It prints 10 four times, 20 four times, and 30 four times in an interleaved manner.

**B.**

It prints 10 four times, followed by 20 and 30 (four times each) in an interleaved manner.

**C.**

It prints 10 and 20 (four times each) in an interleaved manner, followed by 30 four times.

**D.**

It prints 10 four times, followed by 20 four times, followed by 30 four times.

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Ordering step-by-step:** `t1.start()` → t1 prints four 10 values (sleep between prints). Main `t1.join()` waits for t1's **complete** run. Only after that `t2.start()` and `t3.start()` execute. Therefore every 10 occurs before any 20 or 30.

`t2` and `t3` no joins with each other, so their four 20s and four 30s can interleave or one can finish first. **Source B** describes this category, not that literal alternation is guaranteed. Source D (20 all then 30 all) can be one possible sequence, but option D's wording implies a deterministic guarantee; introductory single-answer question chooses B.

**Answer B.**

#### Counterexample / naya question ka pattern

Move `t1.join()` after `t2.start()` → 10s and 20s may interleave. `sleep(200)` is not ordering guarantee; `join` is.

**Answer key (explanation ke baad): B**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 26 — S30 Q15 (2026-09-13) · Source PDF page(s) 30–31

**Original question statement**

> Consider the following code which converts temperatures given in Centigrade scale to Fahrenheit scale and vice versa, using two threads. Once the conversion is finished, the program should check whether there is a temperature value in the array which is the same in both the scales. -40 is the only temperature which is same in both the scales. Choose the correct option which should be written in place of SEGMENT 1, so that this program produces the result as -40 on every execution.

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
class Centigrade extends Thread {
    double[] f_temp = null;
    public Centigrade(double[] arr) { f_temp=arr; }
    public void run() {
        for (int i=0;i<f_temp.length;i++)
            f_temp[i] = ((f_temp[i]-32)/9.0)*5;
    }
}
class Fahrenheit extends Thread {
    double[] c_temp = null;
    public Fahrenheit(double[] arr) { c_temp=arr; }
    public void run() {
        for (int i=0;i<c_temp.length;i++)
            c_temp[i] = ((9.0/5.0)*c_temp[i])+32.0;
    }
}
public class Test {
    public static void main(String[] args) {
        double temp_in_fahrenheit[] = {29.67,-40.0,50.0,32.0};
        double temp_in_centigrade[] = {100.0,-92.54,32.0,-40.0};
        Centigrade cobj = new Centigrade(temp_in_fahrenheit);
        Fahrenheit fobj = new Fahrenheit(temp_in_centigrade);
        cobj.start();
        fobj.start();
        // ***** SEGMENT 1 *****
        // Check temperatures that are the same in both scales
        for (int i=0;i<4;i++) {
            for (int j=0;j<4;j++) {
                if (temp_in_fahrenheit[i] == temp_in_centigrade[j])
                    System.out.println(temp_in_centigrade[j]);
            }
        }
    }
}
```

**Original options**

**A.**

```text
try {
    cobj.join();
    fobj.join();
} catch (InterruptedException e) {}
```


**B.**

```text
try {
    Thread.currentThread().wait();
} catch (InterruptedException e) {}
```


**C.**

```text
try {
    Thread.sleep(2);
} catch (InterruptedException e) {}
```


**D.**

SEGMENT 1 can be left blank; code always prints -40.

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**What matters?** Arrays worker threads ke `run()` mein mutate ho rahe hain. Main un arrays ko fully converted hone se pehle compare kare toh partial/original values se wrong/no result ho sakta hai.

**A:** `cobj.join(); fobj.join();` waits for both workers completion before nested compare, so intended correct output `-40` guaranteed (given input and intended arithmetic). **B:** `wait()` monitor ownership ke bina `IllegalMonitorStateException`; even with lock it isn't specific completion check. **C:** guessed 2ms not guaranteed sufficient. **D:** no wait means race.

**Correct A.**

**Math intuition:** Same Celsius/Fahrenheit value solves `F = 9C/5+32` with F=C → `C = -40`. Threads must complete before comparison, regardless of duration.

#### Counterexample / naya question ka pattern

Replace join with `Thread.sleep(1000)`; still no formal guarantee. Use `CountDownLatch(2)` to await two conversion tasks; alternate safe concurrency pattern.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_03_Monitors_Synchronized_Lock_Ownership.md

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
**Link:** Source audit / recurring patterns · Topic index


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
**Link:** Source audit / recurring patterns · Topic index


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
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_04_Atomic_Booking_Systems_Shared_Object.md

# Topic 04 — Shared Object Booking, Inventory aur Atomic Check-Then-Act

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 9 sourced entries: S01 Q23, S02 Q22, S05 Q21, S11 Q21, S19 Q21, S20 Q20, S21 Q22, S33 Q8, S30 Q23.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. Booking problems sab ek hi core rule test karte hain

Seat, ticket, book, parking, pages—naam alag hain, lekin logical state machine same:

```text
resources = N
request(k, name):
  if resources >= k:
     resources = resources - k; print success
  else:
     print failure
```

Jab `request` synchronized ho aur saare workers **same resource object** use karein, poora request ek serial unit hai. Scheduler kis request ko pehle choose karega unspecified, lekin final count negative nahi hota, aur allowed successful requests ki total quantity `<= initial` hoti hai.

## 2. Example: 1 ticket, 2 users

```java
class Booking {
    private int tickets = 1;
    public synchronized void reserve(String user) {
        if (tickets > 0) {
            tickets--;
            System.out.println(user + " booked");
        } else {
            System.out.println(user + " failed");
        }
    }
}
```

| First lock owner | Second lock owner | Output order |
|---|---|---|
| Ram | Ravi | Ram booked → Ravi failed |
| Ravi | Ram | Ravi booked → Ram failed |

**Never:** both succeed, both fail. `start()` Ram first likhne se Ram first lock lega, guarantee nahi.

## 3. Example: 2 parking spots / 3 drivers

Exactly 2 successes, 1 failure; **who fails** nondeterministic. Output mein pehle 2 success lines honge aur last fail line, kyunki synchronized call ke andar print hota hai.

## 4. Constructor aur shared object ka connection

`new TicketBooking(obj, "A", 1)` aur `new TicketBooking(obj, "B", 1)` mein **same obj** pass hua hai. Agar `new TicketBooking(new Counter(),...)` alag counter hote, har request independent hoti. PYQ mein constructor placeholder ho toh intent ke basis par fields initialize hoti maani jaati hain; missing source ko full compilable code claim nahi karte.

## 5. Wrong-option rejection rules

- Initial 1, both success → reject.
- Initial 1, both fail → reject (assuming exactly two 1-unit calls and no other changes).
- Initial 5, request 3 + 4, dono success → reject.
- Initial 5, 4 success then 3 fails possible; reverse bhi possible.
- `synchronized` field alone nahi, **shared object's synchronized method** important.

Counterexample: `synchronized` hatao toh both `if (tickets >=1)` read kar sakte hain before either updates—overselling possible.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 02 — S01 Q23 (2022-08-07) · Source PDF page(s) 2

**Original question statement**

> Consider the following code. Which of the following is/are NOT possible outputs?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Enquiry {
    int available = 1;
    public synchronized void request(int n, String name) {
        if (available >= n) {
            available = available - n;
            System.out.println(name + " booked " + n + " ticket");
        } else {
            System.out.println(name + " cannot book " + n + " ticket");
        }
    }
}
class TicketBooking implements Runnable {
    Enquiry e;
    String name;
    int n_tickets;
    public TicketBooking(Enquiry e1, String n, int t) {
        // constructor to initialize the instance variables
    }
    public void run() { e.request(n_tickets, name); }
}
public class Test {
    public static void main(String[] args) {
        Enquiry obj = new Enquiry();
        TicketBooking tb1 = new TicketBooking(obj,"Ram",1);
        TicketBooking tb2 = new TicketBooking(obj,"Ravi",1);
        Thread t1 = new Thread(tb1);
        Thread t2 = new Thread(tb2);
        t1.start();
        t2.start();
    }
}
```

**Original options**

**A.**

```text
Ram booked 1 ticket
Ravi cannot book 1 ticket
```


**B.**

```text
Ravi booked 1 ticket
Ram cannot book 1 ticket
```


**C.**

```text
Ram booked 1 ticket
Ravi booked 1 ticket
```


**D.**

```text
Ram cannot book 1 ticket
Ravi booked 1 ticket
```


> **Source limitation / accuracy note:** Incomplete constructor in original: preserved verbatim, not runnable without filling fields.

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Source caveat:** `TicketBooking` constructor body PDF mein intentionally comment placeholder hai. Actual runnable completion mein `e=e1; name=n; n_tickets=t` assign karna padega. Agar original comment as-is compile-run karo, `e` null → `NullPointerException`; source's intended option analysis assumes constructor initialized.

**State:** 1 ticket. **Possible schedule A:** Ram lock leta hai → available 1 → success → count 0 → Ravi fail. **Possible schedule B:** Ravi pehle lock leta hai → success → Ram fail. Dono success ek hi ticket se nahi ho sakte, isliye C NOT possible. D mein Ravi success se pehle Ram fail likha hai. Ram failure tabhi ho sakta hai jab Ravi pehle success karke count 0 kare; synchronized print success usi critical section ke andar hai—therefore Ravi success line pehle aani chahiye. **D also NOT possible.**

**Final: C, D.**

#### Counterexample / naya question ka pattern

Change `request` non-synchronized: read-check/update overlap se overbooking possible. But source has synchronized, so cannot infer overselling.

**Answer key (explanation ke baad): C, D**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 05 — S02 Q22 (2022-12-11) · Source PDF page(s) 5

**Original question statement**

> Consider the code below. Which option(s) is/are possible results?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Enquiry {
    int available = 1;
    public synchronized void request(int n, String name) {
        if (available >= n) {
            available = available - n;
            System.out.println(name + " booked " + n + " ticket");
        } else {
            System.out.println(name + " cannot book " + n + " ticket");
        }
    }
}
class TicketBooking implements Runnable {
    Enquiry e;
    String name;
    int n_tickets;
    // Constructor is defined here
    public void run() { e.request(n_tickets, name); }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Enquiry obj = new Enquiry();
        TicketBooking tb1 = new TicketBooking(obj, "Sita", 1);
        TicketBooking tb2 = new TicketBooking(obj, "Raju", 1);
        Thread t1 = new Thread(tb1), t2 = new Thread(tb2);
        t2.start();
        t2.join();
        t1.start();
    }
}
```

**Original options**

**A.**

```text
Sita cannot book 1 ticket
Raju booked 1 ticket
```


**B.**

```text
Raju booked 1 ticket
Sita booked 1 ticket
```


**C.**

```text
Raju booked 1 ticket
Sita cannot book 1 ticket
```


**D.**

All of these

> **Source limitation / accuracy note:** Constructor in original is omitted; assumes proper initialization.

#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Find ordering:** `t2.start(); t2.join();` → main t2 ke completion ka wait karta hai **before starting t1**. So Raju always first. Raju reserves only ticket and prints success; Sita later sees 0 and prints failure.

**Option C only.** Option A same logical statuses but wrong print ordering (Sita cannot print before being started). Option B impossible due to one ticket. D false because A/B not possible.

**Connection:** Q2 same shared synchronized booking but no `join`, so two valid first users; yahan `join` scheduling alternatives remove karta hai.

#### Counterexample / naya question ka pattern

Swap `t2.join()` with `t1.join()` before `t1.start()` → joining unstarted t1 immediately returns; it doesn't constrain future scheduling. For a guaranteed first seller, join already-started seller.

**Answer key (explanation ke baad): C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 07 — S05 Q21 (2023-04-30) · Source PDF page(s) 7

**Original question statement**

> From among the options given, which are possible outputs of this code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Stock {
    int available = 40;
    public synchronized void request(String uname, int n) {
        if (available >= n) {
            available = available - n;
            System.out.println(uname + " ordered " + n + " item(s)");
        } else {
            System.out.println(uname + " cannot order " + n + " item(s)");
        }
    }
}
class Order implements Runnable {
    Stock st;
    String username;
    int nItems;
    public Order(Stock s, String u, int n) { st=s; username=u; nItems=n; }
    public void run() { st.request(username, nItems); }
}
public class Test {
    public static void main(String[] args) {
        Stock stk = new Stock();
        Order od1 = new Order(stk,"Ram",15);
        Order od2 = new Order(stk,"Sita",30);
        Thread t1 = new Thread(od1), t2 = new Thread(od2);
        t1.start(); t2.start();
    }
}
```

**Original options**

**A.**

```text
Sita ordered 30 item(s)
Ram cannot order 15 item(s)
```


**B.**

```text
Ram ordered 15 item(s)
Sita ordered 30 item(s)
```


**C.**

```text
Sita cannot order 30 item(s)
Ram cannot order 15 item(s)
```


**D.**

```text
Ram ordered 15 item(s)
Sita cannot order 30 item(s)
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Starting state 40:** Sita needs 30, Ram needs 15, total =45 so both cannot succeed. Whoever acquires shared `stk` monitor first completes whole request.

| First worker | Remaining | Second worker | Valid option |
|---|---:|---|---|
| Sita (30 success) | 10 | Ram (15 fail) | A |
| Ram (15 success) | 25 | Sita (30 fail) | D |

B implies 45 total successful > 40, reject. C both fail when initial 40 and each request fits alone, reject. **Answer A, D.**

#### Counterexample / naya question ka pattern

Change stock to 45: both can succeed; printed order still depends on scheduling. Change `synchronized` to unsynchronized: business invariant could be violated.

**Answer key (explanation ke baad): A, D**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 10 — S11 Q21 (2024-04-28) · Source PDF page(s) 11

**Original question statement**

> Which of the following options is/are possible result/s of this code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class ConcertVenue {
    int available = 1;
    public synchronized void bookTicket(int n, String name) {
        if (available >= n) {
            available = available - n;
            System.out.println(name + " booked " + n + " ticket");
        } else {
            System.out.println(name + " cannot book " + n + " ticket");
        }
    }
}
class TicketBooking implements Runnable {
    private ConcertVenue c;
    private String name;
    private int n_tickets;
    public TicketBooking(ConcertVenue c, String n, int t) {
        this.c=c; this.name=n; this.n_tickets=t;
    }
    public void run() { c.bookTicket(n_tickets,name); }
}
public class ThreadTest {
    public static void main(String[] args) {
        ConcertVenue obj = new ConcertVenue();
        TicketBooking tb1 = new TicketBooking(obj,"Aman",1);
        TicketBooking tb2 = new TicketBooking(obj,"Leela",1);
        Thread t1 = new Thread(tb1), t2 = new Thread(tb2);
        t1.start(); t2.start();
    }
}
```

**Original options**

**A.**

```text
Leela booked 1 ticket
Aman cannot book 1 ticket
```


**B.**

```text
Leela booked 1 ticket
Aman booked 1 ticket
```


**C.**

```text
Aman booked 1 ticket
Leela cannot book 1 ticket
```


**D.**

```text
Aman cannot book 1 ticket
Leela cannot book 1 ticket
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

Same shared `ConcertVenue obj` with `available=1`. `bookTicket` synchronized, so exactly one winner. **Leela first** → A; **Aman first** → C. Both success (B) impossible, both fail (D) impossible. `t1.start()` t2 se pehle likha hai, **t1 runs first guaranteed nahi**.

**Final A,C.** Compare Q2 (NOT possible) where option wording flips the selected letter set.

#### Counterexample / naya question ka pattern

If `available=2`, both success valid. If `obj` split into two ConcertVenue instances, each user sees own ticket; synchronized doesn't coordinate across objects.

**Answer key (explanation ke baad): A, C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 12 — S19 Q21 (2024-09-01) · Source PDF page(s) 13

**Original question statement**

> Which options are possible results of the code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Stadium {
    int available = 1;
    public synchronized void bookSeat(int n, String name) {
        if (available >= n) {
            available = available - n;
            System.out.println(name + " booked " + n + " seat");
        } else {
            System.out.println(name + " cannot book " + n + " seat");
        }
    }
}
class SeatBooking implements Runnable {
    private Stadium s;
    private String name;
    private int n_seats;
    public SeatBooking(Stadium s, String n, int ns) {
        this.s=s; this.name=n; this.n_seats=ns;
    }
    public void run() { s.bookSeat(n_seats,name); }
}
public class ThreadTest {
    public static void main(String[] args) {
        Stadium obj = new Stadium();
        SeatBooking sb1 = new SeatBooking(obj,"Virat",1);
        SeatBooking sb2 = new SeatBooking(obj,"Saniya",1);
        Thread t1 = new Thread(sb1), t2 = new Thread(sb2);
        t1.start(); t2.start();
    }
}
```

**Original options**

**A.**

```text
Saniya booked 1 seat
Virat cannot book 1 seat
```


**B.**

```text
Saniya booked 1 seat
Virat booked 1 seat
```


**C.**

```text
Virat booked 1 seat
Saniya cannot book 1 seat
```


**D.**

```text
Virat cannot book 1 seat
Saniya cannot book 1 seat
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Exactly one seat** → exactly one successful worker. Saniya lock first => A; Virat first => C. B two winners impossible; D both fail impossible (each alone can reserve). `start` call order is not lock order.

**Answer A,C.** Q10 ka exact same algorithm different nouns: ticket→seat, Aman/Leela→Virat/Saniya.

#### Counterexample / naya question ka pattern

Make `available=0`: both fail option D becomes possible. Make `available=2`: B becomes possible.

**Answer key (explanation ke baad): A, C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 17 — S20 Q20 (2025-04-13) · Source PDF page(s) 19–20

**Original question statement**

> Which of the options is/are possible result/s of this code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Library {
    private boolean isBookAvailable = true;
    public synchronized void borrowBook(String readerName) {
        if (isBookAvailable) {
            System.out.println(readerName + " borrowed the book.");
            isBookAvailable = false;
        } else {
            System.out.println(readerName + " could not borrow the book.");
        }
    }
}
class Reader implements Runnable {
    private Library library;
    private String readerName;
    public Reader(Library lib, String rn) { this.library=lib; this.readerName=rn; }
    public void run() { library.borrowBook(readerName); }
}
public class Test {
    public static void main(String[] args) {
        Library library = new Library();
        Thread reader1 = new Thread(new Reader(library,"Rahul"));
        Thread reader2 = new Thread(new Reader(library,"Ram"));
        Thread reader3 = new Thread(new Reader(library,"Raghu"));
        reader1.start(); reader2.start(); reader3.start();
    }
}
```

**Original options**

**A.**

```text
Rahul borrowed the book.
Raghu could not borrow the book.
Ram could not borrow the book.
```


**B.**

```text
Rahul borrowed the book.
Ram borrowed the book.
Raghu borrowed the book.
```


**C.**

```text
Raghu borrowed the book.
Rahul could not borrow the book.
Ram could not borrow the book.
```


**D.**

```text
Rahul borrowed the book.
Ram borrowed the book.
Raghu could not borrow the book.
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Resource:** `boolean isBookAvailable=true` exactly one book. All 3 Reader jobs use same `library` reference. `borrowBook` synchronized; first acquires lock and sets false, all later fail.

**A:** Rahul gets first lock; Raghu/Ram in either order fail → possible. **C:** Raghu gets first lock → possible. **B/D** contain 2 or 3 successful borrowings → impossible. **Final A,C.**

**Pattern connection:** numeric ticket count=1 ka equivalent boolean flag true/false. Same logic Q10, Q12, Q29.

#### Counterexample / naya question ka pattern

If each Reader gets `new Library()` instead, all three could borrow their own book. If `isBookAvailable` initially false, all three fail.

**Answer key (explanation ke baad): A, C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 20 — S21 Q22 (2025-08-31) · Source PDF page(s) 23

**Original question statement**

> Which of the following is/are possible results of the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class ParkingLot {
    private int spotsAvailable = 2;
    public synchronized void parkCar(String driverName) {
        if (spotsAvailable > 0) {
            System.out.println(driverName + " parked successfully.");
            spotsAvailable--;
        } else {
            System.out.println(driverName + " could not find a parking spot.");
        }
    }
}
class Driver implements Runnable {
    private ParkingLot lot;
    private String name;
    public Driver(ParkingLot l, String n) { lot=l; name=n; }
    public void run() { lot.parkCar(name); }
}
public class ParkingTest {
    public static void main(String[] args) {
        ParkingLot lot = new ParkingLot();
        Thread d1 = new Thread(new Driver(lot,"X"));
        Thread d2 = new Thread(new Driver(lot,"Y"));
        Thread d3 = new Thread(new Driver(lot,"Z"));
        d1.start(); d2.start(); d3.start();
    }
}
```

**Original options**

**A.**

```text
X parked successfully.
Y parked successfully.
Z could not find a parking spot.
```


**B.**

```text
Z parked successfully.
X parked successfully.
Y could not find a parking spot.
```


**C.**

```text
Y parked successfully.
X parked successfully.
Z parked successfully.
```


**D.**

```text
Y could not find a parking spot.
Z parked successfully.
X could not find a parking spot.
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

2 available spots and 3 requests, all share `lot`. Synchronized method serialises requests, so **2 wins and 1 loss**. Winner pair/order is nondeterministic. **A** (X then Y wins, Z loses) and **B** (Z then X wins, Y loses) possible.

**C** 3 wins impossible. **D** 2 fail and 1 win impossible. Because print inside synchronized method, a failing line cannot appear *before* both spaces have been consumed by successful requests.

#### Counterexample / naya question ka pattern

Make `spotsAvailable=1`: exactly 1 winner 2 failures; D-style count becomes possible if success line happens first. If `synchronized` omitted, duplicate successes may happen under racing reads.

**Answer key (explanation ke baad): A, B**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 22 — S33 Q8 (2025-12-18) · Source PDF page(s) 25

**Original question statement**

> Which of the following options is/are possible results of the code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class Printer {
    int pages = 2;
    public synchronized void printDoc(int n, String name) {
        if (pages >= n) {
            pages = pages - n;
            System.out.println(name + " printed " + n + " page(s)");
        } else {
            System.out.println(name + " cannot print " + n + " page(s)");
        }
    }
}
class PrintJob implements Runnable {
    private Printer prt;
    private String user;
    private int request;
    public PrintJob(Printer p, String u, int r) { prt=p; user=u; request=r; }
    public void run() { prt.printDoc(request,user); }
}
public class ThreadTest {
    public static void main(String[] args) {
        Printer obj = new Printer();
        PrintJob pj1 = new PrintJob(obj,"Ravi",2);
        PrintJob pj2 = new PrintJob(obj,"Meera",1);
        Thread t1 = new Thread(pj1), t2 = new Thread(pj2);
        t1.start(); t2.start();
    }
}
```

**Original options**

**A.**

```text
Ravi printed 2 page(s)
Meera cannot print 1 page(s)
```


**B.**

```text
Meera printed 1 page(s)
Ravi printed 2 page(s)
```


**C.**

```text
Meera printed 1 page(s)
Ravi cannot print 2 page(s)
```


**D.**

```text
Ravi cannot print 2 page(s)
Meera cannot print 1 page(s)
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

Initial pages 2. **Ravi first:** requests 2, success 2→0, Meera 1 fails → A. **Meera first:** requests 1, success 2→1, Ravi 2 fails → C.

B impossible (2+1=3 > 2). D impossible because first request always fits when 2 pages available (Ravi 2 or Meera 1). **A,C**.

#### Counterexample / naya question ka pattern

Set pages=3 → both success; output order still variable. Change request of Meera to 3 and Ravi to 2 with initial 2: Ravi succeeds, Meera fails; if Meera first, Meera fails then Ravi succeeds (failure-first becomes possible).

**Answer key (explanation ke baad): A, C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 29 — S30 Q23 (2026-09-13) · Source PDF page(s) 34–35

**Original question statement**

> Which of the following options is/are possible results of this code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
class ConcertHall {
    int available = 1;
    public synchronized void bookTicket(int n, String name) {
        if (available >= n) {
            available = available - n;
            System.out.println(name + " booked " + n + " ticket");
        } else {
            System.out.println(name + " cannot book " + n + " ticket");
        }
    }
}
class ConcertBooking implements Runnable {
    private ConcertHall hall;
    private String name;
    private int n_tickets;
    public ConcertBooking(ConcertHall h, String n, int t) {
        this.hall=h; this.name=n; this.n_tickets=t;
    }
    public void run() { hall.bookTicket(n_tickets,name); }
}
public class ConcertTicketBooking {
    public static void main(String[] args) {
        ConcertHall hall = new ConcertHall();
        ConcertBooking cb1 = new ConcertBooking(hall,"Arjun",1);
        ConcertBooking cb2 = new ConcertBooking(hall,"Meera",1);
        Thread t1 = new Thread(cb1), t2 = new Thread(cb2);
        t1.start(); t2.start();
    }
}
```

**Original options**

**A.**

```text
Meera booked 1 ticket
Arjun cannot book 1 ticket
```


**B.**

```text
Meera booked 1 ticket
Arjun booked 1 ticket
```


**C.**

```text
Arjun booked 1 ticket
Meera cannot book 1 ticket
```


**D.**

```text
Arjun cannot book 1 ticket
Meera cannot book 1 ticket
```


#### Question mein poochha kya hai?

Yahan question possible / impossible output ko thread schedules se verify karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Identical family to Q10 and Q12:** shared ConcertHall, one ticket, synchronized check+update+println. **Meera first** → A, **Arjun first** → C. B two successes impossible; D both fail impossible.

`Thread.start()` order does not dictate monitor ownership order. **Answer A,C.**

#### Counterexample / naya question ka pattern

With a different hall per booking, both success allowed. With initial available=2 both could succeed even sharing one synchronized hall.

**Answer key (explanation ke baad): A, C**  
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_05_ReentrantLock_Lock_Unlock_Finally.md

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
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_06_ConcurrentHashMap_Weakly_Consistent_Iteration.md

# Topic 06 — ConcurrentHashMap, Weakly Consistent Iteration aur Ordering

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 8 sourced entries: S02 Q2, S07 Q17, S11 Q23, S19 Q22, S20 Q19, S33 Q1, S29 Q19, S30 Q18.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. Thread-safe collection ka matlab

`ConcurrentHashMap<K,V>` shared map par multiple readers/writers ko efficiently support karta hai. `put`, `get`, `remove` individual operations thread-safe hoti hain. Lekin `if (!map.containsKey(k)) map.put(k,v)` **compound transaction nahi**; uske liye `putIfAbsent` ya `computeIfAbsent` use kar sakte ho.

## 2. Weakly consistent iterator

```java
ConcurrentHashMap<String,Integer> m = new ConcurrentHashMap<>();
m.put("A",1); m.put("B",2);
Thread updater = new Thread(() -> m.put("C",3));
updater.start();
for (var entry : m.entrySet()) System.out.println(entry);
```

Iteration concurrently modified map par **`ConcurrentModificationException` fail-fast behavior nahi** deti. Nayi entry iterator ko dikh bhi sakti hai ya miss bhi ho sakti hai. **Weakly consistent** ≠ “exact frozen snapshot” aur ≠ “every update visible immediately”.

### Crucial source trap

PDF mein kuch options show karte hain `D` pehle, `A B C` baad. CHM per-key operations thread-safe hain aur global insertion order guarantee nahi, lekin Java implementation mein given small keys ki traversal order har arbitrary permutation nahi necessarily possible. Isliye **core reliable rule**: CME absence + optional concurrent addition visibility + unspecified iteration order; source marked output strings ko pedagogical examples samjho, strict all-JVM exhaustive claims nahi.

## 3. `join()` before iteration vs after

```java
updater.start();
updater.join();
for (var e: m.entrySet()) System.out.println(e);
```

Ab updater finish, so new entry present before iteration. `join()` happens-before relation ensure karta hai. Note: map threadsafe na bhi ho (`LinkedHashMap`) lekin **agar only updater modifies and join before traversal**, concurrent modification during iteration nahi hoga.

## 4. CHM limits

- `null` keys/values allowed **nahi**.
- Order guaranteed **nahi**.
- `size()` concurrent updates ke beech changing observation de sakta hai.
- Multi-step invariant needing multiple keys ke liye suitable additional synchronization/design chahiye.

## 5. Important methods

| API | Role |
|---|---|
| `putIfAbsent(k,v)` | Only missing key par put |
| `compute(k, fn)` | Per-key remapping atomically |
| `merge(k, v, fn)` | Existing value combine |
| `entrySet().iterator()` | Weakly consistent traversal |
| `replace(k, old, new)` | Conditional atomic replacement |

**Exam clue:** `new ConcurrentHashMap` + `start` + `entrySet` + no `join` → update visible or missing; no CME for iterator.


## 6. Collection family beyond `ConcurrentHashMap`

Week 11 syllabus ke liye **sirf CHM exam snippets sufficient nahi**. Real applications mein collection choose karte waqt access pattern samajhna zaroori hai:

| Collection | Best for | Iterator behavior | Watch out |
|---|---|---|---|
| `ConcurrentHashMap` | Frequent concurrent get/put | Weakly consistent | No null keys/values; no guaranteed key order |
| `CopyOnWriteArrayList` | Many reads, very few writes | Snapshot at iterator creation | Every mutation copies backing array; expensive for frequent writes |
| `Collections.synchronizedList(new ArrayList<>())` | Basic synchronized list operations | Ordinary iterator; manual synchronization during iteration | Wrapper alone does **not** make iteration atomic |
| `ConcurrentLinkedQueue` | Nonblocking multi-thread queue operations | Weakly consistent | `poll()` may return null on empty; not a waiting queue |
| `ArrayBlockingQueue` | Bounded producer-consumer | Weakly consistent iterator | `put()` can wait if full; `take()` can wait if empty |
| `ConcurrentSkipListMap` | Sorted concurrent key-value entries | Weakly consistent, sorted order | Generally higher overhead than CHM |

### `CopyOnWriteArrayList` ka example

```java
CopyOnWriteArrayList<String> xs = new CopyOnWriteArrayList<>();
xs.add("A");
Iterator<String> it = xs.iterator();   // snapshot created: [A]
xs.add("B");
while (it.hasNext()) System.out.println(it.next());
```

Output `A`, not `A B`—iterator snapshot pe based hai. Ye *different* mechanism hai from CHM's weakly consistent live traversal.

### Synchronized wrapper iterator trap

```java
List<Integer> list = Collections.synchronizedList(new ArrayList<>());
// While another thread may modify it:
synchronized (list) {
    for (int x : list) System.out.println(x);
}
```

Manual `synchronized(list)` required when you need a single consistent iteration while mutations also use the wrapper lock.

### Choosing the right one

- Unique key → value, many concurrent updates → `ConcurrentHashMap`.
- Sorted keys + concurrent access → `ConcurrentSkipListMap`.
- Event/task processing with wait-on-empty → `BlockingQueue`.
- Event listener list read many times, changed occasionally → `CopyOnWriteArrayList`.
- For one-off small program where concurrency unnecessary → normal collection simpler.

## 7. Single operation safety vs compound business invariant

```java
if (map.get("stock") >= 1) {
    map.put("stock", map.get("stock") - 1);
}
```

Even on a CHM, two threads can both see old stock before either update. CHM guarantees map structural correctness, **not** the whole 3-step business transaction. For one-key update use `map.compute("stock", (k,v) -> v>0 ? v-1 : v)` or protect higher-level state with lock. Source questions use CHM **iteration**, but broader topic includes atomic composite operations.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 03 — S02 Q2 (2022-12-11) · Source PDF page(s) 3

**Original question statement**

> ConcurrentHashMap is a hash table implementation that supports full concurrency of retrievals and high expected concurrency for updates. All operations on this collection are thread-safe. Consider the code given below that uses a ConcurrentHashMap, and answer the question that follows. Which of the following is NOT true about the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;

class Example extends Thread {
    Map siMap;
    //Constructor is defined here
    public void run() { siMap.put("D",4); }
}
public class FClass {
    public static void main(String[] args) {
        Map<String,Integer> siMap = new ConcurrentHashMap<String,Integer>();
        String[] str = {"A","B","C"};
        Integer[] arr = {1,2,3};
        for(int i=0; i<str.length; i++) siMap.put(str[i],arr[i]);
        Example t = new Example(siMap);
        t.start();
        Set s = siMap.entrySet();
        Iterator itr = s.iterator();
        while (itr.hasNext()) {
            Map.Entry m = (Map.Entry) itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
This program may generate: A => 1
B => 2
C => 3
D => 4
```


**C.**

```text
This program may generate: D => 4
A => 1
B => 2
C => 3
```


**D.**

```text
This program may generate: A => 1
B => 2
C => 3
```


> **Source limitation / accuracy note:** Constructor omitted in PDF; source options treat it as correctly initialized. Option order examples conceptual; actual CHM traversal order is implementation-dependent.

#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Question decoding:** `ConcurrentHashMap` entry iterator writer ke saath run ho raha hai. Kya CME possible hai?

**Step 1:** A=1,B=2,C=3 initial data. **Step 2:** Worker asynchronously D=4 insert karta hai. **Step 3:** Main simultaneously iterator use karta hai. `ConcurrentHashMap` iterator weakly consistent hota hai → structural update par `ConcurrentModificationException` throw nahi karta. Thus A statement **NOT true**.

**Step 4:** D insert hone se pehle iterator finish ho toh D skip, D insert early ho toh visible ho sakta. **B/C/D** source options are alternative conceptual observations. Exact `D`-first ordering guarantee/may-occur claim portable guarantee nahi; API contract kehta hai **no defined iteration order**; kuch concrete runtime ordering expectations match na kar sakti hain.

**Final source answer: A.**

#### Counterexample / naya question ka pattern

Replace `ConcurrentHashMap` with `HashMap`, remove synchronization → structural concurrent modification can trigger CME. Add `t.join()` before iteration → D present before traversal; still no intrinsic order guarantee for CHM.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 08 — S07 Q17 (2023-12-24) · Source PDF page(s) 8

**Original question statement**

> ConcurrentHashMap supports full concurrency of retrievals and high expected concurrency for updates; all operations are thread-safe. Which of the following is NOT true?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;

class Example extends Thread {
    Map siMap;
    //Constructor is defined here
    public void run() { siMap.put("D",4); }
}
public class FClass {
    public static void main(String[] args) {
        Map<String,Integer> siMap = new ConcurrentHashMap<String,Integer>();
        String[] str = {"A","B","C"};
        Integer[] arr = {1,2,3};
        for(int i=0; i<str.length; i++) siMap.put(str[i],arr[i]);
        Example t = new Example(siMap);
        t.start();
        Set s = siMap.entrySet();
        Iterator itr = s.iterator();
        while (itr.hasNext()) {
            Map.Entry m = (Map.Entry) itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
This program may generate: A => 1
B => 2
C => 3
D => 4
```


**C.**

```text
This program may generate: D => 4
A => 1
B => 2
C => 3
```


**D.**

```text
This program may generate: A => 1
B => 2
C => 3
```


> **Source limitation / accuracy note:** Source uses omitted constructor; treat as initialized in the intended logic. CHM output permutations should not be treated as guaranteed.

#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Same concept as S02 Q2, repeated paper.** Initial A/B/C already inserted, `t.start()` asynchronously D inserts, main entry iterator without join. `ConcurrentHashMap` weakly-consistent iterator *fail-fast structural modification exception nahi* deta, so **A NOT true**.

**Difference in wording:** Here options say “generates” whereas source on earlier paper “may generate”. Naya key D view mein aana guaranteed nahi; therefore aap **guaranteed outputs** aur **possible outputs** ko confuse mat karo. Source answer A assumes possibility-oriented examples.

#### Counterexample / naya question ka pattern

Put `t.join()` before iterator: D logically definitely present, but iteration order still unspecified. Replace with fail-fast `LinkedHashMap` modified during iteration: CME may occur.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 11 — S11 Q23 (2024-04-28) · Source PDF page(s) 12

**Original question statement**

> Consider the code below. Which of the following is NOT true?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;
class Example extends Thread {
    Map cuMap;
    Example(Map m) { this.cuMap = m; }
    public void run() { cuMap.put("D", "Dog"); }
}
public class Test {
    public static void main(String[] args) {
        Map<String,String> cuMap = new ConcurrentHashMap();
        String[] str = {"A","B","C"};
        String[] arr = {"Apple","Bat","Cat"};
        for (int i=0;i<str.length;i++) cuMap.put(str[i],arr[i]);
        Example t = new Example(cuMap);
        t.start();
        Set s = cuMap.entrySet();
        Iterator itr = s.iterator();
        while(itr.hasNext()) {
            Map.Entry m = (Map.Entry)itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
A => Apple
B => Bat
C => Cat
D => Dog
```


**C.**

```text
D => Dog
A => Apple
B => Bat
C => Cat
```


**D.**

```text
A => Apple
B => Bat
C => Cat
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

`ConcurrentHashMap` internal synchronization strategy structural insertion ke during iteration CME **nahi** throw karti. Worker can put D before/during/after traversal, so D may be visible or absent. **A NOT true; source B/C/D are sample observations.**

**Technical nuance:** Although `ConcurrentHashMap` has no API-mandated order, different permutations of these specific small string keys are not all guaranteed possible on every JDK. Focus invariant: weakly consistent iterator + no CME + concurrent key may or may not be seen.

#### Counterexample / naya question ka pattern

If `t.join()` before loop, all four entries exist when traversal starts; order still unspecified.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 13 — S19 Q22 (2024-09-01) · Source PDF page(s) 14

**Original question statement**

> Which of the following statements is true about the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;
class Example extends Thread {
    Map cuMap;
    Example(Map m) { this.cuMap = m; }
    public void run() { cuMap.put(4, "Four"); }
}
public class Test {
    public static void main(String[] args) {
        Map<Integer,String> cuMap = new ConcurrentHashMap();
        Integer[] iarr = {1,2,3};
        String[] arr = {"One","Two","Three"};
        for(int i=0; i<iarr.length; i++) cuMap.put(iarr[i], arr[i]);
        Example t = new Example(cuMap);
        t.start();
        Set s = cuMap.entrySet();
        Iterator itr = s.iterator();
        while(itr.hasNext()) {
            Map.Entry m = (Map.Entry)itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
1 => One
2 => Two
3 => Three
4 => Four
```


**C.**

```text
1 => One
2 => Two
3 => Three
```


**D.**

```text
The program always prints
1 => One
2 => Two
3 => Three
4 => Four
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Question direction:** choose *true* statements. A false: CHM iterator does not fail-fast. B potentially D seen; C potentially D not seen. D false: worker not joined → no guarantee D will be visible before traversal.

**Source B,C.** Numeric keys not sorting guarantee; displayed order in options is illustrative. Difference vs Q3: Q3 asks NOT true, so selection A.

#### Counterexample / naya question ka pattern

Add `t.join()` before iterator: D present by iteration, so absence option C no longer valid (assuming no other modifications).

**Answer key (explanation ke baad): B, C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 16 — S20 Q19 (2025-04-13) · Source PDF page(s) 17–18

**Original question statement**

> Which of the following is/are true about the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.concurrent.ConcurrentHashMap;
class UpdaterThread extends Thread {
    private ConcurrentHashMap<String,Integer> map;
    public UpdaterThread(ConcurrentHashMap<String,Integer> m) { map=m; }
    public void run() { map.put("C",3); map.put("D",4); }
}
class IteratorThread extends Thread {
    private ConcurrentHashMap<String,Integer> map;
    public IteratorThread(ConcurrentHashMap<String,Integer> m) { map=m; }
    public void run() {
        for (String key : map.keySet())
            System.out.println(key + ": " + map.get(key));
    }
}
public class Test {
    public static void main(String[] args) {
        ConcurrentHashMap<String,Integer> map = new ConcurrentHashMap<>();
        map.put("A",1); map.put("B",2);
        UpdaterThread updaterThread = new UpdaterThread(map);
        IteratorThread iteratorThread = new IteratorThread(map);
        updaterThread.start(); iteratorThread.start();
        try { updaterThread.join(); iteratorThread.join(); }
        catch (InterruptedException e) { e.printStackTrace(); }
        System.out.println("Final Map: " + map);
    }
}
```

**Original options**

**A.**

```text
A: 1
B: 2
C: 3
D: 4
Final Map: {A=1, B=2, C=3, D=4}
```


**B.**

```text
C: 3
D: 4
Final Map: {A=1, B=2, C=3, D=4}
```


**C.**

```text
A: 1
B: 2
C: 3
Final Map: {A=1, B=2, C=3, D=4}
```


**D.**

```text
B: 2
A: 1
Final Map: {A=1, B=2}
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Two phases: (1) workers interleave; (2) main joins then final print.** Updater always inserts C and D (code order C then D). Iterator may run early/late and observe some concurrent entries. Main `join()` both, so final map contains **A,B,C,D regardless of what iterator printed**.

**A:** updater finished first, iterator sees all entries—source possible. **C:** iterator sees A,B,C but D not yet, then updater finishes; final map still all four—source possible. **D:** final map A,B only impossible because updater joined. **B:** only C,D printed while A,B initial always present and CHM traversal under normal non-removing conditions would not omit those initial keys; source excludes B.

**Source answer A,C.** Actual CHM iteration ordering beyond API guarantee is not prescribed; focus partial visibility and guaranteed final map.

#### Counterexample / naya question ka pattern

Move final print before joins: could print `{A=1,B=2}` before updater. Add `Thread.sleep` instead of joins: not sufficient guarantee of final state.

**Answer key (explanation ke baad): A, C**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 21 — S33 Q1 (2025-12-18) · Source PDF page(s) 24

**Original question statement**

> Which of the following is NOT true about the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;
class AddEntry extends Thread {
    Map map;
    AddEntry(Map m) { this.map=m; }
    public void run() { map.put("Z",100); }
}
public class ConMapExample {
    public static void main(String[] args) {
        Map<String,Integer> myMap = new ConcurrentHashMap<>();
        String[] keys = {"X","Y"};
        Integer[] values = {10,20};
        for (int i=0;i<keys.length;i++) myMap.put(keys[i],values[i]);
        AddEntry t = new AddEntry(myMap);
        t.start();
        Set s = myMap.entrySet();
        Iterator itr = s.iterator();
        while(itr.hasNext()) {
            Map.Entry m = (Map.Entry)itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
X => 10
Y => 20
Z => 100
```


**C.**

```text
Z => 100
X => 10
Y => 20
```


**D.**

```text
X => 10
Y => 20
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Same invariant as Q3/Q8/Q11.** CHM entrySet iterator is weakly consistent → no CME. Worker adds Z asynchronously. During traversal Z may or may not be observed; X,Y initial always present. **Source NOT true A.**

Map iteration **order unspecified** in API; don't memorize exact permutation from option C as a general guarantee. Always reason from collection type, timing and option quantifier.

#### Counterexample / naya question ka pattern

Use `t.join()` before loop → Z present before traversal. Use ordinary LinkedHashMap without join → concurrent structural update risk.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 24 — S29 Q19 (2026-05-06) · Source PDF page(s) 27

**Original question statement**

> Which of the following is NOT true about the code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;
class SquareMapUpdater extends Thread {
    Map squareMap;
    SquareMapUpdater(Map m) { this.squareMap=m; }
    public void run() { squareMap.put(4,"Sixteen"); }
}
public class Test {
    public static void main(String[] args) {
        Map<Integer,String> squareMap = new ConcurrentHashMap();
        Integer[] iarr = {1,2,3};
        String[] arr = {"One","Four","Nine"};
        for(int i=0;i<iarr.length;i++) squareMap.put(iarr[i],arr[i]);
        SquareMapUpdater t = new SquareMapUpdater(squareMap);
        t.start();
        Set s = squareMap.entrySet();
        Iterator itr = s.iterator();
        while(itr.hasNext()) {
            Map.Entry m = (Map.Entry)itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
1 => One
2 => Four
3 => Nine
4 => Sixteen
```


**C.**

```text
4 => Sixteen
1 => One
2 => Four
3 => Nine
```


**D.**

```text
1 => One
2 => Four
3 => Nine
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

CHM weak iterator → no CME, hence **A NOT true**. Worker may add 4 before iterator reaches it or after iterator already advanced, so include-or-skip new entry depending timing. Source B/C/D present illustrative orders. Exact permuted sequence is not an API guarantee; focus collection properties.

**Answer A.** Link Q13 numeric keys and Q21 string keys: same reasoning different data values.

#### Counterexample / naya question ka pattern

Replace CHM with `LinkedHashMap`, add `t.join()` before iteration → deterministic insertion-order 1,2,3,4. Without join, thread safety absent.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 27 — S30 Q18 (2026-09-13) · Source PDF page(s) 32–33

**Original question statement**

> Which statement is NOT true about the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;
class VehicleUpdater extends Thread {
    Map<String,String> vehicleMap;
    VehicleUpdater(Map<String,String> m) { vehicleMap=m; }
    public void run() { vehicleMap.put("D","Bus"); }
}
public class TrafficManagement {
    public static void main(String[] args) {
        Map<String,String> vehicleMap = new ConcurrentHashMap<>();
        String[] vehicleId = {"A","B","C"};
        String[] vehicleType = {"Car","Bike","Truck"};
        for(int i=0;i<vehicleId.length;i++)
            vehicleMap.put(vehicleId[i],vehicleType[i]);
        VehicleUpdater t = new VehicleUpdater(vehicleMap);
        t.start();
        Set<Map.Entry<String,String>> s = vehicleMap.entrySet();
        Iterator<Map.Entry<String,String>> itr = s.iterator();
        while(itr.hasNext()) {
            Map.Entry<String,String> m = itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
A => Car
B => Bike
C => Truck
D => Bus
```


**C.**

```text
D => Bus
A => Car
B => Bike
C => Truck
```


**D.**

```text
A => Car
B => Bike
C => Truck
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

CHM iterator weakly consistent: structural update during iteration does not trigger CME. Therefore **NOT true A**. D insertion may be observed or not depending scheduling. Source output options show possible illustrative sequences, but order not specified by API. `t.start()` doesn't mean D always inserted before iterating.

**Answer A.** Compare Q11 (`Dog` instead of `Bus`) and Q24 (`Sixteen` instead of `Bus`)—all same family.

#### Counterexample / naya question ka pattern

Add `t.join()` before iterator: D definitely exists. Replace CHM with `LinkedHashMap` and no join → unsafe concurrent traversal.

**Answer key (explanation ke baad): A**  
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_07_HashMap_LinkedHashMap_FailFast_Iteration.md

# Topic 07 — HashMap, LinkedHashMap, Fail-Fast Iterators aur join()

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 3 sourced entries: S01 Q20, S14 Q13, S21 Q12.

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## 1. HashMap vs LinkedHashMap vs ConcurrentHashMap

| Map | Ordering guarantee | Thread safety | Typical iterator |
|---|---|---|---|
| `HashMap` | No iteration order guarantee | Not safe for concurrent unsynchronized mutation | Fail-fast on detected structural change (best effort) |
| `LinkedHashMap` | Insertion order by default | Not safe for concurrent unsynchronized mutation | Fail-fast (best effort) |
| `TreeMap` | Comparator/natural sorted keys | Not safe for concurrent unsynchronized mutation | Fail-fast (best effort) |
| `ConcurrentHashMap` | No fixed order | Concurrent operations supported | Weakly consistent |

## 2. `ConcurrentModificationException` exact meaning

CME often tab aati hai jab **fail-fast iterator** map ki structural modification detect karta hai (same thread se bhi ho sakta hai). Concurrent thread hone se **har execution CME guaranteed nahi**. Fail-fast behavior is a best-effort bug detector, not a correctness guarantee.

```java
Map<String,Integer> m = new LinkedHashMap<>();
m.put("A",1);
for (String k : m.keySet()) m.put("B",2); // typical CME
```

## 3. `join` se concurrency ka risk kaise remove hota hai?

```java
Thread updater = new Thread(() -> map.put("D",4));
updater.start();
updater.join();
for (var e : map.entrySet()) System.out.println(e);
```

`join()` return tak mutation finish. Agar baad mein aur threads write nahi kar rahe, iteration safe rahegi. `LinkedHashMap` insertion order `A,B,C,D` preserve karega.

## 4. `Map.toString` vs iterator

`System.out.println(map)` internally map entries traverse karta hai. Non-thread-safe map par concurrent structural changes aane se surprising output/exception possible hai. Isko synchronized code ke alag contexts mein trace karo.

Counterexample: `HashMap` par shared map ka update `join()` se pehle finish karvao; traversal ke waqt writer inactive ho toh CME ka reason nahi bachta, despite `HashMap` itself thread-safe nahi.


---

## Original IITM PYQs (questions first, answers after full explanation)


---

### PYQ 01 — S01 Q20 (2022-08-07) · Source PDF page(s) 1

**Original question statement**

> Consider the following code. Which of the following is/are NOT possible output(s)?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
class Operations extends Thread {
    private Map<String, Integer> m;
    public Operations(Map<String, Integer> m1) { this.m = m1; }
    public void update() { m.put("ravi", 40); }
    public void display() { System.out.println(m); }
    public void run() { update(); display(); }
}
public class Test {
    public static void main(String[] args) {
        Map<String,Integer> m = new LinkedHashMap<String,Integer>();
        m.put("ram", 23);
        Operations o1 = new Operations(m);
        Operations o2 = new Operations(m);
        o2.start();
        o1.start();
    }
}
```

**Original options**

**A.**

```text
{ram=23, ravi=40}
{ram=23, ravi=40}
```


**B.**

{ram=23, ravi=40}

**C.**

The code may generate ConcurrentModificationException

**D.**

```text
{ravi=40, ram=23}
{ram=23, ravi=40}
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Kya poochha hai?** Multiple thread outputs mein *NOT possible* statements choose karni hain. Dono `Operations` same `LinkedHashMap m` share karte hain.

**Step 1:** `m.put("ram",23)` initial entry banata hai. **Step 2:** `o2` aur `o1` dono same key `ravi` ko `40` update karte hain, alag map nahi. **Step 3:** Har `run` mein `update()` ke baad exactly ek `display()`. Normal completion par **2 print calls** honge, isliye B (sirf ek print) reject.

**Step 4:** `LinkedHashMap` insertion order `ram` then `ravi` hota hai. Option D ka `{ravi=40, ram=23}` normal single-map print order nahi hoga, isliye D reject. **A** possible: first thread updates and prints, then second does same. **C** source ke hisab se possible because unsynchronized `LinkedHashMap` traversal ke during structural update overlap kar sakta hai; fail-fast exception detection guaranteed nahi.

**Correct options (NOT possible): B, D.**

#### Counterexample / naya question ka pattern

Change map to `ConcurrentHashMap`: concurrent modification iterator failure ka risk remove hota hai, lekin insertion order nahi milega. Change to `synchronizedMap` plus externally synchronized iteration: map operations safer, but multiple actions ka atomic block still explicitly needed.

**Answer key (explanation ke baad): B, D**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 15 — S14 Q13 (2024-12-22) · Source PDF page(s) 16

**Original question statement**

> Which of the following is true about the output of this code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
import java.util.concurrent.*;
class Example extends Thread {
    private Map siMap;
    public Example(Map m) { this.siMap = m; }
    public void run() { siMap.put("Egg",4); }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Map<String,Integer> siMap = new LinkedHashMap<String,Integer>();
        String[] str = {"Apple","Banana","Carrot"};
        Integer[] arr = {1,2,3};
        for (int i=0;i<str.length;i++) siMap.put(str[i],arr[i]);
        Example t = new Example(siMap);
        t.start();
        t.join();
        Set s = siMap.entrySet();
        Iterator itr = s.iterator();
        while(itr.hasNext()) {
            Map.Entry m = (Map.Entry)itr.next();
            System.out.println(m.getKey()+" => "+m.getValue());
        }
    }
}
```

**Original options**

**A.**

This program may generate ConcurrentModificationException.

**B.**

```text
Apple => 1
Banana => 2
Carrot => 3
Egg => 4
```


**C.**

This program results in a deadlock.

**D.**

```text
Apple => 1
Banana => 2
Carrot => 3
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Step 1:** `LinkedHashMap` stores insertion sequence Apple, Banana, Carrot. **Step 2:** start worker which inserts Egg. **Step 3:** `t.join()` waits until insertion finished. **Step 4:** main iterates after all writes; insertion order now Apple,Banana,Carrot,Egg. No other thread is modifying during traversal.

**Answer B.** A wrong: this particular flow has no concurrent structural modification during iteration. C wrong: main joins worker, worker does not join main. D wrong: Egg inserted before join returns.

#### Counterexample / naya question ka pattern

Remove `t.join()` → Egg may be absent/present; if writer structurally modifies LinkedHashMap during traversal, CME may occur. Replace with CHM → CME absent but insertion order not guaranteed.

**Answer key (explanation ke baad): B**  
**Link:** Source audit / recurring patterns · Topic index


---

### PYQ 19 — S21 Q12 (2025-08-31) · Source PDF page(s) 22

**Original question statement**

> Which of the following is true about the given code?

**Java code from source (typed transcription; whitespace and clearly needed imports normalized)**

```java
import java.util.*;
class MarksUpdater extends Thread {
    private Map<String,Integer> studentMarks;
    public MarksUpdater(Map<String,Integer> marks) { studentMarks=marks; }
    public void run() { studentMarks.put("Priya",91); }
}
public class StudentMarksList {
    public static void main(String[] args) throws InterruptedException {
        Map<String,Integer> marks = new LinkedHashMap<>();
        marks.put("Amit",88);
        marks.put("Sneha",93);
        marks.put("Ravi",76);
        Thread updater = new MarksUpdater(marks);
        updater.start();
        updater.join();
        for (Map.Entry<String,Integer> entry : marks.entrySet())
            System.out.println(entry.getKey()+" => "+entry.getValue());
    }
}
```

**Original options**

**A.**

This program may throw a ConcurrentModificationException.

**B.**

```text
Amit => 88
Sneha => 93
Ravi => 76
Priya => 91
```


**C.**

```text
Sneha => 93
Priya => 91
Ravi => 76
Amit => 88
```


**D.**

```text
Amit => 88
Sneha => 93
Ravi => 76
```


#### Question mein poochha kya hai?

Yahan question collection/thread execution ka precise behavior determine karna hai. **Option select karne se pehle** thread, shared state, scheduling constraint aur relevant Java API ki guarantee identify karo.

#### Step-by-step reasoning (Roman Hinglish)

**Source vs code check:** `LinkedHashMap` default insertion-order; A,S,R initial, updater inserts Priya. Because `updater.join()` BEFORE iteration, Priya added before loop. So output A,S,R,P guaranteed, **B**.

A false for this code's execution ordering (no concurrent modification during loop), C wrong order, D missing Priya. The original map isn't thread-safe in general, but **non-overlapping** modification and iteration safe.

#### Counterexample / naya question ka pattern

Remove `updater.join()` and traverse immediately → possible missing Priya or CME depending on timing. Replace `LinkedHashMap` with `HashMap` → insertion order guarantee lost.

**Answer key (explanation ke baad): B**  
**Link:** Source audit / recurring patterns · Topic index


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: Topic_08_Producer_Consumer_Wait_Notify_Conditions.md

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

> **Next:** Topic index par wapas jao.


---

# File: Topic_09_Visibility_Volatile_Atomic_Advanced_Traps.md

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

> **Next:** Topic index par wapas jao.


---

# File: Topic_10_Mixed_PYQ_Reasoning_New_Patterns.md

# Topic 10 — Mixed PYQ Strategy, Counterexamples aur Unseen Practice

> **Java Week 11 · Concurrent Programming 2 · Roman Hinglish**  
> **Teaching goal:** Kisi beginner ko topic ki normal working samjhana, sirf exam output yaad nahi karwana.  
> **PYQs:** 0 sourced entries: No direct Week 11 PYQ (syllabus theory + original practice).

**How to read:** Pehle theory ko samjho → example dry-run karo → original PYQ code khud trace karo → explanation aur counterexample compare karo. Original Java question/code/options English mein hain; teaching Hinglish mein hai.

---


## Master problem-solving method

Unseen Java concurrency PYQ ko 7 passes mein solve karo:

1. **Objects:** kaunsa object actually create hota hai? `static` vs instance fields?
2. **Thread ownership:** kis `Runnable`/`Thread` mein kaunsa `run` chalega?
3. **Shared state:** saare workers ka `resource`/`map` **same instance** hai?
4. **Locks:** `synchronized` kis receiver/monitor par? `ReentrantLock` shared hai?
5. **Ordering:** `start`/`join`/`sleep`/`wait` se kaunse events guaranteed pehle hain?
6. **Data structure:** `LinkedHashMap` insertion order vs `ConcurrentHashMap` weak consistency?
7. **Quantifiers:** “possible”, “always”, “NEVER”, “NOT true” ko accurately interpret karo.

## Error patterns

| Exam word | What you need |
|---|---|
| `may output` | At least one legal schedule demonstrates it |
| `will always` | Every legal schedule satisfies it |
| `never` | No legal schedule can produce it |
| `choose all` | Each option independently check |
| `NOT true` | False statement select, not true ones |

**Critical subtlety:** Systematically enumerate logical states, but do not claim arbitrary maps' iteration permutations as specified Java behavior. Mark differences between source-key assumption and API contract.

## 12 unseen exercises (first attempt without solutions)

1. Two threads call a shared synchronized `reserve(1)` with 1 available. Can both succeed?
2. Same code but two distinct `Booking` instances. Can both succeed?
3. 2 parking spots, three workers. How many success lines guaranteed?
4. Two threads update a single `AtomicInteger` 500 times each; `join` both. Final value?
5. Same with plain `int`, no synchronization: why not guaranteed 1000?
6. `HashMap` iterator created then same thread adds new key. What may happen?
7. `ConcurrentHashMap` iterator while another thread adds a key. Is CME expected?
8. `LinkedHashMap` updater `join` before iteration. Why insertion order survives?
9. `wait()` called without owning the monitor. What exception?
10. One thread calls `notifyAll`. Does it immediately release lock?
11. `volatile` flag stops a loop; does it make `counter++` atomic?
12. Why `sleep(500)` can't replace `join()` for correctness?

### Worked answer key

1. No, same monitor + 1 unit allows only one success.
2. Yes, distinct resource instances, each has its own ticket.
3. Exactly two successes and one failure if each requests one spot.
4. 1000, with both completed.
5. Lost updates due to read-modify-write interleaving.
6. Often CME for structural modification (fail-fast, best effort).
7. No CME from CHM's weakly consistent iterator; new key may be observed or skipped.
8. Mutation finished and ordered map maintains insertion order.
9. `IllegalMonitorStateException`.
10. No; lock held until synchronized block/method exits.
11. No, volatile visibility doesn't make compound increment atomic.
12. Time delay no guaranteed completion/visibility relation equivalent to join.

> Revision loop: Ek PYQ khud trace karo, answer unlock karo, phir `synchronized` remove / `join` move / collection replace karke changes predict karo.


## 8 extra applied challenges

13. Synchronized counter ka `get()` unsynchronized hai. Kya stale read possible ho sakta hai? **Yes**, if no happens-before relationship.
14. Two `synchronized` instance methods of *different* objects: kya mutually block karengi? **No**.
15. `static synchronized` method par lock kis object ka? **Class object's monitor**, e.g. `Counter.class`.
16. `ConcurrentHashMap` par `containsKey` then `put`: kya entire pair atomic? **No**. `putIfAbsent` use karo.
17. One worker calls `synchronized(lock){ lock.wait(); }`, another `notifyAll()`. Does worker immediately resume? **No**, must reacquire lock and re-check condition.
18. Plain `int` counter increment ke liye `AtomicInteger` vs `volatile`: which guarantees correctness? **AtomicInteger**.
19. After `t.start(); t.join();`, can t's printed output be missing when `join` returns normally? **No**, assuming its run prints before terminating and no failure.
20. Two concurrent threads `map.put("K",1)` and `map.put("K",2)` in CHM: what values can final K have? **1 or 2**, according to last completed write.

## Mixed case: Collection + lock + join together

```java
Map<String,Integer> totals = new ConcurrentHashMap<>();
Thread t = new Thread(() -> totals.merge("A", 2, Integer::sum));
totals.put("A", 5);
t.start();
t.join();
System.out.println(totals.get("A"));
```

Output always `7` (given no other writer). Why? `merge` atomically combines per key, and `join` orders final read after update. Compare with `int old=map.get("A"); map.put("A",old+2)`—this read-then-write compound operation isn't generally atomic across threads.

## Exam-day 30-second checklist

- `new Thread()` or `implements Runnable`? `run()` actually invoked how?
- `join()` worker vs main? `sleep` guesses banned.
- Check source's `possible`, `never`, `always`, `NOT true`.
- Same monitor object? Same map instance? `static`?
- Key ordering? `LinkedHashMap` ordered, CHM unordered.
- Source snippet complete runnable or omitted constructor?
- Mark source intended answer vs Java guarantees when different.


---

## Original PYQ coverage

Is sub-topic ka direct question supplied Week 11 bank mein nahi mila. Upar ki theory **supplementary syllabus teaching** hai; invented PYQ nahi.


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** Topic index par wapas jao.


---

# File: SOURCE_AUDIT.md

# Source Audit — Week 11 PYQ bank

PDF file: `Java_week_11_QP.pdf` (35 pages), transcribed from visible original question pages. **29 / 29 source entries have text question, code, and options.** The original source answer is retained and the reasoning explains exam-intended behavior versus stricter Java semantics when relevant. Some imports/whitespace are normalized in typed code; omitted constructor bodies are preserved as placeholders.

| PYQ | Source reference | PDF page(s) | Primary topic | Source answer |
|---:|---|---|---|---|
| 01 | S01 Q20 | 1 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | **B, D** |
| 02 | S01 Q23 | 2 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **C, D** |
| 03 | S02 Q2 | 3 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 04 | S02 Q13 | 4–5 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **B** |
| 05 | S02 Q22 | 5 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **C** |
| 06 | S05 Q16 | 6 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **B** |
| 07 | S05 Q21 | 7 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, D** |
| 08 | S07 Q17 | 8 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 09 | S07 Q21 | 9–10 | Java Monitors, synchronized aur Lock Ownership | **C, D** |
| 10 | S11 Q21 | 11 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 11 | S11 Q23 | 12 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 12 | S19 Q21 | 13 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 13 | S19 Q22 | 14 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **B, C** |
| 14 | S14 Q9 | 15–16 | ReentrantLock, try/finally aur Atomic Resource Updates | **B, C** |
| 15 | S14 Q13 | 16 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | **B** |
| 16 | S20 Q19 | 17–18 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A, C** |
| 17 | S20 Q20 | 19–20 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 18 | S21 Q11 | 21 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **B** |
| 19 | S21 Q12 | 22 | HashMap, LinkedHashMap, Fail-Fast Iterators aur join() | **B** |
| 20 | S21 Q22 | 23 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, B** |
| 21 | S33 Q1 | 24 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 22 | S33 Q8 | 25 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |
| 23 | S33 Q9 | 26 | Java Monitors, synchronized aur Lock Ownership | **B, C** |
| 24 | S29 Q19 | 27 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 25 | S29 Q23 | 28–29 | Java Monitors, synchronized aur Lock Ownership | **A, B** |
| 26 | S30 Q15 | 30–31 | Thread Lifecycle, start(), join(), sleep() aur Output Ordering | **A** |
| 27 | S30 Q18 | 32–33 | ConcurrentHashMap, Weakly Consistent Iteration aur Ordering | **A** |
| 28 | S30 Q21 | 33–34 | Processes, Threads, Runnable aur Execution Model | **D** |
| 29 | S30 Q23 | 34–35 | Shared Object Booking, Inventory aur Atomic Check-Then-Act | **A, C** |

## Important source limitations and technical caveats

1. **Source placeholders / fill-in-the-blank (not compilable as-is):** PYQ 02, 03, 04, 05, 08, 14, 28. The original comments say constructors/batches have been defined, but they are omitted in the displayed code. Their expected answer assumes intended initialization; PYQ 28 requires the LINE 1 keyword phrase to be filled. Topic files preserve these placeholders instead of inventing original code.
2. **PYQ 04 busy-wait:** Source marks B (`||`) as correct logical waiting condition. But the field `max` is non-volatile and the loop has no happens-before guarantee. To guarantee correctness on real Java, join both worker threads. This distinction is explained.
3. **CHM output permutations:** API contract guarantees weakly consistent, non-fail-fast iterators; **not every arbitrary key permutation is necessarily observable in every JDK implementation**. Source outputs indicate alternate exam-intended sequences; don't treat those examples as fixed runtime promises.
4. **PYQ 18 English wording:** Source B describes 20/30 “in an interleaved manner”; this is the general concurrency category, but strict alternation isn't guaranteed and one may finish first. Notes explain B as exam intent.
5. **Fail-fast caution:** Ordinary map's `ConcurrentModificationException` is best-effort, *not* automatic for every concurrent mutation. Concurrent use without synchronization is not safe just because an exception didn't occur.
6. **`synchronized` object identity:** All booking questions share the same resource object. Changing resource to separate instances changes outcomes entirely.

## Compilation spot-check

22 source-code transcriptions without intentional omissions/blanks were compiled successfully with Java 17. The other 7 were intentionally excluded from compilation because the question source supplies an omitted constructor/batch or a fill-in-the-blank keyword. Compile success is a syntax check only, not proof of a unique concurrent output.

## Exact repetition links

- PYQ 03 and PYQ 08 are effectively the same `D=4` concurrent map problem.
- PYQ 10, 12 and 29 are 1-seat ticket-booking variants.
- PYQ 15 and 19 both use `LinkedHashMap` and `join()` before traversal.
- PYQ 11, 21, 24, 27 change only key/value categories of the concurrent-map question.

## What is source vs extra teaching?

- Source-derived: displayed PYQ statement, code, options, source answer and pages.
- Added pedagogy: Java conceptual theory, step-by-step traces, counterexamples, `wait/notifyAll`, `AtomicInteger`, visibility rules and extra questions. These are supplementary lessons, not claimed to have been in the PDF.
