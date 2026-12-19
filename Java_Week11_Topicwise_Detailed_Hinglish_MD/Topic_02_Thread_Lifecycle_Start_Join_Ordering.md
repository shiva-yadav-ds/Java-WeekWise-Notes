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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
