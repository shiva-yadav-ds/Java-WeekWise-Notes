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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
