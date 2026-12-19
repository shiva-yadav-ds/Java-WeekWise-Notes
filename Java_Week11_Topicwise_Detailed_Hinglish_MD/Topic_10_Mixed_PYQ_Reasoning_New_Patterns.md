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

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
