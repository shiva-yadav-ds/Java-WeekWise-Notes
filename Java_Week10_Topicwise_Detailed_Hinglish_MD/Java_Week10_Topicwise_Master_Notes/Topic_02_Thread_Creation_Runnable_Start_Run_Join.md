# Topic 02 — Thread Creation, `Runnable`, `start()`, `run()` and `join()`

> **Learning goal:** Java code dekhte hi identify kar paao: actual thread kaunsa hai, task kaunsa hai, `run()` kisne execute kiya, `main` kahan tak wait karega, aur result guaranteed hai ya nahi.

## 1. New thread banane ki need kyun hoti hai?

Suppose ek application heavy file processing kar rahi hai. Agar sab kuch same UI thread par chal raha hai, UI response nahi dega. Background worker mein long task chalane se main task apna kaam continue kar sakta hai.

**Important:** Concurrency *automatically faster* nahi hoti. Scheduling, thread creation, contention overhead ho sakte hain. Benefit workload pe depend karta hai.

## 2. `Runnable` kya hota hai? Interface ko samjho

```java
@FunctionalInterface
public interface Runnable {
    void run();
}
```

`Runnable` **task description** hai. `Thread` execution mechanism hai.

```java
class PrintJob implements Runnable {
    @Override
    public void run() {
        System.out.println("Running job");
    }
}

public class Demo {
    public static void main(String[] args) {
        PrintJob job = new PrintJob();      // task object
        Thread worker = new Thread(job);    // thread object (NEW)
        worker.start();                     // schedules a new thread
        System.out.println("Main line");
    }
}
```

Possible print orders:

```text
Running job       Main line
Main line         Running job
```

Kyun? `start()` ke baad `main` aur worker dono run karne ke eligible hain. Java unka relative execution order promise nahi karta.

## 3. Three roles — ye distinction bahut important hai

| Statement | Role | New thread execute hota hai? |
|---|---|---|
| `new PrintJob()` | Runnable task object create | No |
| `new Thread(job)` | Thread object create | No |
| `worker.start()` | Start thread asynchronously | **Yes** (one new execution path) |
| `job.run()` | Ordinary method call in current thread | **No** |
| `worker.run()` | Ordinary method call in current thread | **No** |

**Counterexample (very common):**

```java
Thread t = new Thread(() -> System.out.print("A"));
t.run();
System.out.print("B");
```

Output always `AB` (same calling thread, no new thread spawned). Replace `t.run()` with `t.start()` => `AB` **or** `BA` possible.

## 4. `extends Thread` vs `implements Runnable`

**Approach A — Thread subclass:**

```java
class Worker extends Thread {
    @Override public void run() {
        System.out.println("Worker");
    }
}
new Worker().start();
```

**Approach B — Runnable (common teaching preference):**

```java
class WorkerTask implements Runnable {
    public void run() { System.out.println("Worker"); }
}
new Thread(new WorkerTask()).start();
```

Both can create new execution paths. `Runnable` approach task ko thread object se separate rakhta hai; class can extend another class. Also a task can be used in executors (future learning). Note `Thread` **itself** also implements `Runnable`.

## 5. `join()` ka meaning — wait for completion, not a lock

```java
Thread t = new Thread(() -> System.out.print("A"));
t.start();
t.join();
System.out.print("B");
```

`join()` successful return ke baad `t` finished, so `AB` guaranteed. `main` blocks while worker runs. `join()` **mutual exclusion** ya `x++` atomicity provide **nahi** karta. Separate workers simultaneously run ho sakte hain.

`join()` ka useful additional property: Java memory model mein terminated thread ke actions successful join ke baad joining thread ko **happen-before** relation se visible hote hain. Ye lost updates solve nahi karta.

## 6. Other thread APIs — what exactly happens?

| API | Meaning | Exam trap |
|---|---|---|
| `start()` | new thread begins (once) | may not run immediately |
| `run()` | ordinary method call | does not start thread |
| `join()` | calling thread waits until worker terminates | does not protect shared increments |
| `sleep(ms)` | calling thread pauses approximately specified duration | monitor lock automatically release nahi hota |
| `interrupt()` | signals interruption | forcefully kill nahi karta |
| `isAlive()` | started but not yet terminated? | scheduling dependent |
| `getState()` | current lifecycle status | result can change immediately |
| `yield()` | scheduler hint | no ordering guarantee |

Calling `t.start()` twice on same `Thread` object throws `IllegalThreadStateException`. To execute new task again, use a **new** thread.

## 7. Original PYQ — 2023 Apr 30 ET, S05 Q6 (PDF page 1; MCQ)

**Question (source wording):** Consider the Java code given below, and answer the question that follows. Choose the correct option.

```java
abstract class Op implements Runnable {
    static int mul = 1;
}
class Op1 extends Op {
    public void run() {
        if (mul != 3) {
            mul = mul * 2;
        }
    }
}
class Op2 extends Op {
    public void run() {
        if (mul != 2) {
            mul = mul * 3;
        }
    }
}
public class RaceCondition {
    public static void main(String[] args) {
        Op o1 = new Op1();
        Op o2 = new Op2();

        Thread t1 = new Thread(o1);
        Thread t2 = new Thread(o2);

        t1.start();
        t2.start();

        System.out.println(Op.mul);
    }
}
```

**Original options (preserved):**

- **A.** The program will never generate the output: 1
- **B.** The program will never generate the output: 3
- **C.** The program will never generate the output: 2
- **D.** The program will never generate the output: 6
- **E.** The output can be 1 or 3 or 2 or 6.

### Step A — Question kya poochh raha hai?

**Single fixed output** nahi poochh raha. Poochh raha hai kaunse outputs **possible** hain. Isliye sirf ek normal execution trace sufficient nahi.

### Step B — Class roles identify karo

- `Op` abstract class hai jo `Runnable` implement karti hai. `run()` subclasses implement karte hain.
- `Op.mul` = `static int`, **shared value**, initial 1.
- `o1` aur `o2` separate objects hain, lekin `mul` **same variable** hai.
- `t1` `Op1.run()` execute karega; `t2` `Op2.run()`.
- `main` immediately print kar sakta hai; `join()` nahi hai.

### Step C — Teen independent execution paths

```text
Main thread:  create objects -> start(t1) -> start(t2) -> print(Op.mul)
Worker t1:    if (mul != 3) -> mul = mul*2
Worker t2:    if (mul != 2) -> mul = mul*3
```

### Step D — Four concrete timelines

| Possible printed value | Valid order before main prints | Reason |
|---:|---|---|
| `1` | main prints before workers write | initial value |
| `2` | t1 sees 1, writes 2; main prints | multiplication by 2 |
| `3` | t2 sees 1, writes 3; main prints | multiplication by 3 |
| `6` | t2 checks `mul != 2` while mul=1 (**true**) but pauses; t1 writes 2; t2 resumes, reads 2 for multiplication and writes `2*3`; main prints | the condition read and the multiplication read are separate steps |

**Critical exam trap:** Agar t1 poori tarah finish karke mul=2 kar de **aur uske baad** t2 condition `mul != 2` check kare, toh t2 skip karega, final2 rahega. **6** ke liye t2 ko condition **pehle** check karni hogi, phir t1 write kare, phir t2 arithmetic kare. Condition read aur multiplication read ek atomic operation nahi hain.

Counterexample: **`t1.start()` t2 se pehle likha hai**, but scheduler t2 first execute kar sakta hai. Also `main` worker complete hone ka wait nahi karta.

### Step E — Suppose `join()` add kar dein?

```java
t1.start();
t2.start();
t1.join();
t2.join();
System.out.println(Op.mul);
```

Ab `1` print nahi ho sakta under normal execution because both worker runs complete. Lekin conditional checks aur non-atomic reads ke timing ke karan final value necessarily single guaranteed `6` bhi nahi. **Completion order and atomicity alag concepts hain.**

### Step F — Every wrong option ki reasoning

- A ka **never 1** false: main workers ke pehle print kar sakta hai.
- B ka **never 3** false: worker `t2` pehle write kar sakta hai.
- C ka **never 2** false: worker `t1` pehle write kar sakta hai.
- D ka **never 6** false: both modifications sequentially apply ho sakte hain.
- E options mein ye four values allowed hain.

**Correct answer: E (source-marked).**

## 8. New unseen-question variations

**Variation 1:** `t1.run(); t2.run(); System.out.println(Op.mul);` with unchanged classes.

Now no threads start; direct sequential methods. t1 changes1→2; t2 changes2→6. Output **6**.

**Variation 2:** `t1.start(); t2.start(); System.out.println(Op.mul);` => *possible*, not guaranteed; source Q6 is this pattern.

**Variation 3:** Replace static with instance field in `Op`, keeping two distinct objects. Now `o1` and `o2` do **not** share field; `Op.mul` would no longer compile, because `mul` is not static. If print `((Op1)o1).mul`, t2 cannot change that object unless explicitly shared.

**Variation 4:** `t1.start(); t1.start();` => **runtime** `IllegalThreadStateException`, not a second worker creation.

## 9. Quick revision summary

- `Runnable` = task; `Thread` = execution path.
- `start()` != `run()`.
- `join()` waits for thread completion, **not mutual exclusion**.
- `static` shared between these tasks.
- Without join, main can print initial or intermediate state.
- `possible` vs `always` vs `never` carefully read.

**Related PYQs:** [Topic 03 race scenarios](Topic_03_Race_Conditions_Shared_State_Interleaving.md), [Topic 06 increment race](Topic_06_Lost_Updates_Increment_Join.md).
