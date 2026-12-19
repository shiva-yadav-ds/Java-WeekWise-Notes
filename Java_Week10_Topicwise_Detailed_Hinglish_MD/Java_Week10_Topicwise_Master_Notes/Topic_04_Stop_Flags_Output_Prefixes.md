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

**Next:** [Topic 05 — Visibility and `volatile`](Topic_05_Memory_Visibility_Volatile_Cancellation.md).
