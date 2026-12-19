# Topic 04 — Serialization From Zero: Serializable, Object Streams, transient, Defaults

## 1. Serialization ki real need

Normal Java object RAM mein rehta hai: `Employee e = new Employee(...)`. Object ko file/network ke through save/transfer karne ke liye **serialization** process object state ko stream data mein encode karti hai. **Deserialization** serialized bytes se object state recover karti hai.

```text
Object in RAM --> ObjectOutputStream --> employee.dat
employee.dat --> ObjectInputStream --> restored Object
```

`ObjectOutputStream.writeObject(e)` aur `ObjectInputStream.readObject()` complementary methods hain. Serialized files human-readable text nahi hoti.

## 2. Serializable is a marker interface

```java
class Employee implements java.io.Serializable {
    String name;
    double salary;
}
```

Marker ka matlab interface mein required methods nahi; class JVM serialization mechanism ko signal deti hai. `ObjectInputStream.readObject()` returns `Object`, so cast required ho sakta hai.

## 3. `transient` ka exact meaning

```java
class Student implements Serializable {
    String name;
    transient String password;
    transient int otp;
}
```

Default Java serialization mein **transient instance fields serialize nahi hote**. Deserialization par unke **type default** values milte hain, unless custom readObject explicitly restore kare.

| Type | Default after default deserialization if transient |
|---|---|
| `int`, `long`, `short`, `byte` | `0` |
| `double`, `float` | `0.0` |
| `boolean` | `false` |
| Reference, e.g. `String` | `null` |
| `char` | `\u0000` |

**Crucial:** Original object constructor aur field initializers normally deserialization par Serializable class ke liye dobara run nahi hote. Isliye `transient String pin="****"` deserialize hone par `"****"` automatically restore nahi hota; `null` hota hai.

## 4. Basic runnable example

```java
import java.io.*;
class User implements Serializable {
    String name;
    transient int pin;
    User(String n, int p) { name=n; pin=p; }
    public String toString() { return name + " " + pin; }
}
public class Test {
    public static void main(String[] args) throws Exception {
        try (var out = new ObjectOutputStream(new FileOutputStream("u.dat"))) {
            out.writeObject(new User("Aman", 1234));
        }
        try (var in = new ObjectInputStream(new FileInputStream("u.dat"))) {
            User user = (User) in.readObject();
            System.out.println(user); // Aman 0
        }
    }
}
```

## 5. Instance vs static vs transient

- Ordinary instance field normally serialized.
- `transient` instance field skipped by default.
- `static` field belongs to class, object stream does not serialize as instance state. If program same JVM mein static variable persists, woh serialization ki wajah se nahi.
- `final` doesn't automatically exclude a field.

## 6. Object graph and failure

If an ordinary non-transient instance field refers to a non-serializable object, serialization can throw `NotSerializableException`. `transient` field reference excluded ho toh usse rescue mil sakta hai. Serializing 2 references pointing to the same object generally preserves reference sharing in one object graph; copying is not same as cloning.

## 7. serialVersionUID

`private static final long serialVersionUID = 1L;` serialized class version compatibility identifier hai. Field changes across versions par compatibility issues aa sakte hain. PYQ mein often omitted hoga, Java auto-computes it.

## 8. Read/write ordering

Objects ko jis order mein `writeObject` kiya ussi order mein read karna logically necessary hota hai; read wrong type cast karoge toh `ClassCastException`. Stream mein object write kiya gaya hona chahiye before read.

## 9. Exam mental model

**Always do four columns:** field name, type, transient? yes/no, deserialized value. Do not take constructor's assignment for a transient field.

---

### Original PYQ 02 — 2022 Aug 07 ET · S01 Q7

**Question (English; typed from supplied PDF).** Consider the Java code given below. What will the output be?

```java
import java.io.*;
class ATMCard implements Serializable {
    private String cardNo = null;
    private transient int pin = 1000;
    private String exp = null;
    public ATMCard(String cno, int p, String e) {
        cardNo = cno;
        pin = p;
        exp = e;
    }
    public String toString() {
        return "cardNo = " + cardNo + ", pin = " + pin + ", exp = " + exp;
    }
}
public class SerialTest {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("Atm.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new ATMCard("4688171329130605", 9999, "03/23"));
        var fis = new FileInputStream("Atm.txt");
        var ois = new ObjectInputStream(fis);
        ATMCard card = (ATMCard) ois.readObject();
        System.out.println(card);
    }
}
```

**Original options:**

- **A.** `cardNo = 4688171329130605, pin = 9999, exp = 03/23`
- **B.** `cardNo = 4688171329130605, pin = 1000, exp = 03/23`
- **C.** `cardNo = 4688171329130605, pin = 0, exp = 03/23`
- **D.** `cardNo = null, pin = 1000, exp = null`

#### Question actually kya pooch raha hai?

Question normal field aur `transient int` deserialize hote waqt kaise behave karte hain, aur field initializer `1000` restore hota hai ya nahi, yeh pooch raha hai.

#### Step-by-step execution

1. Constructor creates object: `(cardNo=4688171329130605, pin=9999, exp=03/23)`.
2. `writeObject` stores ordinary fields `cardNo`, `exp`. `pin` transient hone ke karan skip.
3. `readObject` ordinary fields restore karta hai, lekin transient primitive `int` ka default **0** hota hai.
4. `pin = 1000` field initializer and constructor don't run for this Serializable object during normal deserialization.
5. `println(card)` invokes `toString()`, so answer C.

#### Wrong options aur misconceptions

A assumes transient serialize hota hai. B initializer ko re-run samajhta hai. D ordinary fields bhi discard karta hai.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

`transient String pin` ho toh `null`; `transient boolean active` ho toh `false`. Agar transient hata do toh restored pin `9999` milega.



---

### Original PYQ 05 — 2023 Apr 30 ET · S05 Q10

**Question (English; typed from supplied PDF).** Consider the Java code. What will the output be?

```java
import java.io.*;
class MobilePay implements Serializable {
    private String userNo = "9999999999";
    private transient int pin = 0000;
    private String upiID = "9999999999@ybl";
    public MobilePay(String uno, int p, String id) {
        userNo = uno;
        pin = p;
        upiID = id;
    }
    public String toString() {
        return userNo + ", " + pin + ", " + upiID;
    }
}
public class SerialTest {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("upi.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new MobilePay("9977665544", 5432, "9977665544@ybl"));
        var fis = new FileInputStream("upi.txt");
        var ois = new ObjectInputStream(fis);
        MobilePay mPay = (MobilePay) ois.readObject();
        System.out.println(mPay);
    }
}
```

**Original options:**

- **A.** `9977665544, 0, 9977665544@ybl`
- **B.** `9977665544, 0000, 9977665544@ybl`
- **C.** `9977665544, 5432, 9977665544@ybl`
- **D.** `null, 0, null`
- **E.** `9999999999, 0000, 9999999999@ybl`

#### Question actually kya pooch raha hai?

`pin` transient primitive integer hai. `0000` initializer technically integer zero hai, lekin printing `int` four zeroes pad kar nahi print karta.

#### Step-by-step execution

1. Serialized fields: `userNo=9977665544`, `upiID=9977665544@ybl`.
2. `pin` skipped.
3. On read, transient int default 0.
4. `System.out.println(mPay)` -> `toString`: `9977665544, 0, 9977665544@ybl`.

#### Wrong options aur misconceptions

B assumes leading zeroes preserved as string; C assumes transient stored; D ignores non-transient fields; E assumes constructor defaults replace actual object data.

#### Correct answer

**Option A.** Source answer bhi **A** mark karta hai.

#### Counterexample / new-pattern practice

Change `pin` to `String` and transient: result `null` rather than 0. Change `transient int pin` to plain `int`: result 5432.



---

### Original PYQ 07 — 2023 Dec 24 ET · S07 Q7

**Question (English; typed from supplied PDF).** Consider the following Java code. What will the output be?

```java
import java.io.*;
class Product implements Serializable {
    private String name = "****";
    private double price = 0.0;
    private transient String discountCode = "****";
    public Product(String name, double price, String discountCode) {
        this.name = name;
        this.price = price;
        this.discountCode = discountCode;
    }
    public String toString() {
        return "Product_name = " + name + ", Price = " + price
               + ", Discount Code = " + discountCode;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("product.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new Product("Laptop", 1200.0, "DISCOUNT123"));
        os.close();
        var fis = new FileInputStream("product.txt");
        var ois = new ObjectInputStream(fis);
        Product p = (Product) ois.readObject();
        ois.close();
        System.out.println(p);
    }
}
```

**Original options:**

- **A.** `Product_name = Laptop, Price = 1200.0, Discount Code = DISCOUNT123`
- **B.** `Product_name = Laptop, Price = null, Discount Code = null`
- **C.** `Product_name = Laptop, Price = 1200.0, Discount Code = null`
- **D.** `Product_name = Laptop, Price = 1200.0, Discount Code = ****`

#### Question actually kya pooch raha hai?

`discountCode` ka initializer `****` hone ke bawajood deserialize hone par null kyun aata hai?

#### Step-by-step execution

1. `name` ordinary String: `Laptop` saved.
2. `price` ordinary double: `1200.0` saved.
3. `discountCode` transient String: `DISCOUNT123` **not saved**.
4. Read returns `discountCode=null`, original initializer `****` auto-restore nahi hota.
5. `toString()` field values prints → C.

#### Wrong options aur misconceptions

A transient save maan raha hai; B normal price bhi null maan raha hai (double default bhi null nahi hota); D initializer run samajhta hai.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Agar discountCode `transient` nahi hota toh output `DISCOUNT123` hota. Agar normal field `null` assigned ho toh null store ho sakta hai.



---

### Original PYQ 09 — 2024 Apr 28 ET · S11 Q16

**Question (English; typed from supplied PDF).** Consider the following Java code. What will the output be?

```java
import java.io.*;
class Membership implements Serializable {
    private String memberId = "********";
    private transient int accessCode = 1000;
    private String issueDate = "00/00";
    public Membership(String m, int a, String i) {
        this.memberId = m;
        this.accessCode = a;
        this.issueDate = i;
    }
    public String toString() {
        return memberId + ", " + accessCode + ", " + issueDate;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("membershipcard.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new Membership("M987654", 1234, "01/25"));
        var fis = new FileInputStream("membershipcard.txt");
        var ois = new ObjectInputStream(fis);
        Membership card = (Membership) ois.readObject();
        System.out.println(card);
    }
}
```

**Original options:**

- **A.** `null, 0, null`
- **B.** `M987654, 0, 01/25`
- **C.** `M987654, 1000, 01/25`
- **D.** `M987654, 1234, 01/25`
- **E.** `********, 1000, 00/00`

#### Question actually kya pooch raha hai?

Initializer `accessCode=1000` aur constructor argument `1234` dono ignore hote hain after deserialization because field transient.

#### Step-by-step execution

1. `memberId` regular → `M987654`.
2. `accessCode` transient int → not stored → 0.
3. `issueDate` regular → `01/25`.
4. toString returns `M987654, 0, 01/25`.

#### Wrong options aur misconceptions

C assumes initializer reruns; D assumes transient saved; A loses regular fields; E assumes constructor never supplied values originally.

#### Correct answer

**Option B.** Source answer bhi **B** mark karta hai.

#### Counterexample / new-pattern practice

Change `accessCode` to `Integer` and transient: after read `null`, not 0. `int` and `Integer` are different types.



---

### Original PYQ 11 — 2024 Sep 01 ET · S19 Q16

**Question (English; typed from supplied PDF).** Consider the Java code. What will the output be?

```java
import java.io.*;
class HealthCard implements Serializable {
    private String cardNumber = "********";
    private transient String insuranceProvider = "Unknown";
    private String issueDate = "00/00";
    public HealthCard(String cn, String ip, String id) {
        cardNumber = cn;
        insuranceProvider = ip;
        issueDate = id;
    }
    public String toString() {
        return cardNumber + ", " + insuranceProvider + ", " + issueDate;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("healthcard.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new HealthCard("H123456", "HInsurance", "03/24"));
        os.close();
        var fis = new FileInputStream("healthcard.txt");
        var ois = new ObjectInputStream(fis);
        HealthCard card = (HealthCard) ois.readObject();
        ois.close();
        System.out.println(card);
    }
}
```

**Original options:**

- **A.** `null, null, null`
- **B.** `H123456, null, 03/24`
- **C.** `H123456, Unknown, 03/24`
- **D.** `H123456, HInsurance, 03/24`
- **E.** `********, Unknown, 00/00`

#### Question actually kya pooch raha hai?

String field transient hone par original assigned `HInsurance` aur initializer `Unknown` ke badle `null` kyun aata hai?

#### Step-by-step execution

1. Ordinary `cardNumber` and `issueDate` saved.
2. `insuranceProvider` transient, so default serialization excludes it.
3. Deserialize → String reference default `null`.
4. `toString()` → `H123456, null, 03/24`.

#### Wrong options aur misconceptions

C initializer assume karta hai. D transient value saved samajhta hai. A and E ordinary fields ka restoration miss karte hain.

#### Correct answer

**Option B.** Source answer bhi **B** mark karta hai.

#### Counterexample / new-pattern practice

If `insuranceProvider` normal field hota toh D; if `transient int` hota toh 0.



---

### Original PYQ 18 — 2025 Aug 31 ET · S21 Q10

**Question (English; typed from supplied PDF).** Consider the Java code. What will the output be?

```java
import java.io.*;
class Employee implements Serializable {
    private String name = "Unknown";
    private transient double salary = 50000.0;
    private String department = "General";
    public Employee(String n, double s, String d) {
        name = n;
        salary = s;
        department = d;
    }
    public String toString() {
        return name + ", " + salary + ", " + department;
    }
}
public class Test {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("employee.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new Employee("James", 70000.0, "IT"));
        var fis = new FileInputStream("employee.txt");
        var ois = new ObjectInputStream(fis);
        Employee emp = (Employee) ois.readObject();
        System.out.println(emp);
    }
}
```

**Original options:**

- **A.** `Unknown, 50000.0, General`
- **B.** `James, 70000.0, IT`
- **C.** `James, 0.0, IT`
- **D.** `James, 70000.0, General`

#### Question actually kya pooch raha hai?

Transient `double` returns 0.0, while ordinary name/department restore with constructor values.

#### Step-by-step execution

1. `name` nontransient → James.
2. `salary` transient → default double 0.0, even though initializer is 50000.0 and constructor sets 70000.0.
3. `department` nontransient → IT.
4. Output James, 0.0, IT.

#### Wrong options aur misconceptions

A assumes all fields return initializers; B assumes transient persisted; D assumes department initializer returns.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

`transient Double salary` reference wrapper would deserialize null, not 0.0. Compare primitive with wrapper.



---

### Original PYQ 20 — 2025 Dec 18 ET · S33 Q12

**Question (English; typed from supplied PDF).** Consider the Java code. What will the output be?

```java
import java.io.*;
class BankAccount implements Serializable {
    private String accountNumber = "******";
    private transient String holderName = "XYZ";
    private double balance = 0.0;
    public BankAccount(String acc, String name, double bal) {
        accountNumber = acc;
        holderName = name;
        balance = bal;
    }
    public String toString() {
        return accountNumber + ", " + holderName + ", " + balance;
    }
}
public class TestBank {
    public static void main(String[] args) throws Exception {
        var fos = new FileOutputStream("BankAccount.txt");
        var os = new ObjectOutputStream(fos);
        os.writeObject(new BankAccount("A12345", "Rina", 5000.0));
        os.close();
        var fis = new FileInputStream("BankAccount.txt");
        var ois = new ObjectInputStream(fis);
        BankAccount acc = (BankAccount) ois.readObject();
        ois.close();
        System.out.println(acc);
    }
}
```

**Original options:**

- **A.** `null, null, 0.0`
- **B.** `A12345, null, 5000.0`
- **C.** `A12345, XYZ, 5000.0`
- **D.** `A12345, Rina, 0.0`
- **E.** `******, XYZ, 0.0`

#### Question actually kya pooch raha hai?

Name transient String, accountNumber and balance normal; no custom hooks.

#### Step-by-step execution

1. `accountNumber=A12345` ordinary saved.
2. `holderName=Rina` transient not saved; deserialized null, not initializer XYZ.
3. `balance=5000.0` ordinary saved.
4. `toString()` -> B.

#### Wrong options aur misconceptions

C assumes default field initializer reruns; D assumes balance lost; A/E ordinary state lost.

#### Correct answer

**Option B.** Source answer bhi **B** mark karta hai.

#### Counterexample / new-pattern practice

Replace `transient String holderName` with normal `String`: then `A12345, Rina, 5000.0`.


