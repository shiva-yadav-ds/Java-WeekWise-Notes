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

**Next:** [Topic 04 — Stop Flags and Output Prefixes](Topic_04_Stop_Flags_Output_Prefixes.md).
