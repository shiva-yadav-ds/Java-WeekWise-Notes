# Java Week 10 — All Topics Combined (Roman Hinglish)

> 10 standalone topics combined into one clean Markdown guide. All 9 original source PYQs are transcribed in complete code + options, with solutions after explanation. No images.

## Quick navigation

- **Topic 01 — Processes, Threads and Concurrency: From Absolute Zero**
- **Topic 02 — Thread Creation, `Runnable`, `start()`, `run()` and `join()`**
- **Topic 03 — Race Conditions, Shared State and Interleavings**
- **Topic 04 — Stop Flags, Output Prefixes and Scheduling**
- **Topic 05 — Thread Visibility, `volatile`, Stop Requests and Safe Cancellation**
- **Topic 06 — `count++`, Lost Updates, `join()` and Thread-Safe Counters**
- **Topic 07 — Mutual Exclusion, Critical Sections, `synchronized` and Locks**
- **Topic 08 — Test-and-Set, Compare-and-Swap (CAS), Spinlocks and Atomics**
- **Topic 09 — Monitors, `wait()`, `notify()`, `notifyAll()` and Producer–Consumer**
- **Topic 10 — Mixed Practice, Pattern Recognition and Unseen Questions**

---

# Topic 01 — Processes, Threads and Concurrency: From Absolute Zero

> **Learning goal:** Agar tumne kabhi thread nahi padha, phir bhi samajh paao: *program, process, thread, CPU scheduling, shared memory, race* kya hain aur inki zaroorat kyun padti hai.
>
> **Source coverage:** Week 10 syllabus—Threads and processes. Is topic mein original PYQ nahi; ye **foundation** hai jise samjhe bina baaki 9 PYQ correctly trace karna difficult hoga.

## 1. Sabse pehle: program chalna kya hota hai?

Suppose tum music app use karte hue browser mein notes padh rahe ho. Screen par dono applications **same time active** lagti hain. Computer multiple tasks manage karta hai, taaki UI freeze na ho.

Three separate terms ko mix mat karo:

1. **Program:** disk par saved code/instructions, e.g. `Test.class`.
2. **Process:** us code ka *running instance* with its own resources/address space.
3. **Thread:** process ke andar instructions execute karne ka **one path of execution**.

Text picture:

```text
Computer
├── Process: Browser
│   ├── Thread: UI
│   ├── Thread: Network
│   └── Thread: Background task
└── Process: Java application
    ├── Thread: main
    ├── Thread: Worker-1
    └── Thread: Worker-2
```

**Connection:** Java program start hota hai, normally `main` thread execute karta hai. `new Thread(...).start()` se extra worker execution paths add ho sakte hain.

## 2. Process vs thread — exam table

| Property | Process | Thread |
|---|---|---|
| Meaning | Running application instance | Execution path inside process |
| Memory | Normally separate virtual address space | Same process ke heap/static data share; own execution stack |
| Creation/switch cost | Usually comparatively expensive | Usually comparatively cheaper |
| Communication | IPC: sockets, pipes, etc. | Shared objects, guarded by synchronization |
| Isolation | Stronger process separation | One thread may corrupt shared data used by other threads |
| Failure | Process failure can isolate other processes | Uncaught exception terminates that thread; process may continue |

**Nuance:** Thread ke local primitives/method frames apne stack par hote hain, lekin local reference *same heap object* ko point kar sakta hai. Isliye **local reference != automatically independent object**.

```java
class Counter { int value = 0; }
Counter c = new Counter();
// Dono worker threads ko same c pass kiya => value is shared.
```

## 3. Concurrency vs parallelism

- **Concurrency:** multiple tasks progress kar rahe hain, possibly alternating on a single CPU core.
- **Parallelism:** different tasks actually same moment different CPU cores par execute ho rahe hain.

```text
Single core (concurrent interleaving):
Time:  1 2 3 4 5 6
CPU:   A A B A B B

Two cores (parallel possible):
Core1: A A A A
Core2: B B B B
```

**Counterexample:** Do `Thread` objects create karne se always parallel execution guarantee nahi hoti. Scheduler decide karta hai kab kaunsa thread run hoga.

## 4. Scheduler aur context switch

**Scheduler** OS/JVM environment mein execution time allocate karta hai. **Context switch** mein CPU current execution context save kar ke doosra resume kar sakta hai.

```text
main:  start(t1) ────── start(t2) ─── print(x)
t1:          [may run now] ─────── update x
t2:                      [may run] ─── update x
```

Code order mein `t1.start()` pehle aaya hai. **Isse ye conclusion mat nikaalo ki `t1` pehle finish karega.** Start sirf worker ko eligible banata hai; completion order unspecified hai.

## 5. Threads ki independent aur shared cheezein

```java
class Shared {
    static int total = 0;
}

class Task implements Runnable {
    public void run() {
        int local = 0;
        local++;         // each run invocation has its own local
        Shared.total++;  // one shared static variable
    }
}
```

| Name | Kahan belong | Shared between threads? |
|---|---|---|
| `local` | one method invocation | Typically no; each call has its own local variable |
| `Shared.total` | class-level static field | Yes, same class in same JVM/class loader |
| `obj.field` | heap object | Yes, **if same object is shared** |
| `Thread` reference `t1` | local reference | Reference locally stored; thread object's state independent |

**Important:** `static` shared *within the relevant class instance/class loader*, not across two independent JVM processes by default.

## 6. Thread states — Java `Thread.State`

| State | Plain meaning | Example cause |
|---|---|---|
| NEW | Thread object created but not started | `new Thread(task)` |
| RUNNABLE | Eligible to run / running in JVM view | after `start()` |
| BLOCKED | Waiting for another monitor lock | entering contested `synchronized` |
| WAITING | Waiting with no timeout | `join()`, `wait()` |
| TIMED_WAITING | Timed sleep/wait | `sleep(100)`, `join(100)` |
| TERMINATED | `run()` finished or thread terminated by uncaught error | method returns |

**Do not confuse:** `RUNNABLE` ka matlab CPU currently mil hi raha hai **nahi**. Also Java's `RUNNABLE` covers waiting on OS resources in some situations.

## 7. Why concurrency becomes difficult

Single thread mein usually clear order:

```text
x=0 -> x=x+1 -> print(x)  => 1
```

Two threads ke shared `x++` mein teen logical steps:

```text
read x -> compute x+1 -> write x
```

Valid interleaving:

| Time | Thread A | Thread B | Shared x |
|---|---|---|---:|
| 1 | read 0 | | 0 |
| 2 | | read 0 | 0 |
| 3 | compute 1, write 1 | | 1 |
| 4 | | compute 1, write 1 | 1 |

Expected 2 increments, actual result **1**. Is problem ka naam **lost update**, which is a type of race condition.

## 8. Core vocabulary — difference clear rakho

| Term | Exact intuition |
|---|---|
| Shared state | Data accessible to multiple threads |
| Race condition | Result depends on relative timing/interleaving |
| Data race (technical) | Conflicting unsynchronized accesses lacking happens-before |
| Critical section | Code touching shared state that must not overlap |
| Mutual exclusion | At most one thread executes protected critical section at a time |
| Atomicity | Operation behaves like a single indivisible step |
| Visibility | One thread's write becomes observable to another |
| Ordering | Reads/writes happen in required order |
| Liveness | Program eventually progresses/completes |
| Deadlock | Threads indefinitely wait for resources held by each other |

**Key connection:** Atomicity, visibility, ordering **three different problems** hain. `volatile` visibility/order help karta hai; `synchronized` mutual exclusion and happens-before provide karta hai; atomics (`AtomicInteger`) atomic operations support karte hain.

## 9. Exam pattern recognition

- `new Thread(...).start()` => multiple possible schedules.
- `Thread extends Thread` / `implements Runnable` => worker code `run()` mein.
- Shared `static int` => race candidate.
- `count++` => not atomic.
- `.join()` => wait for completion; **not a lock**.
- `stop = true` right after `start()` => zero/some/many output possible; without `volatile`, termination not guaranteed.
- `synchronized` => protected critical section.
- `wait()/notifyAll()` => coordination on monitor, **not thread sleeping only**.

## 10. Concept check (answers at the end)

**Q1.** Two Java worker threads both use the same `static int counter`. Is counter shared?

**Q2.** `Thread t = new Thread(task);` kya worker code immediately start hota hai?

**Q3.** Two threads on a single-core CPU concurrent ho sakte hain?

**Q4.** Can a thread have its own stack while referencing the same heap object as another thread?

### Answers with reasoning

- **Q1:** Yes. `static` same class-state ko refer karta hai.
- **Q2:** No. Object NEW state mein hai; start ke liye `t.start()` chahiye.
- **Q3:** Yes. Concurrency via time slicing possible; literal simultaneous parallelism zaroori nahi.
- **Q4:** Yes. Thread-local reference **shared heap object** ko point kar sakta hai.

**Next:** **Topic 02 — Runnable, `start`, `run`, `join`**.


---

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

**Related PYQs:** **Topic 03 race scenarios**, **Topic 06 increment race**.


---

# Topic 03 — Race Conditions, Shared State and Interleavings

> **Learning goal:** Kisi bhi `if (sharedVar...)` aur `sharedVar = sharedVar ...` wale multi-threaded code ko **read-check-calculate-write** mein todkar *possible outputs* determine karna. Pure chapter ka emphasis **thinking method**, not memorizing option letters.

## 1. Race condition actually kya hai?

Imagine two students ek shared whiteboard par same number change kar rahe hain. Dono pehle current number read karte hain, apna calculation karte hain, phir whiteboard update kar dete hain. Agar ek ka update doosre ke beech mein aa gaya, result alag ho sakta hai.

**Definition:** Race condition aisi situation hai jahan result timing/interleaving par depend karta hai, aur required synchronization missing hai.

Two important related terms:

- **Race condition:** outcome depends on execution order (broad idea).
- **Data race:** Java Memory Model ki precise condition: conflicting shared accesses, without suitable happens-before order, at least one write. Every data race can make program reasoning harder; race condition is broader than technical data-race definition.

## 2. Why a single Java line is not necessarily one step

```java
x = x + 3;
```

Instruction ko beginner dry-run mein **three logical stages** samjho:

```text
R = read current x
C = R + 3
W = write C into x
```

Similarly:

```java
if (x != 8) x = x + 3;
```

```text
A. read x to evaluate condition
B. if true, read x for addition
C. add 3
D. write result to x
```

**Very important:** A aur B ke beech other thread x change kar sakta hai. Condition ke andar read hui value aur arithmetic ke liye read hui value **same hona guaranteed nahi**.

## 3. Time-line method — exact workflow

Step 1: Initial value note karo.

Step 2: Each worker ke condition + operation ko **separate** likho.

Step 3: `start()` order ko fixed completion order mat samjho.

Step 4: `main` agar `join` nahi karta, **initial state** bhi possible hai.

Step 5: End mein question ke modal words dekho: `always`, `never`, `can`.

### Mini-example

```java
static int x = 2;
// T1: x = x + 1;
// T2: x = x * 2;
```

| Order | Trace | Result |
|---|---|---:|
| T1 then T2 | 2→3→6 | 6 |
| T2 then T1 | 2→4→5 | 5 |
| T1 reads 2; T2 reads 2; both write | 3 or 4 last write wins | 3 or 4 |

Possible outcomes include **3, 4, 5, 6** for ordinary interleavings. Original questions mein conditions modify this reasoning.

---

## 4. Original PYQ — 2023 Dec 24 ET, S07 Q4 (PDF page 2; MCQ)

**Question:** Consider the Java code given below. Choose the correct option.

```java
abstract class Operation implements Runnable {
    static int result = 0;
}
class AddOperation extends Operation {
    public void run() {
        if (result != 8) {
            result = result + 3;
        }
    }
}
class MultiplyOperation extends Operation {
    public void run() {
        if (result != 9) {
            result = result * 2;
        }
    }
}
public class MathOperations {
    public static void main(String[] args) {
        Operation addOp = new AddOperation();
        Operation multiplyOp = new MultiplyOperation();
        Thread t1 = new Thread(addOp);
        Thread t2 = new Thread(multiplyOp);
        t1.start();
        t2.start();
        System.out.println(Operation.result);
    }
}
```

**Original options:**

- **A.** The program will never generate the output: 0
- **B.** The program will never generate the output: 3
- **C.** The program will never generate the output: 6
- **D.** The output can be 0 or 3 or 6 .

### 4.1 Question kya poochh raha hai?

Poochh raha hai ki **kaunse outputs possible** hain jab 2 threads shared `result` update karte hain. `join` nahi hai, so main print **before workers finish** kar sakta hai.

### 4.2 Worker actions ko translate karo

```text
Initially result = 0
A: if result != 8, do result = result + 3
B: if result != 9, do result = result * 2
```

Both conditions initial0 par true hain. Under simple sequential execution:

- A then B: 0→3→6
- B then A: 0→0→3

### 4.3 Three outputs ke actual traces

| Output | Trace before print |
|---:|---|
| 0 | main print before any write; OR B multiplies 0 to 0 |
| 3 | A updates 0→3; main prints before B changes it |
| 6 | A writes 3, B reads 3 and writes 6; main prints |

### 4.4 Kya `result` ka output always 6 hoga?

Nahi. Two reasons: `start()` doesn't wait; B can multiply initial zero. Plus scheduler can interleave or delay operations.

### 4.5 Wrong-options reasoning

- **A wrong:** Initial 0 print possible.
- **B wrong:** 3 print possible.
- **C wrong:** 6 print possible.
- **D correct:** these possibilities are demonstrated.

**Correct answer: D (source-marked).**

### 4.6 Counterexample for practice

Change only `System.out.println` placement:

```java
t1.start();
t2.start();
t1.join();
t2.join();
System.out.println(Operation.result);
```

Now main **cannot** print before workers finish. **But** `join()` still doesn't make the conditional updates atomic. There are different interleavings; don't blindly assert single output without tracing.

---

## 5. Original PYQ — 2024 Dec 22 ET, S14 Q2 (PDF page 5; MCQ)

**Question:** Consider the Java code given below, and answer the question that follows. Choose the correct option.

```java
abstract class Operation implements Runnable {
    static int total = 10;
}
class Operation1 extends Operation {
    public void run() {
        if (total != 8) {
            total = total - 3;
        }
    }
}
class Operation2 extends Operation {
    public void run() {
        if (total != 7) {
            total = total - 2;
        }
    }
}
public class RaceConditionDecrement {
    public static void main(String[] args) {
        Operation op1 = new Operation1();
        Operation op2 = new Operation2();
        Thread t1 = new Thread(op1);
        Thread t2 = new Thread(op2);
        t1.start();
        t2.start();
        System.out.println(Operation.total);
    }
}
```

**Original options:**

- **A.** The program will never generate the output: 5
- **B.** The program will never generate the output: 7
- **C.** The program will never generate the output: 8
- **D.** The program will never generate the output: 10
- **E.** The output can be 5 or 7 or 8 or 10.

### 5.1 Pichhle question se difference

Yahan `+` and `*` ki jagah `-3` and `-2` hain, but **same concept**: two workers modify one shared static field. Importantly conditions `total != 8` and `total != 7` create **conditional skip** situations.

### 5.2 Identify timeline values

```text
Initial total 10
Worker A: if total != 8 -> total-3
Worker B: if total != 7 -> total-2
```

### 5.3 Work out each possible answer

| Value | Example execution order |
|---:|---|
| **10** | main prints before workers run |
| **7** | A sees 10, writes 7, main prints |
| **8** | B sees 10, writes 8, main prints |
| **5** | A checks condition when total=10 (true) but pauses; B writes 8; A resumes, reads 8 and computes `8-3=5` |

This last case **5** most important: `if` condition and assignment **atomic group nahi**. Another valid interleaving: B condition sees 10, pauses; A writes7; B reads7, writes5.

### 5.4 Wrong answer audit

- A wrong: **5** possible with interleaving.
- B wrong: **7** possible.
- C wrong: **8** possible.
- D wrong: **10** possible (main runs early).
- E matches all four demonstrated possibilities.

**Correct answer: E (source-marked).**

### 5.5 Additional counterexamples

**Counterexample 1 — only one worker:**

```java
Operation op1 = new Operation1();
op1.run();
System.out.println(Operation.total);
```

Same current calling thread; starts10, updates to **7**, prints7.

**Counterexample 2 — synchronize entire worker method, but still no join:**

```java
public synchronized void run() { /* same work */ }
```

Each worker has **different object**, so instance `synchronized` locks are different. **No shared lock => no mutual exclusion across objects.** To guard shared `Operation.total`, lock the **same object** or class-level lock (`synchronized(Operation.class)`). Even then `main` must coordinate for final output.

**Counterexample 3 — `volatile total`:** `volatile` improves visibility but does **not** turn `if (...) total = total - 3` into one atomic operation.

---

## 6. A reliable exam rule: three separate questions

1. **Is data shared?** `static`, same instance, same array, same object?
2. **Is order guaranteed?** `join`, monitor, lock, or relevant happens-before?
3. **Is update atomic?** Single locked transaction, atomic CAS, or multi-step `x = x + 3`?

If first YES and others NO, assume potential race; build alternative timelines.

## 7. Test yourself — new-type questions

**Practice A:** Initial `z=5`. Worker1: `z=z+2`; Worker2: `z=z*3`; no join. Can main print `5`? **Yes**, before worker writes.

**Practice B:** Two threads each perform `if (x != 2) x = x + 1;` initial `x=0`, main joins both. Is 2 guaranteed? **No**. Both can read0 and both store1 => final1.

**Practice C:** If both worker operations are inside a `synchronized (LOCK)` block with the **same** LOCK, can they overlap critical sections? **No**.

**Practice D:** If you use `synchronized` instance methods on **two different objects**, is shared static protected? **Not by those two separate locks**.

### Quick checklist

- `if` read and assignment read **separate**.
- `static` = shared class state.
- `start()` = asynchronous.
- Main print can precede worker completion without join.
- For source PYQ, explicitly show schedule **for each option**.

**Next:** **Topic 04 — Stop Flags and Output Prefixes**.


---

# Topic 04 — Stop Flags, Output Prefixes and Scheduling

> **Learning goal:** `t.start(); stop = true;` wale questions ko independently solve karna, `while` condition, shared flag, print, index wrap-around aur scheduler timing ko clearly separate karna.

## 1. Long-running background worker kyun hota hai?

Imagine music player ko continuously playlist play karni hai jab tak user **Stop** press na kare. Worker repeatedly kaam karta hai aur ek **stop request** check karta hai.

```java
boolean stop = false;
while (!stop) {
    // do one unit of work
}
```

`!stop` means logical NOT: `stop` false -> `!stop` true -> loop continues. `stop` true -> `!stop` false -> loop exits *if the worker sees the new value*.

**Important distinction:** `stop=true` ek **request** hai. Ye thread ko immediately force-kill nahi karta. Thread only notices the request when it checks the flag again (and visibility is correctly established).

## 2. `start()` then `stop()` — two possible timelines

```java
worker.start();
obj.setStop(true);
```

**Timeline A — main wins:**

```text
main: start() -> stop=true
worker:               -> check !stop (false) -> no print
```

**Timeline B — worker gets CPU first:**

```text
main: start() -----------------------> stop=true
worker:       check false -> print X -> print Y -> ...
```

Execution order of **two lines within main** fixed hai, but worker's lines interleave *between* those lines. `start()` call return karte hi worker may or may not already have run.

## 3. Prefix output kya hota hai?

Suppose sequence:

```text
Sa Ri Ga Ma Pa Sa Ri Ga ...
```

A **prefix** begins at the start and follows order without skipping:

```text
empty
Sa
Sa Ri
Sa Ri Ga
Sa Ri Ga Ma
Sa Ri Ga Ma Pa
Sa Ri Ga Ma Pa Sa ...
```

`Ri` alone prefix nahi hai (assuming initial index0). Why? First print always `pattern[0]` = `Sa`. One worker means successive prints maintain program order.

## 4. `%` modulo ka role

```java
index = (index + 1) % pattern.length;
```

Pattern size5:

| Before index | (index+1)%5 | Next element |
|---:|---:|---|
| 0 | 1 | pattern[1] |
| 1 | 2 | pattern[2] |
| 2 | 3 | pattern[3] |
| 3 | 4 | pattern[4] |
| 4 | 0 | pattern[0] again |

Thus worker can **cycle** after full sequence; one cycle isn't guaranteed stopping point.

---

## 5. Original PYQ — 2024 Apr 28 ET, S11 Q20 (PDF page 3; MSQ)

**Question:** Consider the Java code given below. Choose the correct option(s).

```java
class Pattern implements Runnable {
    boolean stopRequested = false;
    String[] pattern = {"Sa", "Ri", "Ga", "Ma", "Pa"};
    int index = 0;
    public void run() {
        while (!stopRequested) {
            System.out.print(pattern[index] + " ");
            index = (index + 1) % pattern.length;
        }
    }
    public void setStop(boolean stop) {
        stopRequested = stop;
    }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Pattern p = new Pattern();
        Thread t1 = new Thread(p);
        t1.start();
        p.setStop(true);
    }
}
```

**Original options:**

- **A.** The program will always generate the output: Sa Ri Ga Ma Pa
- **B.** The program will always generate the output: Sa
- **C.** The output can be Sa or Sa Ri or Sa Ri Ga or Sa Ri Ga Ma or Sa Ri Ga Ma Pa
- **D.** The program may not generate any output.

### 5.1 Is question mein poochha kya hai?

MSQ hai; *all correct options* select karo. Guarantee words (`always`) aur possibility (`can`, `may`) alag evaluate karne hain.

### 5.2 Build timeline

```text
main: create Pattern -> create Thread -> start -> setStop(true)
worker:                         possibly runs concurrently
```

`Thread t1 = new Thread(p)` task ko store karta hai. `t1.start()` creates worker execution. `p.setStop(true)` **same Pattern instance** ki field modify karta hai jise worker read kar raha hai.

### 5.3 Print trace with index

| Loop iteration | `index` before print | Prints | Next index |
|---:|---:|---|---:|
| 1 | 0 | Sa | 1 |
| 2 | 1 | Ri | 2 |
| 3 | 2 | Ga | 3 |
| 4 | 3 | Ma | 4 |
| 5 | 4 | Pa | 0 |
| 6 | 0 | Sa | 1 |

Stop observed at any next loop check => printed output any prefix, **including empty**, and potentially more than one cycle.

### 5.4 Why each choice is right/wrong

- **A wrong:** Not always exactly5 prints; worker may print0 or fewer/more.
- **B wrong:** Not always exactly1 print; could be0.
- **C correct in intended exam sense:** One to five prints are possible prefixes (and long cycles are also possible).
- **D correct:** main may set stop flag before worker first check.

**Correct answers: C and D (source-marked).**

### 5.5 Real Java caveat (not optional theory)

`stopRequested` **ordinary non-volatile boolean** hai. Cross-thread visibility guarantee nahi. Worker may fail to observe stop update, leading to continued looping. `System.out.print` cannot be relied on as proper visibility protocol for this flag. Notes ke next topic mein `volatile` and happens-before detail hain. Introductory question ka source answer **C,D** hai; practical implementation **unsafe cancellation** hai.

---

## 6. Original PYQ — 2024 Sep 01 ET, S19 Q24 (PDF page 4; MSQ)

**Question:** Consider the Java code given below. Choose the correct option(s).

```java
class Pattern implements Runnable {
    boolean stopRequested = false;
    String[] pattern = {"One", "Two", "Three", "Four", "Five"};
    int index = 0;
    public void run() {
        while (!stopRequested) {
            System.out.print(pattern[index] + " ");
            index = (index + 1) % pattern.length;
        }
    }
    public void setStop(boolean stop) {
        stopRequested = stop;
    }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Pattern p = new Pattern();
        Thread t1 = new Thread(p);
        t1.start();
        p.setStop(true);
    }
}
```

**Original options:**

- **A.** The program will always generate the output: One Two Three Four Five
- **B.** The program will always generate the output: One
- **C.** The output can be One or One Two or One Two Three or One Two Three Four or One Two Three Four Five and can also cycle back and start again.
- **D.** The program may not generate any output.

### 6.1 Compare with previous PYQ

Only element names changed from `Sa,Ri,Ga,Ma,Pa` to `One,Two,Three,Four,Five`. Threading structure exactly same.

| Feature | Apr24 Q20 | Sep24 Q24 |
|---|---|---|
| Type | MSQ | MSQ |
| Worker | one `Pattern` thread | one `Pattern` thread |
| Stop | called right after `start` | called right after `start` |
| Flag | plain boolean | plain boolean |
| Array length | 5 | 5 |
| Possible 0 prints? | yes | yes |
| Possible prefix? | yes | yes |

### 6.2 Trace in plain steps

1. `index=0`, so first printed value **One**, if printing begins.
2. `%5` moves index to1, then2,3,4,0...
3. main may set flag before first check => no output.
4. worker may print several times before noticing => sequence prefix, maybe cycle.
5. No fixed output length guaranteed.

### 6.3 Explain options

- **A wrong:** not always full array.
- **B wrong:** not always one element.
- **C correct:** listed prefixes and repeat cycles possible.
- **D correct:** no output possible.

**Correct answers: C and D (source-marked).**

## 7. Important counterexamples for unseen questions

### Counterexample A — Direct `run()` call

```java
p.run();
p.setStop(true);
```

Now `p.run()` in **main thread** executes infinite loop because the next line setting stop cannot execute until `run()` returns. This is not concurrent scheduling! (Assuming no other thread changes flag.)

### Counterexample B — Stop before starting thread

```java
p.setStop(true);
t1.start();
```

`start()` establishes a happens-before ordering for actions before the start call, so worker observes prior flag set; it won't print.

### Counterexample C — `join()` before stop

```java
t1.start();
t1.join();
p.setStop(true);
```

The worker's loop has no natural endpoint. `join()` may wait forever; stop request never sent by main.

### Counterexample D — `sleep(10)` before stop

```java
t1.start();
Thread.sleep(10);
p.setStop(true);
```

**Do not** interpret sleep as guarantee of exactly N elements printed. Even with delay, scheduler timing varies. Also field visibility still needs proper synchronization/volatile.

### Counterexample E — What if array length = 3?

```java
String[] items = {"A","B","C"};
index = (index+1)%items.length;
```

Sequence `A B C A B C ...`, any prefix, possible zero before stop.

## 8. Exam recognition technique

If code contains:

```java
while (!stopRequested) {
    System.out.print(array[index]);
    index = (index + 1) % array.length;
}
```

Ask four things:

1. Single worker or multiple workers? One worker => internal order fixed.
2. What is initial index? Usually 0 => first value known.
3. When is flag set relative to `start`? Immediately => 0 or many prints.
4. Is stop correctly synchronized (`volatile`, lock, etc.)? If no, beware of termination guarantees.

**Next:** **Topic 05 — Visibility and `volatile`**.


---

# Topic 05 — Thread Visibility, `volatile`, Stop Requests and Safe Cancellation

> **Learning goal:** `boolean stop` par based code ka output explain karne ke saath **ye kyun unreliable hai**, `volatile` kya karta hai, `volatile` kya **nahi** karta, aur thread ko safely stop karna kaise hota hai.

## 1. Visibility problem — simple everyday intuition

Imagine two employees shared whiteboard ka data use kar rahe hain, lekin ek ko doosre ka update immediately nahi dikhta. Multi-core CPUs ke caches aur compiler optimizations ke context mein **memory visibility** ka concept important hota hai.

**Java Memory Model (JMM)** defines which writes can be seen by other threads, and under which ordering guarantees. `Thread` object creation alone does not magically make later shared-variable updates synchronized.

```java
class Task implements Runnable {
    boolean stop = false;
    public void run() {
        while (!stop) { /* work */ }
    }
}
```

Main `task.stop=true` set kare, phir bhi worker may not observe it promptly or at all because no required happens-before edge for that later write. For tight loops compiler may legally optimize some reads; **do not build program correctness on lucky scheduling**.

## 2. Three separate ideas: visibility, atomicity, ordering

| Property | Question it solves | Tool example |
|---|---|---|
| Visibility | Other thread mera updated field dekh paayega? | `volatile`, synchronized |
| Atomicity | Update ke beech doosra thread interfere karega? | lock, `AtomicInteger.incrementAndGet()` |
| Ordering | Which actions become observable before which? | happens-before via volatile, lock, join |

**Exam trap:** `volatile int count; count++;` still non-atomic. Visibility doesn't combine read, compute, write into one operation.

## 3. `volatile` keyword — what it guarantees

```java
class StopTask implements Runnable {
    private volatile boolean stop;
    public void requestStop() { stop = true; }
    public void run() {
        while (!stop) {
            // do useful work
        }
    }
}
```

A write to a volatile field **happens-before** later reads of that field observing the synchronization order. In a cooperating running worker that repeatedly checks the flag, stop updates are correctly communicated. `volatile` does **not** mean instantaneous scheduling or strict timing, and it cannot automatically make a blocking I/O call return.

### When `volatile` is appropriate

Single Boolean status like `shutdownRequested` is classic simple use. Not enough for transactions involving multiple values or `counter++`.

### Alternative — `AtomicBoolean`

```java
import java.util.concurrent.atomic.AtomicBoolean;
class StopTask implements Runnable {
    private final AtomicBoolean stopped = new AtomicBoolean(false);
    public void requestStop() { stopped.set(true); }
    public void run() { while (!stopped.get()) { /* work */ } }
}
```

AtomicBoolean useful for atomic state transitions (e.g. compareAndSet), not only simple visibility.

## 4. Proper interruption — what `interrupt()` really does

```java
class Job implements Runnable {
    @Override public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            // do bounded work; check interrupt periodically
        }
    }
}
```

`interrupt()` ek *cooperative signal* hai. Worker must check or respond. Blocking `sleep()/wait()/join()` often throw `InterruptedException`, clearing interrupt status. Best practice is to restore interrupt status or stop appropriately:

```java
try {
    Thread.sleep(100);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

Deprecated `Thread.stop()` unsafe hai; prefer cooperative cancellation.

---

## 5. Original PYQ — 2025 Aug 31 ET, S21 Q23 (PDF page 7; MSQ)

**Question:** Consider the Java code given below. Choose the correct option(s).

```java
class SequencePrinter implements Runnable {
    private boolean stopFlag = false;
    private String[] sequence = {"Red", "Green", "Blue", "Yellow"};
    private int idx = 0;
    public void run() {
        while (!stopFlag) {
            System.out.print(sequence[idx] + " ");
            idx = (idx + 1) % sequence.length;
        }
    }
    public void requestStop() {
        stopFlag = true;
    }
}
public class ColorTest {
    public static void main(String[] args) throws InterruptedException {
        SequencePrinter sp = new SequencePrinter();
        Thread thread = new Thread(sp);
        thread.start();
        sp.requestStop();
    }
}
```

**Original options:**

- **A.** The program will always output: Red Green Blue Yellow
- **B.** The program will always output: Red
- **C.** The output may be any prefix of the sequence Red Green Blue Yellow Red Green..
- **D.** It is possible that no output is produced at all.

### 5.1 Identify the concept without solving immediately

Two execution paths: main thread and worker thread. Both access **same SequencePrinter object**. `stopFlag` is ordinary field, not `volatile`. The worker prints sequence via **one** `run()` loop so its local printing order preserved. `main` calls `requestStop` **immediately after** `start`.

### 5.2 Small truth table for loop condition

| `stopFlag` value seen by worker | `!stopFlag` | Action |
|---|---|---|
| false | true | print one item, advance idx |
| true | false | exit loop |

### 5.3 Trace zero and nonzero cases

**Case zero:**

```text
main:  thread.start() -> sp.requestStop() [sets true]
worker:                                    sees true -> no print
```

**Case one or more:**

```text
worker: sees false -> print Red -> idx=1
worker: sees false -> print Green -> idx=2
main:   sets stopFlag true
worker: sees updated true -> exits
```

Output `Red Green `, or any other prefix depending timing.

**Wraparound:** idx3 gives Yellow, next idx=(3+1)%4=0 -> Red again.

### 5.4 Eliminate every option

- A false: exactly four values not guaranteed.
- B false: exactly Red not guaranteed.
- C true: if worker prints, output follows ordered prefixes; may cycle.
- D true: stop request may be visible before first loop evaluation.

**Correct answers: C and D (source-marked).**

### 5.5 Practical correction to real code

Make `stopFlag` `volatile` or use AtomicBoolean. Otherwise a **nonterminating loop** is permitted (the source options do not discuss this subtlety). Also main method returning does **not** automatically kill a running non-daemon worker; program can continue running.

---

## 6. Original PYQ — 2026 Sep 13 ET, S30 Q22 (PDF page 9; MSQ)

**Question:** Consider the Java code given below. Choose the correct option(s).

```java
class DownloadMonitor implements Runnable {
    boolean stopRequested = false;
    String[] status = {"Starting", "Downloading", "Processing", "Finishing"};
    int index = 0;

    public void run() {
        while (!stopRequested) {
            System.out.print(status[index] + " ");
            index = (index + 1) % status.length;
        }
    }

    public void stopDownload() {
        stopRequested = true;
    }
}

public class DownloadStatus {
    public static void main(String[] args) throws InterruptedException {
        DownloadMonitor monitor = new DownloadMonitor();
        Thread t1 = new Thread(monitor);
        t1.start();
        monitor.stopDownload();
    }
}
```

**Original options:**

- **A.** The program will always generate the output: Starting Downloading Processing Finishing
- **B.** The program will always generate the output: Starting
- **C.** The output can be Starting or Starting Downloading or Starting Downloading Processing or Starting Downloading Processing Finishing and can also cycle back and start again.
- **D.** The program may not generate any output.

### 6.1 Question ka mental model

Even though class name is `DownloadMonitor`, ye Java **monitor / synchronized monitor** construct nahi hai. Sirf **class ka name** monitor hai. Isme koi `synchronized` nahi, koi `wait/notify` nahi, `volatile` bhi nahi. True monitor synchronization ko **Topic 09** mein padhenge.

### 6.2 Index trace

| Iteration | Before index | Printed | After index |
|---:|---:|---|---:|
| 1 | 0 | Starting | 1 |
| 2 | 1 | Downloading | 2 |
| 3 | 2 | Processing | 3 |
| 4 | 3 | Finishing | 0 |
| 5 | 0 | Starting | 1 |

Thread first scheduled after stop flag changed? => possible **no output**. Worker sees false for some checks? => one or multiple prefixes. Plain flag is unsafely published, so loop may also continue indefinitely.

### 6.3 All options reviewed

- **A wrong:** not always entire sequence.
- **B wrong:** not always first word alone.
- **C correct:** listed prefixes and cycles possible.
- **D correct:** zero output possible.

**Correct answers: C and D (source-marked).**

## 7. Four source questions are fundamentally the same

| Paper | Worker name | Sequence | Stop name | Correct source options |
|---|---|---|---|---|
| 2024 Apr28 S11 Q20 | Pattern | Sa, Ri, Ga, Ma, Pa | setStop | C,D |
| 2024 Sep01 S19 Q24 | Pattern | One, Two, Three, Four, Five | setStop | C,D |
| 2025 Aug31 S21 Q23 | SequencePrinter | Red, Green, Blue, Yellow | requestStop | C,D |
| 2026 Sep13 S30 Q22 | DownloadMonitor | Starting, Downloading, Processing, Finishing | stopDownload | C,D |

**What changed?** Names and array values only. **What stays same?** schedule uncertainty, `start` then stop, no volatile flag, prefix output, possible empty output.

## 8. Counterexamples that change the outcome

**Counterexample A — stop before `start`:**

```java
sp.requestStop();
thread.start();
```

The start call safely publishes prior changes; worker sees stop=true, prints nothing.

**Counterexample B — a properly synchronized stop loop:**

```java
private volatile boolean stopFlag;
```

Now cancellation visibility improved, but **how many prints before first observation** still scheduler dependent.

**Counterexample C — `Thread.sleep(100)` used:** Sleeping can delay threads but does not itself protect shared variables; you need appropriate visibility/ordering.

**Counterexample D — no `volatile`, program hangs:** Java can legally keep observing stale false in an unsynchronized busy loop. A correct answer in systems programming must warn about this, even if exam focuses on finite prefixes.

## 9. Mini exam checklist

1. Is stop flag `volatile`/atomic/guarded by monitor?
2. `stop()` call before `start()` or after?
3. Worker first loop condition checks which value?
4. Is printing order fixed *inside worker*?
5. Can zero prints happen? Can it cycle?
6. Can termination itself be unguaranteed?

**Next:** **Topic 06 — Lost updates and `join`**.


---

# Topic 06 — `count++`, Lost Updates, `join()` and Thread-Safe Counters

> **Learning goal:** 2 threads each 1000 times increment karein toh **2000 kyun guaranteed nahi**, `join()` ka real role, and `synchronized` vs `AtomicInteger` se correct output kaise ensure karein.

## 1. The most common beginner mistake

```java
counter++;
```

Ye Java mein ek compact statement hai, lekin **read-modify-write** hai:

```text
Step 1: r = read(counter)
Step 2: newValue = r + 1
Step 3: write(counter, newValue)
```

Multiple threads in steps ko interleave kar sakte hain. **One line != atomic operation**.

## 2. What is a lost update?

`counter=0` and two worker threads each execute one increment:

| Time | Thread A | Thread B | Shared counter |
|---:|---|---|---:|
| 1 | read0 | | 0 |
| 2 | | read0 | 0 |
| 3 | compute1, write1 | | 1 |
| 4 | | compute1, write1 | 1 |

Two increments happened, but final1. One update **lost** because second write overwrote first.

**If operations serial:** 0→1→2, final2.

## 3. Thread completion vs shared-update atomicity

```java
t1.start();
t2.start();
t1.join();
t2.join();
System.out.println(counter);
```

`join` ensures main waits for both to terminate. **It does not protect their overlapping increments.** Do not mark `count++` as atomic just because both `join`s are present.

| Property | Does `join()` provide it? |
|---|---|
| Wait until worker finishes | Yes |
| Establish happens-before for completed worker actions -> joining thread | Yes |
| Prevent two workers entering update at the same time | **No** |
| Guarantee 2000 after two unsynchronized ×1000 increments | **No** |

---

## 4. Original PYQ — 2025 Apr 13 ET, S20 Q2 (PDF page 6; MCQ)

**Question:** Consider the code given below. Choose the correct option.

```java
class Shared {
    static int count = 0;
}

class Adder extends Thread {
    public void run() {
        for(int i=0; i<1000; i++) {
            Shared.count++;
        }
    }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Adder();
        Thread t2 = new Adder();
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.print(Shared.count);
    }
}
```

**Original options:**

- **A.** The code always prints 2000.
- **B.** The code prints any number in the range 1000 to 2000
- **C.** The code prints any number in the range 0 to 1000
- **D.** The code always prints 1000.

### 4.1 Translate what question wants

Question fixed number vs possible range puchh raha hai. 2 workers ×1000 increments **attempt** karte hain. `static count` is shared by both. Worker actions can overlap.

### 4.2 First count theoretical maximum

If every read sees preceding write and no lost updates:

```text
1000 + 1000 = 2000
```

**But** non-atomic increments may overwrite updates. Exam's conventional interleaving model gives some **lower results**, so 2000 is not always printed.

### 4.3 Tiny 2-iteration simulation

Two threads each execute `count++` twice:

**No race / serialized:**

```text
A +1  =>1
A +1  =>2
B +1  =>3
B +1  =>4
```

**Lost updates:**

```text
A reads0 / B reads0
A writes1 / B writes1
A reads1 / B reads1
A writes2 / B writes2
```

Final2 instead of4. For 1000 iterations each, many different amounts of overlap are possible.

### 4.4 Why answer B is intended

Under standard beginner-style interleaving reasoning, the maximum2000 and overlap can lose updates, with the source claiming **1000 through 2000** as the intended range. This is the answer used in supplied PDF. It is a conceptual description rather than a proof that *literally every integer in that interval* will appear on every JVM or that all compiler/JMM optimizations have been excluded.

### 4.5 Option analysis

- **A wrong:** 2000 not always due to lost updates.
- **B correct (source interpretation):** unsynchronized increments after completion can give a range below 2000.
- **C wrong as intended answer:** post-join result isn't simply arbitrary 0 to1000 under standard sequentially consistent interleaving model.
- **D wrong:** 1000 not always; serialized execution yields2000.

**Correct answer: B (source-marked).**

---

## 5. Original PYQ — 2026 May 06 ET, S29 Q15 (PDF page 8; MCQ)

**Question:** Consider the code given below. Choose the correct option.

```java
class Experiment {
    static int totalObservations = 0;
}

class Observer extends Thread {
    public void run() {
        for(int i=0; i<1000; i++) {
            Experiment.totalObservations++;
        }
    }
}
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Observer();
        Thread t2 = new Observer();
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.print(Experiment.totalObservations);
    }
}
```

**Original options:**

- **A.** The code always prints 2000.
- **B.** The code prints any number in the range 1000 to 2000
- **C.** The code prints any number in the range 0 to 1000
- **D.** The code always prints 1000.

### 5.1 Compare with previous PYQ

| Concept | 2025 Q2 | 2026 Q15 |
|---|---|---|
| Shared class | `Shared` | `Experiment` |
| Shared field | `count` | `totalObservations` |
| Worker | `Adder` | `Observer` |
| Loop count per worker | 1000 | 1000 |
| `join` present? | Yes | Yes |
| `++` atomic? | No | No |

**Thus identical algorithmic pattern**, only variable and class names change.

### 5.2 Dry run again (method transferable)

1. `Experiment.totalObservations = 0`.
2. `t1` and `t2` execute concurrently.
3. Each executes `++` 1000 times; total attempt count2000.
4. `++` read+increment+write; same old value can be observed by both.
5. Lost updates => below2000 possible.
6. `join` ensures both finish before main prints; not atomicity.

### 5.3 Explain all options

- **A:** Not guaranteed2000.
- **B:** Intended possible range in paper.
- **C:** Not the paper's result range under its introductory model.
- **D:** Not fixed1000.

**Correct answer: B (source-marked).**

## 6. How to actually fix shared counter races

### Solution 1 — synchronized on same lock

```java
class Counter {
    private int value;
    public synchronized void increment() {
        value++;
    }
    public synchronized int get() {
        return value;
    }
}
```

All threads must call **same Counter instance** methods. That guarantees at most one worker is inside `increment` on that monitor at once.

### Solution 2 — static field with class lock

```java
class Shared {
    static int count = 0;
    static synchronized void increment() {
        count++;
    }
}
```

The lock is `Shared.class`, same for all callers of this class.

### Solution 3 — AtomicInteger (good for counters)

```java
import java.util.concurrent.atomic.AtomicInteger;
class Shared {
    static final AtomicInteger count = new AtomicInteger();
}

// Worker:
Shared.count.incrementAndGet();

// After joins:
System.out.println(Shared.count.get()); // 2000
```

`AtomicInteger.incrementAndGet()` is an atomic read-modify-write operation (typically implemented using CAS or equivalent).

### Solution 4 — separate local counts, combine after joins

```java
class CountingWorker extends Thread {
    int localCount;
    public void run() {
        for (int i=0; i<1000; i++) localCount++;
    }
}
```

After `t1.join(); t2.join();`, main reads `t1.localCount+t2.localCount` =>2000. Each worker updates its own instance field, so no shared counter race.

## 7. Why `volatile` doesn't fix `counter++`

```java
static volatile int count = 0;
count++; // still 3 conceptual steps
```

Two worker threads still may both read same value and overwrite each other. **Visibility ≠ atomicity.** This is one of the most high-value interview/exam rules.

## 8. Additional counterexamples

**Without join:** main could read zero even if workers haven't executed; source range answer no longer applicable.

**With `t1.join()` only:** t2 may not finish before print, so printed result can be intermediate even under race-free implementation.

**With new Counter object inside each worker:** per-worker fields not shared; main must add final results.

**With `synchronized` but distinct lock objects:** shared static counter still unprotected, same as previous chapter's lock warning.

**With `LongAdder`:** efficient concurrent accumulation for high-contention statistical counters (future extension); after workers complete `sum()` returns correct total. Do not treat `sum()` during concurrent updates as a strict atomic snapshot.

## 9. Quick exam checklist

- `x++` inside two workers -> race candidate.
- `join()` doesn't make ++ atomic.
- 2 threads ×1000 -> ideal2000, loss possible.
- `volatile` alone doesn't fix it.
- Use same monitor lock or atomic increment to guarantee2000.
- Recognise 2025 Q2 and 2026 Q15 as **repetitive pattern**, not two unrelated algorithms.

**Next:** **Topic 07 — Mutual Exclusion and synchronized**.


---

# Topic 07 — Mutual Exclusion, Critical Sections, `synchronized` and Locks

> **Learning goal:** Data race ko fix karne ka correct reasoning seekhna: *critical section* identify karna, **which lock protects which data**, `synchronized` object vs class monitor, deadlock and lock visibility guarantees.
>
> **Source mapping:** Week 10 syllabus explicitly includes *mutual exclusion*. Uploaded 9-question PDF mein direct `synchronized` PYQ nahi hai; is chapter ke runnable examples **new teaching examples** hain, original source PYQs nahi.

## 1. Why mutual exclusion exists

Two people ek bank balance modify karte hain. Agar dono same time balance read karke independently update kar dein, ek transaction lost ho sakta hai. Hume kuch part **one at a time** execute karna hai.

**Critical section:** Code touching shared state for which concurrent interference would break correctness.

**Mutual exclusion:** At most **one thread at a time** enters a particular protected critical section.

```text
Thread A ──[ acquire lock ]── update balance ──[ release lock ]──
Thread B ───────────── waiting ───────────────[ acquire ]── update
```

## 2. Java `synchronized` — first runnable example

```java
class SafeCounter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int value() {
        return count;
    }
}
```

For two worker threads using **same SafeCounter object**, `increment()` executes one at a time. Inside block read-modify-write is protected by same object's intrinsic lock.

### Step-by-step lock trace

| Time | Worker A | Worker B | count |
|---|---|---|---:|
| 1 | acquires counter lock | waits | 0 |
| 2 | read0, write1 | waits | 1 |
| 3 | releases lock | acquires lock | 1 |
| 4 | | read1, write2 | 2 |

No lost update.

## 3. Two ways to write synchronized

**Method form:**

```java
public synchronized void increment() { count++; }
```

Equivalent lock intent to:

```java
public void increment() {
    synchronized (this) {
        count++;
    }
}
```

**Block form with private lock object:**

```java
class Account {
    private final Object lock = new Object();
    private int balance = 0;

    void deposit(int amount) {
        synchronized (lock) {
            balance += amount;
        }
    }
}
```

**Why private lock?** External code cannot accidentally acquire your internal lock and disrupt your code as easily.

## 4. Most important rule: **same lock** required

```java
class Unsafe {
    static int shared;
    synchronized void inc() { shared++; }
}

Unsafe a = new Unsafe();
Unsafe b = new Unsafe();
// worker1 calls a.inc(); worker2 calls b.inc();
```

`a` and `b` different objects. Each synchronized instance method locks its own `this`. **Static shared variable is not protected by a common lock.**

### Correct version for static data

```java
class Fixed {
    static int shared;
    static synchronized void inc() { shared++; }
}
```

Static synchronized acquires lock of `Fixed.class` Class object.

**Another correct version:**

```java
synchronized (Fixed.class) {
    Fixed.shared++;
}
```

## 5. `synchronized` provides more than atomicity

Java synchronized monitor entry/exit also establish **happens-before** visibility for access guarded with same monitor lock. It helps:

- **Mutual exclusion:** only one synchronized owner at a time.
- **Visibility:** writes before unlock become visible to later lock on same monitor.
- **Ordering:** ordering relation across releases/acquires.

**Caution:** Lock protects code following locking protocol. A thread that accesses same shared field **without lock** can still race with protected code.

## 6. Reentrancy — lock same thread dobara le sakta hai

```java
class Example {
    synchronized void outer() {
        inner();
    }
    synchronized void inner() {
        System.out.println("OK");
    }
}
```

`outer()` holds this object's lock; `inner()` also needs same lock. Java intrinsic monitors are **reentrant**—same thread can re-acquire it. Otherwise this simple method nesting would deadlock.

## 7. Atomicity vs critical-section size

```java
synchronized (lock) { balance = balance + 100; }
synchronized (lock) { balance = balance - 50; }
```

Each individual update guarded, but the *pair* is **not one transaction**; another thread can execute between them. If both operations must be indivisible as a pair, use **one surrounding synchronized block**.

**Counterexample:** `if (balance >= 50)` outside lock followed by locked subtraction is unsafe check-then-act:

```java
if (balance >= 50) {          // not locked
    synchronized(lock) {
        balance -= 50;
    }
}
```

Two threads both may see `balance=50` and each deduct50 -> -50. Correct fix: put **check and deduction in same lock**.

## 8. Deadlock — mutual waiting

```java
Object lockA = new Object();
Object lockB = new Object();

// Thread 1
synchronized (lockA) {
    synchronized (lockB) { /* work */ }
}
// Thread 2
synchronized (lockB) {
    synchronized (lockA) { /* work */ }
}
```

If T1 holds A and waits B, T2 holds B and waits A => **deadlock**. Common prevention: everyone acquires locks in **same global order** (e.g. A then B).

Definitions:

- **Deadlock:** cycle of threads waiting on locks indefinitely.
- **Starvation:** one thread repeatedly denied progress.
- **Livelock:** threads active but collectively make no progress.

## 9. Runnable solved example (new, not PYQ)

```java
class Counter {
    int value;
    synchronized void inc() { value++; }
}
public class SafeDemo {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();
        Thread t1 = new Thread(() -> {
            for (int i=0; i<1000; i++) c.inc();
        });
        Thread t2 = new Thread(() -> {
            for (int i=0; i<1000; i++) c.inc();
        });
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.println(c.value);
    }
}
```

### Step-by-step

1. Both refer to **same** `Counter c`.
2. `inc()` locks `c` monitor.
3. At most one worker inside increment at a time.
4. Each completes1000 increments with no overlap of read-modify-write critical section.
5. Both `join` calls complete and main sees final state.
6. Output **2000**, guaranteed under normal execution.

## 10. Wrong-pattern counterexamples

| Incorrect belief | Why wrong |
|---|---|
| `volatile int counter; counter++;` is atomic | volatile doesn't combine read+write |
| `join` prevents races between workers | join waits in the caller; workers still overlap |
| every `synchronized` method shares one lock | object instance methods have different monitors if objects differ |
| `Thread.sleep()` releases monitor | sleep does **not** release monitor |
| a synchronized reader is safe if writers never lock | same locking discipline needed |
| `synchronized(this)` inside two distinct objects protects one static value | different locks |

## 11. Practice questions (new) — try before answers

**Q1:** Two distinct instances call `synchronized void inc()` updating a static field. Is shared update protected?

**Q2:** A class uses `static synchronized` increment. Which monitor lock?

**Q3:** `synchronized(lock)` surrounds `if(balance>=50) balance-=50;`. Is check-then-act atomic to threads using same lock?

**Q4:** A thread owns monitor `obj`. Can it invoke another synchronized method on same `obj`?

**Q5:** Does `Thread.sleep()` inside synchronized release monitor?

### Answers with reasoning

- **Q1:** No. `this` differs across instances.
- **Q2:** Class monitor, e.g. `Counter.class`.
- **Q3:** Yes, if every contender uses the same lock.
- **Q4:** Yes, Java intrinsic locks are reentrant.
- **Q5:** No. `Object.wait()` releases the monitor, but `sleep` doesn't.

**Next:** **Topic 08 — Test-and-Set and CAS**.


---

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

**Next:** **Topic 09 — Java Monitors and wait/notify**.


---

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

**Next:** **Topic 10 — Master practice and pattern recognition**.


---

# Topic 10 — Mixed Practice, Pattern Recognition and Unseen Questions

> **Learning goal:** PYQ mein **kaunsa concept use hoga** automatically identify karna; new-type concurrency code par confidently reasoning apply karna. Answers **all questions ke baad** diye hain.

## 1. A compact decision tree for any concurrency question

```text
Read Java question
      |
      v
Does code compile?
  | NO -> compile-error explanation
  | YES
      v
How many threads? Is Thread.start() used or only run()?
      |
      v
What is shared? static / same object / same array?
      |
      v
Is there a happens-before/lock relation?
      |
      +-- join: caller waits for worker completion
      +-- synchronized same monitor: mutual exclusion for protected code
      +-- volatile: visibility + ordering for that field
      +-- AtomicInteger: atomic updates
      +-- wait/notify: condition coordination on monitor
      +-- none: scheduler/race/visibility risk
      |
      v
What does question ask?
  |-- exact output
  |-- all possible outputs
  |-- first/last statement
  |-- which fix makes it deterministic
  |-- error or deadlock
      |
      v
Build explicit timeline -> eliminate each option
```

## 2. Match the source's 9 PYQs to just 3 patterns

| Pattern | PDF page and question | Core action | Main trap |
|---|---|---|---|
| Shared conditional arithmetic | p1 S05 Q6 | `*2`, `*3` | main print before workers |
| Shared conditional arithmetic | p2 S07 Q4 | `+3`, `*2` | initial/intermediate outcomes |
| Shared conditional arithmetic | p5 S14 Q2 | `-3`, `-2` | condition read != arithmetic read |
| Immediate stop request | p3 S11 Q20 | Sa Ri Ga ... | prefix/no output |
| Immediate stop request | p4 S19 Q24 | One Two Three ... | prefix/cycle/no output |
| Immediate stop request | p7 S21 Q23 | Red Green Blue ... | prefix/no output + visibility |
| Immediate stop request | p9 S30 Q22 | Starting Downloading ... | name `Monitor` isn't actual lock |
| Shared increments + join | p6 S20 Q2 | 2 × 1000 `++` | join doesn't make updates atomic |
| Shared increments + join | p8 S29 Q15 | 2 × 1000 `++` | identical algorithm under renamed classes |

**Important:** User-supplied PDF mein **9 complete indexed PYQs** hain, but several are **variations** of same 3 algorithms. Notes keep **all 9 full code + options**, not only one representative.

## 3. Exam vocabulary — wording matters

- **Always:** every legal execution must satisfy it. One counterexample makes it false.
- **Never:** not a single legal execution can produce it. One valid trace makes it false.
- **Can/may:** at least one legal schedule is sufficient.
- **Must:** requires a guarantee backed by program ordering/synchronization.
- **MSQ:** all true choices, not just one. Prove/disprove each independently.

A source saying “any number between” often describes a broad intended range, not necessarily a formal proof that every number is attainable on every machine. Avoid promising a particular schedule in real production systems.

## 4. Unseen practice set — attempt independently

### Question 1 — Difference between `run()` and `start()`

```java
Thread t = new Thread(() -> System.out.print("X"));
t.run();
System.out.print("Y");
```

What prints? Why?

### Question 2 — `start()` timing

```java
Thread t = new Thread(() -> System.out.print("X"));
t.start();
System.out.print("Y");
```

Can `YX` print? Can `XY` print?

### Question 3 — `join()` timing

```java
Thread t = new Thread(() -> System.out.print("X"));
t.start();
t.join();
System.out.print("Y");
```

Does `YX` remain possible?

### Question 4 — Lost update with mini counter

```java
static int count = 0;
// T1 does count++ once
// T2 does count++ once
// main joins both and prints count
```

Can answer1? Can answer2? Is0 normally possible in the standard interleaving explanation?

### Question 5 — `volatile` alone

```java
static volatile int count = 0;
// T1 + T2 each execute count++
```

Does volatile guarantee2?

### Question 6 — Correct stop logic

```java
class Task implements Runnable {
    volatile boolean done = false;
    public void run() {
        while (!done) { /* finite work each iteration */ }
    }
}
```

Main sets `done=true` after start. Is exact number of iterations guaranteed? What property improved?

### Question 7 — Wrong monitor

```java
Object a = new Object();
Object b = new Object();
synchronized (a) {
    b.notify();
}
```

What goes wrong?

### Question 8 — `wait` vs `sleep`

Thread owns `lock`, then executes `lock.wait()`; is lock released? Replace with `Thread.sleep(1000)`; released?

### Question 9 — `AtomicInteger` method

```java
AtomicInteger n = new AtomicInteger(7);
System.out.print(n.getAndIncrement() + "," + n.get());
```

What prints?

### Question 10 — two different synchronized objects

```java
class Shared {
    static int count;
    synchronized void inc() { count++; }
}
Shared a = new Shared();
Shared b = new Shared();
// t1 uses a.inc(), t2 uses b.inc()
```

Guaranteed race-free? Why?

### Question 11 — test-and-set

Atomic `getAndSet(true)` on a flag initially false. Thread A calls first, Thread B second. What do they receive?

### Question 12 — Critical section check-then-act

```java
if (balance >= 100) {
    synchronized (lock) { balance -= 100; }
}
```

Is this race-free if all threads perform same code? Which line must move?

### Question 13 — `Thread` run twice

```java
Thread t = new Thread(() -> {});
t.start();
t.start();
```

Compile error or runtime error? Which exception?

### Question 14 — `notifyAll` guarantee

Two threads waiting on one monitor. A thread calls `notifyAll()` inside synchronized block. Must both waiters execute their critical code immediately?

### Question 15 — Counter case with no join

Two worker threads attempt 1000 increments each, but main prints immediately after `.start()`. Can print0 even though both will eventually finish? Why?

---

## 5. Worked answer key — step by step

**A1.** `XY`. Direct `.run()` is an ordinary same-thread method call. First X printed, method returns, then Y.

**A2.** Both `XY` and `YX` possible. `.start()` does not block until worker completes; main and worker scheduling variable.

**A3.** `XY` required (assuming normal completion): `join` ensures worker's X print occurs before main's Y print. `YX` not possible.

**A4.** 1 or2 possible. Two reads can both see0 and both write1 => lost update. Serial updates =>2. Main after joins doesn't print initial0 in standard execution.

**A5.** No. `volatile` makes individual accesses visible/ordered but `++` still read+add+write, so both can read0 and both store1.

**A6.** No exact loop iteration count guarantee. `volatile` improves stop visibility/happens-before; cannot control thread scheduling or guarantee instantaneous stopping.

**A7.** `IllegalMonitorStateException`: thread owns `a` lock, not `b` lock; calling `b.notify()` requires owning `b` monitor.

**A8.** `lock.wait()` releases the monitor while waiting; `Thread.sleep` does not release held monitor.

**A9.** `7,8`. `getAndIncrement` returns old value7 and atomically changes stored to8; `get` reads8.

**A10.** No. The instance synchronized methods lock different `this` objects (`a` and `b`), so static `count` update remains race-prone.

**A11.** A gets false and acquires, B gets true and must wait/retry. Because getAndSet is atomic, both cannot observe false simultaneously.

**A12.** Unsafe. Both threads can check balance100 before either deducts. Put **both the check and subtraction inside same lock**:

```java
synchronized (lock) {
    if (balance >= 100) balance -= 100;
}
```

**A13.** Runtime `IllegalThreadStateException`. Same thread object cannot be started twice.

**A14.** No. `notifyAll` wakes contenders but they must reacquire monitor; no immediate execution guarantee; correct code checks predicate in while loop.

**A15.** Yes. Main may print before either worker begins. `start()` does not wait, unlike `join()`.

## 6. One-page revision table

| You see this syntax | Immediately think | What not to conclude |
|---|---|---|
| `Thread t = new Thread(task)` | NEW object | thread already running |
| `t.start()` | asynchronous execution | worker finishes first |
| `t.run()` | ordinary call | new worker automatically spawned |
| `t.join()` | caller waits for finish | `count++` atomic |
| `static int x` shared by workers | one variable | one update per worker automatically preserved |
| `if(x...) x=x+...` | separate condition/read/write | one indivisible operation |
| `volatile boolean stop` | visibility/ordering | exact scheduling |
| `volatile int x; x++` | visibility only | atomic increment |
| `synchronized(this)` | lock current object | locks all objects or all class instances |
| `static synchronized` | class-level monitor | magically covers unguarded writes |
| `AtomicInteger.incrementAndGet` | atomic increment | whole multi-field transaction |
| `testAndSet`/`getAndSet(true)` | atomic acquisition primitive | fair, efficient blocking |
| `obj.wait()` | release obj lock + wait | same as `sleep()` |
| `obj.notifyAll()` | signal all waiters | they run instantly |

## 7. Beyond the source — how to revise efficiently

- **Day 1:** Topic01–03; trace source Q1,Q2,Q5 three times without answers.
- **Day 2:** Topic04–05; trace four stop-flag PYQs, identify zero print case + visibility caveat.
- **Day 3:** Topic06–08; produce lost-update timeline, implement lock and AtomicInteger fixes, test test-and-set.
- **Day 4:** Topic09; trace one-slot producer–consumer and compare wait/sleep.
- **Day 5:** Solve all 15 new practice problems, then repeat incorrect ones.

**Revision principle:** `always` statement prove karna difficult, but `always` ko wrong prove karne ke liye **one valid counterexample schedule** enough hai.


---

## Original source audit


## Source inspected

- Uploaded document: `Java_week_10_QP(1).pdf` — 9 pages, each has one indexed question with complete visible Java code and options.
- All nine source questions have been manually transcribed into **standalone Markdown text** with code blocks and full A–D/E options. No embedded page images, no HTML files, no image paths.
- The PDF contains **nine distinct paper entries** but only **three broad algorithms**, repeated with changes of class names, numbers or sequences.

## Verified source index

| Source page | Year / paper | Question | Original correct answer shown | Included in |
|---|---|---|---|---|
| 1 | 2023 Apr30 ET | S05 Q6 MCQ | E | Topic02 |
| 2 | 2023 Dec24 ET | S07 Q4 MCQ | D | Topic03 |
| 3 | 2024 Apr28 ET | S11 Q20 MSQ | C,D | Topic04 |
| 4 | 2024 Sep01 ET | S19 Q24 MSQ | C,D | Topic04 |
| 5 | 2024 Dec22 ET | S14 Q2 MCQ | E | Topic03 |
| 6 | 2025 Apr13 ET | S20 Q2 MCQ | B | Topic06 |
| 7 | 2025 Aug31 ET | S21 Q23 MSQ | C,D | Topic05 |
| 8 | 2026 May06 ET | S29 Q15 MCQ | B | Topic06 |
| 9 | 2026 Sep13 ET | S30 Q22 MSQ | C,D | Topic05 |

## Important interpretation and source limitations

1. **Introductory race questions:** These questions use common interleaving-style reasoning to illustrate possible prints. Real Java Memory Model behaviour with plain unsynchronized fields is not fully captured by assuming perfect sequential consistency. Notes do not claim deterministic real-world outcomes where none are guaranteed.
2. **`count++` range answer B:** The source marks `[1000,2000]` as the intended range for 2 workers × 1000 unsynchronized increments with `join`. The notes explain this as the *source's exam model*, not as a theorem that the output must sample every number in that range across runtimes.
3. **Stop-flag questions:** `stopRequested` / `stopFlag` are **not volatile** and not monitor protected. Their updates have no relevant happens-before with worker reads; reliable termination is not guaranteed. Source answers C,D reflect potential prefixes and no-output outcome, but a real program may keep printing indefinitely. We explicitly teach correct cancellation approaches.
4. **No source question on test-and-set/monitors:** Despite being in requested syllabus, there is no directly matching original PYQ in this 9-page PDF. Notes provide original, clearly labelled teaching examples and questions instead of inventing PYQs.
5. **No hidden questions:** No page is missing or incomplete in this specific file; all nine are covered.
6. **Answered after explanation:** Each original PYQ's correct letter appears only **after** question analysis and wrong-option reasoning within its topic. The separate index and audit intentionally include a summary answer-key table for fast navigation.

## Clean Markdown validation targets

- All files should have proper H1/H2 headings.
- All fences closed; readable Java code blocks.
- No local images or relative screenshot dependencies.
- ZIP contains index, 10 topic files, audit, and combined Markdown.
- Runnable source PYQ code should compile separately; do not rely on any single observed race output as proof of possibility/impossibility.
