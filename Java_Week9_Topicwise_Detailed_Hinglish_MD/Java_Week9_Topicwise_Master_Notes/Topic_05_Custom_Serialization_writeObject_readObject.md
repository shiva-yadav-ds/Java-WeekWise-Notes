# Topic 05 — Custom Serialization: `writeObject`, `readObject`, `defaultWriteObject`, `defaultReadObject`

## 1. Why customize serialization?

Maan lo `price` value save karne ke liye 100 se multiply karke encode karna hai, aur read karte waqt divide karke original recover karna hai. Default serialization sirf fields store karegi; custom hooks additional logic allow karte hain.

```java
private void writeObject(ObjectOutputStream out) throws IOException {
    out.defaultWriteObject();
    out.writeInt(secret + 1000);
}
private void readObject(ObjectInputStream in)
        throws IOException, ClassNotFoundException {
    in.defaultReadObject();
    secret = in.readInt() - 1000;
}
```

Yahan `secret` normally `transient` hoga. `defaultWriteObject()` **non-transient serializable fields** write karta hai, aur uske baad `writeInt` manually extra data likhta hai.

## 2. `defaultWriteObject` versus `writeObject(obj)`

- `out.defaultWriteObject()`: custom hook mein **current object's default serializable fields** write karta hai.
- `out.writeObject(someObject)`: object stream mein object record write karta hai.
- `in.defaultReadObject()`: current object ke default fields restore karta hai.
- `in.readInt()`: next manually written primitive int padhta hai.

**Ordering must match:** `writeInt` ke baad `readUTF` karoge toh mismatch hoga. Agar two fields write kiye, deserialize mein same order and types read karo.

## 3. Access modifier and method signatures matter

Custom hooks special names/signatures use karte hain (private methods):

```java
private void writeObject(ObjectOutputStream out) throws IOException
private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException
```

Agar spelling/signature wrong ho toh Java hook invoke nahi karega, and expected restored state change ho jayegi.

## 4. Beginner trace: mixed fields

| Field | Initial | Declared transient? | Default save | Custom write | Final read |
|---|---:|---|---|---|---|
| `name` | `"A"` | No | `"A"` | — | `"A"` |
| `id` | `123` | Yes | skipped | `id + 10 = 133` | `133 - 10 = 123` |
| `pin` | `9999` | Yes | skipped | — | `0` |

## 5. Important real-world caveats

Java native serialization of **untrusted input** can be unsafe, and is rarely the first choice for network APIs. Prefer JSON, protocol buffers or other controlled formats for new external-facing systems. Yeh exam mein Serializable semantics ko change nahi karta.

## 6. Question strategy

1. Every field classify: transient vs ordinary.
2. `defaultWriteObject()` ka effect apply.
3. Extra `out.write...` sequence list.
4. `defaultReadObject()` restore ordinary fields.
5. `in.read...` lines precisely reverse transformations.
6. `toString()` evaluated at end.

**Counterexample:** `out.writeInt(pin + 1000)` but `in.readInt() - 100` → original pin se 900 extra aayega. Easy formula question.

---

### Original PYQ 04 — 2022 Dec 11 ET · S02 Q20

**Question (English; typed from supplied PDF).** Consider the following Java serialization code. What will the output be?

```java
import java.io.*;
class UPIPayment implements Serializable {
    private double amount;
    private transient String id;
    private transient int pin;
    // Constructor to initialize instance variables
    public String toString() {
        return "amount=" + amount + ", id=" + id + ", pin=" + pin;
    }
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();
        out.writeInt(pin * 1000);
    }
    private void readObject(ObjectInputStream in) throws Exception {
        in.defaultReadObject();
        pin = in.readInt() / 1000;
    }
}
public class SerialTest {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("UPI.txt");
        var os = new ObjectOutputStream(fos);
        UPIPayment payment = new UPIPayment(1000, "123456@yb1", 738611);
        os.writeObject(payment);
        var fis = new FileInputStream("UPI.txt");
        var ois = new ObjectInputStream(fis);
        UPIPayment obj = (UPIPayment) ois.readObject();
        System.out.println(obj);
    }
}
```

**Original options:**

- **A.** `amount=1000.0, id=null, pin=0`
- **B.** `amount=1000.0, id=123456@yb1, pin=738611`
- **C.** `amount=1000.0, id=null, pin=738611`
- **D.** `amount=1000.0, id=123456@yb1, pin=0`

#### Question actually kya pooch raha hai?

`id` aur `pin` transient hain; phir bhi custom `writeObject` pin save karta hai. Custom `writeInt` aur `readInt` pin ko multiply/divide karke recover karte hain.

#### Step-by-step execution

1. Ordinary `amount=1000` defaultWriteObject mein saved.
2. `id` transient skip; `pin` transient bhi default mein skip.
3. `writeInt(pin*1000)` manually `738611000` saved.
4. `defaultReadObject()` amount=1000 restore.
5. `pin = 738611000 / 1000 = 738611`.
6. `amount` unchanged ordinary field = `1000.0`. Output C correctly.

#### Wrong options aur misconceptions

Options A/D lose manually restored pin. B transient id ko restore maan raha hai. Option C correctly keeps ordinary `amount=1000.0`.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Agar read mein `/100` hota toh pin 7,386,110 hota. Hamesha actual lambda/operation precisely trace karo.

**Source fidelity note:** Source screenshot includes a `//Constructor to initialize instance variables` placeholder instead of constructor body. A minimal constructor must be supplied to compile; no source discrepancy in the marked outcome.

---

### Original PYQ 13 — 2024 Dec 22 ET · S14 Q7

**Question (English; typed from supplied PDF).** Consider the following Java code. What will the output be?

```java
import java.io.*;
class StockPurchase implements Serializable {
    private double stPrice;
    private transient String stSymbol;
    private transient int stPin;
    // Constructor to initialize instance variables
    public String toString() {
        return "stPrice=" + stPrice + ", stSymbol=" + stSymbol
               + ", stPin=" + stPin;
    }
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();
        out.writeInt(stPin + 1000);
    }
    private void readObject(ObjectInputStream in) throws Exception {
        in.defaultReadObject();
        stPin = in.readInt() - 1000;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("StockPurchase.txt");
        var oos = new ObjectOutputStream(fos);
        StockPurchase purchase = new StockPurchase(500.75, "AAPL", 123456);
        oos.writeObject(purchase);
        var fis = new FileInputStream("StockPurchase.txt");
        var ois = new ObjectInputStream(fis);
        StockPurchase obj = (StockPurchase) ois.readObject();
        System.out.println(obj);
    }
}
```

**Original options:**

- **A.** `stPrice=500.75, stSymbol=null, stPin=0`
- **B.** `stPrice=500.75, stSymbol=AAPL, stPin=123456`
- **C.** `stPrice=500.75, stSymbol=null, stPin=123456`
- **D.** `stPrice=500.75, stSymbol=AAPL, stPin=0`

#### Question actually kya pooch raha hai?

Custom pin store/recover hota hai but stSymbol transient remains null.

#### Step-by-step execution

1. Default write stores only price 500.75.
2. stSymbol transient skipped; stPin transient skipped.
3. writeInt(123456+1000)=124456 appended.
4. Read default restores price; readInt()-1000 gets 123456.
5. stSymbol stays null. C.

#### Wrong options aur misconceptions

A assumes pin cannot be restored because transient; B includes unsaved symbol; D combines both wrong assumptions.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Remove `writeInt`/`readInt`: pin becomes 0. Make symbol normal field: `AAPL` is restored.

**Source fidelity note:** PDF has `//Constructor to initialize instance variables` in place of full constructor; runnable completion must be supplied.

---

### Original PYQ 15 — 2025 Apr 13 ET · S20 Q14

**Question (English; typed from supplied PDF).** Consider the Java code. What will the output be?

```java
import java.io.*;
class Laptop implements Serializable {
    private double price;
    private transient String model;
    private transient int serialNum;
    // Constructor to initialize instance variables
    public String toString() {
        return "price=" + price + ", model=" + model
               + ", serialNum=" + serialNum;
    }
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();
        out.writeInt(serialNum + 1000);
    }
    private void readObject(ObjectInputStream in) throws Exception {
        in.defaultReadObject();
        serialNum = in.readInt() - 1000;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("Laptop.txt");
        var os = new ObjectOutputStream(fos);
        Laptop l = new Laptop(899.99, "Dell", 987654);
        os.writeObject(l);
        var fis = new FileInputStream("Laptop.txt");
        var ois = new ObjectInputStream(fis);
        Laptop obj = (Laptop) ois.readObject();
        System.out.println(obj);
    }
}
```

**Original options:**

- **A.** `price=899.99, model=Dell, serialNum=0`
- **B.** `price=899.99, model=Dell, serialNum=987654`
- **C.** `price=899.99, model=null, serialNum=987654`
- **D.** `price=899.99, model=null, serialNum=0`

#### Question actually kya pooch raha hai?

Price ordinary; model transient un-restored; serialNum transient but custom hook restores.

#### Step-by-step execution

1. `defaultWriteObject()` price=899.99 saves.
2. `model` skipped; `serialNum` skipped default.
3. Extra int 988654 written.
4. `readInt() - 1000` restores 987654.
5. `model` stays null; C.

#### Wrong options aur misconceptions

D ignores custom restoration; A/B assume model saved.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

A custom `out.writeUTF(model)` and matching `model=in.readUTF()` could restore model explicitly.

**Source fidelity note:** Constructor is represented as a comment in source, hence expected 3-argument constructor is missing from typed PDF code.

---

### Original PYQ 22 — 2026 May 06 ET · S29 Q21

**Question (English; typed from supplied PDF).** Consider the Java code. What will the output be?

```java
import java.io.*;
class Satellite implements Serializable {
    private double orbitHeight;
    private transient String missionType;
    private transient int satelliteId;
    // Constructor to initialize instance variables
    public String toString() {
        return "orbitHeight=" + orbitHeight + ", missionType=" + missionType
             + ", satelliteId=" + satelliteId;
    }
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();
        out.writeInt(satelliteId * 10);
    }
    private void readObject(ObjectInputStream in)
            throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        satelliteId = in.readInt() / 10;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("SatelliteData.txt");
        var oos = new ObjectOutputStream(fos);
        Satellite sat = new Satellite(35786.0, "COMMUNICATION", 42);
        oos.writeObject(sat);
        oos.close(); fos.close();
        var fis = new FileInputStream("SatelliteData.txt");
        var ois = new ObjectInputStream(fis);
        Satellite obj = (Satellite) ois.readObject();
        ois.close(); fis.close();
        System.out.println(obj);
    }
}
```

**Original options:**

- **A.** `orbitHeight=35786.0, missionType=null, satelliteId=0`
- **B.** `orbitHeight=0.0, missionType=COMMUNICATION, satelliteId=42`
- **C.** `orbitHeight=35786.0, missionType=null, satelliteId=42`
- **D.** `orbitHeight=35786.0, missionType=COMMUNICATION, satelliteId=0`

#### Question actually kya pooch raha hai?

`satelliteId` transient hai but manually multiply/divide karke restore; missionType transient and not restored.

#### Step-by-step execution

1. `orbitHeight` ordinary double=35786.0 saved.
2. `missionType` transient String skipped → null.
3. `satelliteId` transient int skipped by default but manual write `42*10=420`.
4. read `420/10=42` restored.
5. Output C.

#### Wrong options aur misconceptions

A misses custom data; B loses ordinary double; D assumes missionType saved.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Change decode `/10` to `/5`: restored satelliteId=84. Integer division rules also apply.

**Source fidelity note:** PDF shows constructor placeholder comment without actual constructor definition.

---

### Original PYQ 23 — 2026 Sep 13 ET · S30 Q13

**Question (English; typed from supplied PDF).** Consider the code given below. What will the output be?

```java
import java.io.*;
class Experiment implements Serializable {
    private double temperature;
    private transient String labName;
    private transient int experimentId;
    public Experiment(double t, String lab, int id) {
        temperature = t;
        labName = lab;
        experimentId = id;
    }
    public String toString() {
        return "temperature=" + temperature + ", labName=" + labName
             + ", experimentId=" + experimentId;
    }
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();
        out.writeInt(experimentId + 1000);
    }
    private void readObject(ObjectInputStream in) throws Exception {
        in.defaultReadObject();
        experimentId = in.readInt() - 1000;
    }
}
public class PhysicsExperiment {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("Experiment.txt");
        var oos = new ObjectOutputStream(fos);
        Experiment e1 = new Experiment(25.5, "PhysicsLab", 12345);
        oos.writeObject(e1);
        var fis = new FileInputStream("Experiment.txt");
        var ois = new ObjectInputStream(fis);
        Experiment obj = (Experiment) ois.readObject();
        System.out.println(obj);
    }
}
```

**Original options:**

- **A.** `temperature=25.5, labName=PhysicsLab, experimentId=0`
- **B.** `temperature=25.5, labName=PhysicsLab, experimentId=12345`
- **C.** `temperature=25.5, labName=null, experimentId=12345`
- **D.** `temperature=25.5, labName=null, experimentId=0`

#### Question actually kya pooch raha hai?

ordinary temperature + transient labName + manually recovered transient experimentId ka combined question.

#### Step-by-step execution

1. temperature default saved 25.5.
2. labName ignored by default serialization → null.
3. experimentId + 1000 = 13345 written as extra int.
4. `readInt() - 1000` returns 12345.
5. Output C.

#### Wrong options aur misconceptions

A/D ignore either transient lab name or custom pin; B assumes string persisted.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

If decode `readInt()-500`, result 12845. `readInt()` order mismatch karoge toh unexpected decoding hoga.


