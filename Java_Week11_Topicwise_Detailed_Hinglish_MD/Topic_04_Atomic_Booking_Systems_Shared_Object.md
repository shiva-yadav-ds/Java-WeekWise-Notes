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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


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
**Link:** [Source audit / recurring patterns](SOURCE_AUDIT.md) · [Topic index](00_START_HERE_Week_11_Topicwise.md)


---

## Self-check: kya tum topic samajh gaye?

- Kya tum khud explain kar sakte ho *kyun* answer possible/never hai?
- Kya tum bina answer dekhe `start()`/`join()` aur resource object references trace kar sakte ho?
- Kya tum source paper ke words `may` / `always` / `NOT true` independently evaluate kar sakte ho?
- Kya tum counterexample mein code change ka exact effect predict kar sakte ho?

> **Next:** [Topic index](00_START_HERE_Week_11_Topicwise.md) par wapas jao.
