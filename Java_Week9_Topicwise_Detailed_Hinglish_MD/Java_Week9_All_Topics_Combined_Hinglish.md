# Week 9 — All Topic-wise Master Notes (Roman Hinglish)

Self-contained combined version of separate Markdown lessons. No images.


---

# Topic 01 — File Handling aur Java I/O: From Absolute Zero

> **Learning goal:** Java file ko kaise open/read/write karta hai, stream kya hoti hai, file path aur exception kya hota hai, aur alag-alag APIs kab choose karni hain. Ye independent theory chapter hai; specific PYQ solve karne se pehle isse padho.

## 1. Hum file handling kyun seekhte hain?

Maan lo app ne ek student ka naam `Aman` aur marks `88` calculate kiye. Agar data sirf variable mein hai, program band hote hi woh state lost ho sakti hai. File ke through data **persistent storage** mein save kar sakte ho. Kal program dobara run karke wahi file read kar sakte ho.

- **RAM:** running program ka temporary working area.
- **File:** disk ya filesystem mein stored bytes.
- **Read:** file se program ko data lana.
- **Write:** program se file mein data bhejna.
- **I/O:** Input/Output. Program ke perspective se input andar aata hai, output bahar jata hai.

**Common confusion:** `System.out.println()` console *output* hai; `FileOutputStream` file *output* hai. Dono output hain, destination alag hai.

## 2. Stream ko pipe ki tarah socho

```text
Reading:    FILE (disk) ---> InputStream ---> JAVA PROGRAM
Writing:    JAVA PROGRAM ---> OutputStream ---> FILE (disk)
```

**Stream** ek abstraction hai jo bytes/characters ke sequence ko read/write karna simple banata hai. Yeh zaroori nahi ki poori file ek saath memory mein load ho.

## 3. Byte streams versus character streams

| Question | Byte stream | Character stream |
|---|---|---|
| Main data unit | 8-bit byte | text characters |
| Base types | `InputStream`, `OutputStream` | `Reader`, `Writer` |
| File example | `FileInputStream`, `FileOutputStream` | `FileReader`, `FileWriter` |
| Typical use | images, binary, any raw bytes | decoded/encoded text |
| Text encoding | manual/adapter needed | charset-aware APIs available |

**Key distinction:** `FileInputStream` ko text ki English meaning nahi pata. Woh bytes read karta hai. `Scanner` jaise higher-level wrapper bytes ko text/tokens mein interpret kar sakte hain.

## 4. Real code: reading and writing

```java
import java.io.*;
import java.nio.charset.StandardCharsets;

public class Demo {
    public static void main(String[] args) throws IOException {
        try (FileOutputStream out = new FileOutputStream("hello.txt")) {
            out.write("Java is fun\n".getBytes(StandardCharsets.UTF_8));
        }
        try (FileInputStream in = new FileInputStream("hello.txt")) {
            int b;
            while ((b = in.read()) != -1) {
                System.out.print((char)b); // ASCII example only
            }
        }
    }
}
```

### Line-by-line

1. `new FileOutputStream("hello.txt")`: destination open/create hoti hai; default mode purani contents truncate karta hai.
2. `getBytes(UTF_8)`: String ko bytes mein encode karta hai.
3. `write(...)`: bytes file mein bhejta hai.
4. `try (...)`: resource automatically close karta hai, even when exception occurs.
5. `in.read()`: ek byte ka numeric value (0–255) return karta hai, aur **EOF** par `-1`.
6. `((char)b)` one-byte ASCII illustration hai; **UTF-8 multibyte characters** ke liye proper decoder use karo.

## 5. File paths, existence aur exceptions

- Relative path `"data.txt"` process ki **current working directory** ke relative resolve hota hai; Java source-file folder zaroori nahi.
- `FileNotFoundException`: file open karte waqt file missing/denied jaise conditions mein ho sakta hai.
- `IOException`: reading/writing/closing I/O failure.
- `FileNotFoundException` **extends** `IOException`: specific catch pehle rakho, general baad mein.
- `throws IOException` compiler ko batata hai ki checked exception caller ko propagate ho sakta hai.

## 6. `close()`, flush aur try-with-resources

`flush()` buffered data ko underlying output tak push karne ke liye hota hai; `close()` resource release karta hai, aur output wrapper ko flush kar sakta hai. `try-with-resources` recommended hai:

```java
try (var sc = new java.util.Scanner(new java.io.File("data.txt"))) {
    while (sc.hasNextLine()) System.out.println(sc.nextLine());
}
```

## 7. API-selection guide (exam ke bahar bhi useful)

| Need | Common Java choice |
|---|---|
| Tokens such as words and numbers | `Scanner` |
| Text line-by-line | `BufferedReader` or `Scanner.nextLine()` |
| Raw bytes | `FileInputStream` / `FileOutputStream` |
| Formatted print into file | `PrintWriter` / `PrintStream` |
| Primitive binary values | `DataInputStream` / `DataOutputStream` |
| Java object state | `ObjectInputStream` / `ObjectOutputStream` |
| Modern file conveniences | `Files.readString`, `Files.writeString` |

## 8. Typical unseen question clues

- `new FileOutputStream(path, true)` → append mode. `false` or omitted → truncate.
- `Scanner.next()` → next whitespace-delimited token.
- `Scanner.nextLine()` → current line ka baaki text.
- `.read()` → byte (not guaranteed character).
- `EOF` → `-1` for byte stream read.
- `new ObjectOutputStream(...)` → object serialization, not human-readable text.

**Check yourself:** Agar file pehle se `ABC` contain karti hai, `FileOutputStream("f.txt")` mein `Z` write karne par `Z`; append=true mein `ABCZ`. Ye principle aage repeated PYQs solve karega.


---

# Topic 02 — Scanner: `next()`, `nextLine()`, Tokens, Lines aur Collections

## 1. Scanner ka purpose

`Scanner` ek parser hai. Input `System.in`, file, ya String se aa sakta hai. Scanner ka kaam sirf bytes lena nahi, **tokens** (`next()`, `nextInt()`) ya **lines** (`nextLine()`) identify karna bhi hai.

```java
Scanner sc = new Scanner(new FileInputStream("data.txt"));
```

Is expression ko break karo: `FileInputStream` raw bytes laata hai; `Scanner` unhe decode karke methods se access karata hai. `new Scanner(System.in)` user ke keyboard/standard input ke liye.

## 2. Token aur line mein fark

Input:

```text
hello world
Java rocks
```

- `next()` first → `hello`; second → `world`; third → `Java`.
- `nextLine()` first (start se) → `hello world`; second → `Java rocks`.
- `nextInt()` agla integer token parse karta hai; string milne par `InputMismatchException`.
- `hasNext()` token available hai? `hasNextLine()` line available hai?

## 3. Frequent trap: `nextInt()` ke baad `nextLine()`

```java
Scanner sc = new Scanner("42\nAman\n");
int age = sc.nextInt();
String first = sc.nextLine();
String second = sc.nextLine();
System.out.println("[" + first + "]");  // []
System.out.println("[" + second + "]"); // [Aman]
```

Kyun? `nextInt()` numeric token consume karta hai, us line ke end ka remainder/newline pending rehta hai; immediately following `nextLine()` remainder return karta hai (often empty). **Repair:** `nextInt()` ke baad required `nextLine()` se line consume karna, phir actual name read karna.

## 4. `println` vs `print` aur spacing


## 4. `println` versus `print` aur spacing

`System.out.print(x)` same line par continue karta hai. `println(x)` newline add karta hai. `" "` explicitly ek space hai, `"\n"` newline hai. Output MCQ solve karte waqt yeh check compulsory hai.

## 5. Sorted unique tokens using TreeSet

```java
Scanner sc = new Scanner("india is my country india is my country");
TreeSet<String> words = new TreeSet<>();
while (sc.hasNext()) words.add(sc.next());
for (String s : words) System.out.print(s + " ");
```

| Input token sequence | Unique set contents (sorted) |
|---|---|
| india, is, my, country, india, is, my, country | country, india, is, my |

`TreeSet` duplicate hata deta hai aur natural ascending sorted order maintain karta hai. **Set order ≠ original file order**.

## 6. Why Scanner lines questions repeat so often

Question mein variable change ho sakte hain, lekin teen cheezein track karo: (1) next unread position, (2) API token/line, (3) print versus println. Har read ke baad position ko text mein mark karo.

**New example:** Three input lines `A B`, `C`, `D`. `next()` then `nextLine()` → `A`, phir ` B` (leading space!); next `nextLine()` → `C`. Isse `next()`/`nextLine()` mixing ka trap clear hoga.

---

### Original PYQ 01 — 2022 Aug 07 ET · S01 Q3

**Question (English; typed from supplied PDF).** Assume that the file "data.txt" contains the following two lines: `india is my country` and `india is my country`. Consider the code. What will the output be?

```java
import java.io.*;
import java.util.*;
public class FileTest {
    public static void main(String[] args) {
        try {
            var in = new FileInputStream("data.txt");
            var sc = new Scanner(in);
            var data = new TreeSet<String>();
            while (sc.hasNext()) {
                data.add(sc.next() + " ");
            }
            for (String str : data)
                System.out.print(str);
        } catch (FileNotFoundException e) {
            System.out.println("File does not exist.");
        } catch (IOException e) {
            System.out.println("Error in writing a file.");
        }
    }
}
```

**Original options:**

- **A.** `india is my country india is my country`
- **B.** `country india is my`
- **C.** Four lines in this order: `india`, `is`, `my`, `country`
- **D.** Four lines in this order: `country`, `india`, `is`, `my`

#### Question actually kya pooch raha hai?

Question file ke words ko duplicate/sort karne ke baad **same line** mein kya print hoga, yeh pooch raha hai. `Scanner`, `TreeSet` aur `print` teen different rules combine ho rahe hain.

#### Step-by-step execution

1. Scanner whitespace ko token boundary maan kar 8 tokens deta hai: `india,is,my,country,india,is,my,country`.
2. `.next() + " "` har token ke end mein space add karta hai.
3. `TreeSet` repeated tokens ko remove karta hai, and strings natural alphabetical order mein rakhta hai: `country `, `india `, `is `, `my `.
4. `System.out.print` newline nahi deta. Final visible text: `country india is my ` (trailing space console mein subtle hoti hai).

#### Wrong options aur misconceptions

A duplicates preserve karta hai; C/D newline ka assumption karte hain. D order sahi ho sakta hai lekin format wrong hai.

#### Correct answer

**Option B.** Source answer bhi **B** mark karta hai.

#### Counterexample / new-pattern practice

`TreeSet` ki jagah `LinkedHashSet` use karo: first-seen order `india is my country` hoga. `println` use karo: four separate lines.

**Source fidelity note:** PDF me some extra catch handling appears; underlying rule is file assumed accessible.

---

### Original PYQ 06 — 2023 Apr 30 ET · S05 Q13

**Question (English; typed from supplied PDF).** Assume data.txt contains `I love my country`. Assume newsdata.txt does not initially exist. Choose the correct option regarding this code.

```java
import java.io.*;
import java.util.Scanner;
public class FileTest {
    public static void main(String[] args) throws Exception {
        try {
            FileInputStream in = new FileInputStream("data.txt");
            Scanner sc = new Scanner(in);
            String data = "";
            if(sc.hasNext())
                data = sc.nextLine();

            var out = new FileOutputStream("newsdata.txt", false);
            var dout = new DataOutputStream(out);
            dout.writeBytes(data);
            System.out.println("Data written to newsdata.txt successfully");
            dout.close();
            out.close();
        } catch(FileNotFoundException e) {
            System.out.println("File not found....");
        } catch(IOException e) {
            System.out.println("Sorry there is an IO Error");
        }
    }
}
```

**Original options:**

- **A.** This program terminates abnormally due to unhandled exceptions.
- **B.** This program prints: `Data written to newsdata.txt successfully`
- **C.** This program prints: `File not found....`
- **D.** This program prints: `Sorry there is an IO Error`

#### Question actually kya pooch raha hai?

Do steps: input file exists, output target missing but FileOutputStream can create it, so does it throw FileNotFoundException? No (assuming accessible directory).

#### Step-by-step execution

1. `new FileInputStream("data.txt")` succeeds because source exists.
2. `Scanner.nextLine()` gets `I love my country`.
3. `new FileOutputStream("newsdata.txt", false)` creates a **new** output file if permitted.
4. `writeBytes(data)` writes text; success `println` runs.
5. Neither catch executes under stated assumptions.

#### Wrong options aur misconceptions

C confuses read-mode with write-mode file existence. D invents I/O failure. A ignores normal creation.

#### Correct answer

**Option B.** Source answer bhi **B** mark karta hai.

#### Counterexample / new-pattern practice

If directory missing or write permissions denied, file creation may fail; if `data.txt` missing, input stream creation goes to FileNotFoundException catch.



---

### Original PYQ 10 — 2024 Apr 28 ET · S11 Q18

**Question (English; typed from supplied PDF).** Assume garden.txt contains three lines: `A garden is a place of nature.`, `Garden blooms with vibrant flowers.`, `Garden offers a peaceful retreat.` Choose the correct output.

```java
import java.io.*;
import java.util.Scanner;
public class Test {
    public static void main(String[] args) {
        try {
            var in = new FileInputStream("garden.txt");
            var scanner = new Scanner(in);     // LINE 1
            System.out.println("Data from file:");
            System.out.println(scanner.nextLine());
            System.out.println(scanner.next());
            System.out.println(scanner.nextLine());
        } catch (FileNotFoundException e) {
            System.out.println("File does not exist.");
        } catch (IOException e) {
            System.out.println("Error in writing a file.");
        }
    }
}
```

**Original options:**

- **A.** LINE 1 generates IOException.
- **B.** `Data from file:` / `A garden is a place of nature.` / `Garden blooms with vibrant flowers.` / `Garden offers a peaceful retreat.` (each separated by newline).
- **C.** `Data from file:` / `A garden is a place of nature.` / `Garden` / ` blooms with vibrant flowers.` (separate lines).
- **D.** `Data from file:` / `A garden is a place of nature.` / `A` / `Garden offers a peaceful retreat.` (separate lines).

#### Question actually kya pooch raha hai?

PDF marked C, with second call `next()` and third `nextLine()`; isliye second line split hoti hai. Source answer C sahi hai.

#### Step-by-step execution

1. `Scanner` begins before first line.
2. First `nextLine()` outputs `A garden is a place of nature.`.
3. Second `next()` outputs `Garden`.
4. Third `nextLine()` outputs second line ka remainder ` blooms with vibrant flowers.`.
5. `println("Data from file:")` adds header.
6. Correct C: header, first line, `Garden`, then ` blooms with vibrant flowers.`.

#### Wrong options aur misconceptions

A claims Scanner construction line always throws IOException. D skips middle line without code. C matches nextLine/next/nextLine.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

`next()` ko `nextLine()` se replace karoge toh first, second, third complete lines aayengi (B).

**Source fidelity note:** The scan shows `nextLine()`, `next()`, `nextLine()`; literal code and key agree.

---

### Original PYQ 12 — 2024 Sep 01 ET · S19 Q18

**Question (English; typed from supplied PDF).** Assume food.txt contains: `A balanced diet is key to good health.`, `Food provides essential nutrients for the body.`, `Food preparation is an art form.` Choose the output.

```java
import java.io.*;
import java.util.Scanner;
public class Test {
    public static void main(String[] args) {
        try {
            var in = new FileInputStream("food.txt");
            var scanner = new Scanner(in); // LINE 1
            System.out.println("Data from file:");
            System.out.println(scanner.nextLine());
            System.out.println(scanner.nextLine());
        } catch(FileNotFoundException e) {
            System.out.println("File does not exist.");
        } catch(IOException e) {
            System.out.println("Error in writing a file.");
        }
    }
}
```

**Original options:**

- **A.** LINE 1 generates IOException.
- **B.** `Data from file:` / `A balanced diet is key to good health.` / `Food provides essential nutrients for the body.` / `Food preparation is an art form.` (separate lines).
- **C.** `Data from file:` / `A balanced diet is key to good health.` / `Food provides essential nutrients for the body.` (separate lines).
- **D.** `Data from file:` / `A balanced diet is key to good health.` / `A` / `Food preparation is an art form.` (separate lines).

#### Question actually kya pooch raha hai?

Two `nextLine` calls hain, file mein three lines. Scanner automatically all lines print nahi karta.

#### Step-by-step execution

1. Header print.
2. First `nextLine()` first complete line consume.
3. Second `nextLine()` second line consume.
4. Third line remains unread. Correct C.

#### Wrong options aur misconceptions

B reads extra line; D magically skips second line; A Scanner constructor ko IOException guarantee maan raha hai.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Third `println(scanner.nextLine())` add karoge toh B sahi hoga. `next()` use karoge toh single words milenge.



---

### Original PYQ 17 — 2025 Aug 31 ET · S21 Q9

**Question (English; typed from supplied PDF).** Assume animals.txt contains `Lions live in the savannah.`, `Elephants are the largest land animals.`, and `Penguins cannot fly.` Choose the output.

```java
import java.io.*;
import java.util.*;
public class AnimalFacts {
    public static void main(String[] args) {
        try {
            var input = new FileInputStream("animals.txt");
            var sc = new Scanner(input); // LINE 1
            System.out.println("Animal facts:");
            System.out.println(sc.nextLine());
            System.out.println(sc.next());
            System.out.println(sc.nextLine());
        } catch (FileNotFoundException e) {
            System.out.println("File not found.");
        } catch (IOException e) {
            System.out.println("An I/O error occurred.");
        }
    }
}
```

**Original options:**

- **A.** LINE 1 throws an IOException.
- **B.** `Animal facts:` / `Lions live in the savannah.` / `Elephants are the largest land animals.` / `Penguins cannot fly.` (separate lines).
- **C.** `Animal facts:` / `Lions live in the savannah.` / `Elephants` / ` are the largest land animals.` (separate lines).
- **D.** `Animal facts:` / `Lions live in the savannah.` / `Lions` / `Penguins cannot fly.` (separate lines).

#### Question actually kya pooch raha hai?

`nextLine()` then `next()` then `nextLine()` same second line ko token aur remainder mein split karte hain.

#### Step-by-step execution

1. `nextLine` first line full consume: `Lions live in the savannah.`.
2. `next()` second line ka first token `Elephants` consume.
3. `nextLine()` second line ka baaki text ` are the largest land animals.` consume; starting space preserved.
4. Third input line `Penguins cannot fly.` untouched.
5. `println` every output separate line. Correct C.

#### Wrong options aur misconceptions

B three full lines assume karta hai; D scanner position reset maan raha hai; A irrelevant.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

If last call becomes `next()` then `are` print hoga, ` are the largest land animals.` nahi. Agar `next()` hata do, second `nextLine()` full second line read karega.



---

### Original PYQ 19 — 2025 Dec 18 ET · S33 Q10

**Question (English; typed from supplied PDF).** Assume fruits.txt contains `Apple is red and sweet.`, `Bananas are yellow.`, `Grapes grow in bunches.` Choose correct output.

```java
import java.io.*;
import java.util.Scanner;
public class FileExample {
    public static void main(String[] args) {
        try {
            var in = new FileInputStream("fruits.txt");
            var scanner = new Scanner(in); // LINE 1
            System.out.println("Reading file:");
            System.out.println(scanner.nextLine());
            System.out.println(scanner.nextLine());
            System.out.println(scanner.next());
        } catch (FileNotFoundException e) {
            System.out.print("File not found.");
        } catch (IOException e) {
            System.out.print("File reading error.");
        }
    }
}
```

**Original options:**

- **A.** LINE 1 generates IOException.
- **B.** `Reading file:` / `Apple is red and sweet.` / `Bananas are yellow.` / `Grapes grow in bunches.` (separate lines).
- **C.** `Reading file:` / `Apple is red and sweet.` / `Bananas are yellow.` / `Grapes` (separate lines).
- **D.** `Reading file:` / `Apple is red and sweet.` / `Bananas` (separate lines).

#### Question actually kya pooch raha hai?

Third call `.next()` hai, `.nextLine()` nahi: third line ka pehla word only.

#### Step-by-step execution

1. Header print.
2. `nextLine()` → `Apple is red and sweet.`.
3. `nextLine()` → `Bananas are yellow.`.
4. `next()` → `Grapes` only.
5. Rest ` grow in bunches.` unread. C.

#### Wrong options aur misconceptions

B `.next()` ko full line samajhta hai; D second complete line skip karta hai; A file available hone ke bawajood failure invent karta hai.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Change final `next()` to `nextLine()` → B. Add another `.next()` after Grapes → `grow`.



---

### Original PYQ 21 — 2026 May 06 ET · S29 Q11

**Question (English; typed from supplied PDF).** Consider the Java code given below. Suppose the file `notes.txt` is written successfully by the program. What will be the output?

```java
import java.io.*;
import java.util.*;
public class FClass {
    static boolean writeToFile(String filename) {
        try {
            FileOutputStream fos = new FileOutputStream(filename);
            PrintStream bos = new PrintStream(fos);
            bos.println("it stores two numbers");
            bos.println("10 is first");
            bos.println("20 is second");
            return true;
        } catch(IOException e) { return false; }
    }
    static boolean readFromFile(String filename) {
        try {
            FileInputStream fis = new FileInputStream(filename);
            Scanner sc = new Scanner(fis);
            System.out.println(sc.next());
            System.out.println(sc.nextLine());
            System.out.println(sc.nextInt());
            System.out.println(sc.nextLine());
            return true;
        } catch(IOException e) { return false; }
    }
    public static void main(String[] args) throws IOException {
        if(writeToFile("notes.txt") == false)
            System.out.println("write failed");
        if(readFromFile("notes.txt") == false)
            System.out.println("read failed");
    }
}
```

**Original options:**

- **A.** `read failed`
- **B.** `it` / `it stores two numbers` / `20` / `20 is second`
- **C.** `it` / ` stores two numbers` / `10` / ` is first`
- **D.** `it` / `10 is first` / `20` / `20 is second`

#### Question actually kya pooch raha hai?

Mix `next`, `nextLine`, `nextInt`, `nextLine` within same file; important to track cursor rather than line count.

#### Step-by-step execution

Write phase creates exactly three text lines.

1. `sc.next()` → first token `it`; cursor remains just before space.
2. `sc.nextLine()` → remaining first-line text ` stores two numbers` (leading space).
3. `sc.nextInt()` → integer token `10` from second line.
4. `sc.nextLine()` → remaining second-line text ` is first`.
5. Third line not read. Correct C.

#### Wrong options aur misconceptions

B repeats entire first line after `next()`. D skips first-line remainder. A incorrectly assumes error.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Switch call order to four `nextLine()`s: first three lines then `NoSuchElementException` on fourth (not caught by catch IOException).



---

### Original PYQ 24 — 2026 Sep 13 ET · S30 Q14

**Question (English; typed from supplied PDF).** Assume dataset.txt contains three text lines: `The dataset contains observations collected from multiple experiments.`, `Each observation records temperature and pressure measurements.`, `The dataset is used to study patterns in experimental conditions.` Choose the output.

```java
import java.io.*;
import java.util.Scanner;
public class DatasetReader {
    public static void main(String[] args) {
        try {
            var in = new FileInputStream("dataset.txt");
            var scanner = new Scanner(in); // LINE 1
            System.out.println("Dataset description:");
            System.out.println(scanner.nextLine());
            System.out.println(scanner.next());
            System.out.println(scanner.nextLine());
        } catch (FileNotFoundException e) {
            System.out.println("File does not exist.");
        } catch (IOException e) {
            System.out.println("Error in reading a file.");
        }
    }
}
```

**Original options:**

- **A.** LINE 1 generates IOException.
- **B.** `Dataset description:` / `The dataset contains observations collected from multiple experiments.` / `Each observation records temperature and pressure measurements.` / `The dataset is used to study patterns in experimental conditions.` (separate lines).
- **C.** `Dataset description:` / `The dataset contains observations collected from multiple experiments.` / `Each` / ` observation records temperature and pressure measurements.` (separate lines).
- **D.** `Dataset description:` / `The dataset contains observations collected from multiple experiments.` / `The` / `Each observation records temperature and pressure measurements.` (separate lines).

#### Question actually kya pooch raha hai?

First `nextLine` whole first line, second `next` takes second line ka first token `Each`, third `nextLine` us line ka remainder leta hai.

#### Step-by-step execution

1. `println("Dataset description:")` header.
2. `scanner.nextLine()` → `The dataset contains observations collected from multiple experiments.`.
3. `scanner.next()` → `Each` (start of second line).
4. `scanner.nextLine()` next call outputs ` observation records temperature and pressure measurements.`. Third file line unread. Correct C.

#### Wrong options aur misconceptions

B/D assume Scanner reads entire lines without checking API; A assumes successful file opening impossible.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

If `next()` ko remove kar do, second `nextLine()` prints full second line. `nextLine()` ko remove karoge toh sirf `Each` print hoga.




---

# Topic 03 — FileInputStream, FileOutputStream, DataOutputStream, Append aur Overwrite

## 1. FileOutputStream kya karta hai?

```java
FileOutputStream f = new FileOutputStream("notes.txt", true);
```

- `notes.txt`: destination path.
- `true`: append existing contents ke **end** mein; no explicit boolean defaults to overwrite/truncate.
- `false`: existing contents truncate.
- `write(int b)` least significant 8 bits write karta hai.
- `write(byte[])`: all bytes write karta hai.

## 2. DataOutputStream ka role

`DataOutputStream` primitive values ka **binary representation** write kar sakta hai: `writeInt(10)` exactly four bytes likhta hai, ASCII characters `'1'`, `'0'` nahi. Lekin `writeBytes("hello")` String ke har char ka **low-order 8 bits** likhta hai, Unicode text ka general-purpose UTF-8 encoder nahi.

```java
try (var out = new DataOutputStream(new FileOutputStream("a.txt", true))) {
    out.writeBytes("Hi!");
}
```

Pehle `FileOutputStream` file open karta hai, `DataOutputStream` wrapping se higher-level writing methods milti hain.

## 3. Trace file state, not console state

```text
Initial file: HELLO
Open 1: append=true ; write " FRIEND"  -> HELLO FRIEND
Open 2: append=false; write "JAVA"     -> JAVA
```

`new FileOutputStream("a.txt", false)` constructor execute hote hi old contents truncate ho sakti hain—actual `write()` tak wait nahi karta.

## 4. Reading binary values correctly

Agar `DataOutputStream.writeInt(100)` se write kiya, `DataInputStream.readInt()` se read karo. Raw `Scanner.nextInt()` ya `FileInputStream` ka 1 byte read same logical representation parse nahi karega. API ko serialized format ke saath match karna hota hai.

## 5. Errors and resource closure

`new FileInputStream("missing.txt")` fail kar sakta hai. `new FileOutputStream` file create kar sakta hai (provided directory exists and permissions allow). `close()` files release karta hai. Nested wrappers ko try-with-resources se safely close karo.

## 6. Exam strategy

Har open statement ke liye ek timeline banao:

| Time | File opened as | Old content | Written data | New content |
|---|---|---|---|---|
| T0 | — | `Hello` | — | `Hello` |
| T1 | append=true | `Hello` | ` Friend` | `Hello Friend` |
| T2 | append=false | `Hello Friend` | `Java` | `Java` |

**Counterexample:** Agar `writeInt(65)` hua toh character `A` likhne jaisa nahi; agar `writeByte(65)` hua toh raw ASCII `A` ho sakta hai.

---

### Original PYQ 03 — 2022 Dec 11 ET · S02 Q10

**Question (English; typed from supplied PDF).** Assume the file `file1.txt` and `file2.txt` initially contain `Hello IITM students`. After the program finishes, choose the correct content of both files.

```java
import java.io.*;
public class FileTest {
    public static void main(String[] args) {
        try {
            var out = new FileOutputStream("file1.txt", true);
            var dout = new DataOutputStream(out);
            dout.writeBytes(", how are you?");
            dout.close();

            var out2 = new FileOutputStream("file2.txt", false);
            var dout2 = new DataOutputStream(out2);
            dout2.writeBytes(", how are you?");
            dout2.close();
        } catch(IOException e) {
            System.out.println(e);
        }
    }
}
```

**Original options:**

- **A.** `file1.txt: , how are you?` / `file2.txt: Hello IITM students, how are you?`
- **B.** Both files contain `Hello IITM students, how are you?`
- **C.** `file1.txt: Hello IITM students, how are you?` / `file2.txt: , how are you?`
- **D.** Both files retain original contents only

#### Question actually kya pooch raha hai?

Yahan output console par nahi, **files ka final state** poochha hai. Original file1 aur file2 mein `Hello IITM students` diya hai.

#### Step-by-step execution

1. file1 open `true` means existing text retain, append `, how are you?`.
2. file1 final = `Hello IITM students, how are you?`.
3. file2 open `false` means old `Hello IITM students` erased.
4. file2 mein sirf `, how are you?` written. Leading space bhi written string ka part hai.
5. `dout.close()` buffer/resource close karta hai.

#### Wrong options aur misconceptions

A file1 ko overwrite samajhta hai. B file2 ko append samajhta hai. D writes ignore karta hai.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

`file2.txt` bhi `true` karoge toh result `Hello IITM students, how are you?` hoga. Dono modes ka difference table banao.



---

### Original PYQ 08 — 2023 Dec 24 ET · S07 Q18

**Question (English; typed from supplied PDF).** FileOutputStream(String name,boolean append) method creates a file output stream to write to the file with the specified name. If append is true, then bytes will be written to the end of file rather than beginning. Consider the given program; choose the correct final contents.

```java
import java.io.*;
public class Test {
    public static void main(String[] args) {
        try {
            var out = new FileOutputStream("file1.txt", true);
            var dout = new DataOutputStream(out);
            dout.writeBytes(", What's up?");
            dout.close();
            var out2 = new FileOutputStream("file2.txt", false);
            var dout2 = new DataOutputStream(out2);
            dout2.writeBytes(", What's up?");
            dout2.close();
        } catch(IOException e) {
            System.out.println(e);
        }
    }
}
```

**Original options:**

- **A.** `file1.txt: , What's up?` and `file2.txt: Hello friend, What's up?`
- **B.** Both files: `Hello friend, What's up?`
- **C.** `file1.txt: Hello friend, What's up?` and `file2.txt: , What's up?`
- **D.** Both files: `, What's up?`

#### Question actually kya pooch raha hai?

One file append, second overwrite. Original source describes initial file contents as `Hello friend` for both.

#### Step-by-step execution

1. Existing `file1.txt` = `Hello friend`.
2. `append=true`: add `, What's up?` → `Hello friend, What's up?`.
3. Existing `file2.txt` = `Hello friend`.
4. `append=false`: erase old contents, write `, What's up?` only.
5. Source correct C.

#### Wrong options aur misconceptions

A swaps append/overwrite. B assumes append both. D assumes overwrite both.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Existing content empty ho toh true/false outputs same dikh sakte hain—lekin modes still different hain.



---

### Original PYQ 14 — 2024 Dec 22 ET · S14 Q8

**Question (English; typed from supplied PDF).** Assume the files file1.txt and file2.txt each contain `Hello friends`. Consider code. What will be their contents afterwards?

```java
import java.io.*;
public class Test {
    public static void main(String[] args) {
        try {
            var out = new FileOutputStream("file1.txt", true);
            var dout = new DataOutputStream(out);
            dout.writeBytes(", Welcome to the party!");
            dout.close();
            var out2 = new FileOutputStream("file2.txt", false);
            var dout2 = new DataOutputStream(out2);
            dout2.writeBytes(", Welcome to the party!");
            dout2.close();
        } catch(IOException e) {
            System.out.println(e);
        }
    }
}
```

**Original options:**

- **A.** `file1.txt: , Welcome to the party!` / `file2.txt: Hello friends, Welcome to the party!`
- **B.** Both files: `Hello friends, Welcome to the party!`
- **C.** `file1.txt: Hello friends, Welcome to the party!` / `file2.txt: , Welcome to the party!`
- **D.** Both files: `, Welcome to the party!`

#### Question actually kya pooch raha hai?

`true` append versus `false` overwrite; content question files ka hai not printed console ka.

#### Step-by-step execution

1. file1 existing `Hello friends` retained by append=true.
2. Adds `, Welcome to the party!`.
3. file2 false truncates `Hello friends`.
4. file2 keeps only written `, Welcome to the party!`.

#### Wrong options aur misconceptions

A modes swaps karta hai; B/D both same mode assume karte hain.

#### Correct answer

**Option C.** Source answer bhi **C** mark karta hai.

#### Counterexample / new-pattern practice

Pass `true` in both constructors: both retain initial content; file2 false ho toh overwrite.



---

### Original PYQ 16 — 2025 Apr 13 ET · S20 Q15

**Question (English; typed from supplied PDF).** Assume data.txt already contains `Welcome to Java Programming`. What will the output of this program be?

```java
import java.io.*;
public class Test {
    public static void main(String[] args) {
        try {
            FileInputStream fis = new FileInputStream("data.txt");
            int i;
            while ((i = fis.read()) != -1) {
                if (i == 'a') {
                    System.out.print('*');
                } else {
                    System.out.print((char)i);
                }
            }
            fis.close();
        } catch (IOException e) {
            System.out.println("File not found!");
        }
    }
}
```

**Original options:**

- **A.** `Welcome to J*v* Progr*mming`
- **B.** `Welcome to Java Programming`
- **C.** `Welcome to J*va Programming`
- **D.** `File not found!`

#### Question actually kya pooch raha hai?

`FileInputStream.read()` returns int byte; `a` compare ASCII 97; har lower-case a replace hota hai.

#### Step-by-step execution

`Java` mein 2 `a` → `J*v*`; `Programming` mein 1 `a` → `Progr*mming`. Capital `A` match nahi hota. File exists so no catch. Output A.

#### Wrong options aur misconceptions

B ignores replacement, C replaces only one occurrence, D assumes missing file.

#### Correct answer

**Option A.** Source answer bhi **A** mark karta hai.

#### Counterexample / new-pattern practice

Condition `i==65` ho toh current text mein uppercase `A` absent, no replacement. Unicode multibyte UTF-8 characters ke liye this byte-to-char loop unsafe ho sakta hai.




---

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




---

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




---

# Topic 06 — I/O Methods Comparison, Error Patterns, Encoding & File State

## 1. Ek hi word 'read' alag methods mein alag meaning

```java
int byteValue = fileInputStream.read(); // numeric byte (or -1)
String word = scanner.next();           // whitespace-delimited token
String line = scanner.nextLine();       // current line remainder
int number = scanner.nextInt();         // parsed numeric token
int binary = dataInputStream.readInt(); // 4-byte binary integer
Object obj = objectInputStream.readObject(); // serialized object
```

Yeh methods interchangeably use nahi kar sakte. Agar file mein visible `123` (three text digits) hai, then Scanner.nextInt() returns number 123. Agar binary `writeInt(123)` likha gaya hai toh DataInputStream.readInt() returns 123; two storage formats different hain.

## 2. Scanner cursor exercise

File text:

```text
Cat and Dog
12 animals
Birds fly
```

Code:

```java
System.out.println(sc.next());     // Cat
System.out.println(sc.nextLine()); // " and Dog"
System.out.println(sc.nextInt());  // 12
System.out.println(sc.next());     // animals
System.out.println(sc.nextLine()); // "" (line remainder, often empty)
```

**Method selection:** Question output `Cat` then ` and Dog`? `next` + `nextLine`. Question output `Cat and Dog`? single `nextLine`.

## 3. Checked exception catch ordering

```java
try {
    new FileInputStream("missing.txt");
} catch(FileNotFoundException e) {
    System.out.println("File missing");
} catch(IOException e) {
    System.out.println("Other I/O issue");
}
```

Subtype/specific catch pehle, supertype/general baad mein. Reverse order kare toh compiler unreachable catch report kar sakta hai.

## 4. Console output vs file contents

`out.writeBytes("hello")` **console par hello print nahi karta**. `System.out.println(...)` console par print karta hai; `System.out` different output destination hai. Several file-state PYQs poochte hain 'after execution what does file contain?'—console blank reh sakta hai.

## 5. Charset pitfalls

Text reading ke liye proper charset decoder use karo. UTF-8 mein many non-ASCII characters multiple bytes use karte hain; raw byte-to-char cast generally safe nahi. `InputStreamReader(..., UTF_8)` preferred.

## 6. Resource lifetime

Output close karna important hai, especially buffered streams mein. Main beginner exam code mein explicit close aur try-with-resources dono styles dekh sakte ho.

## 7. Diagnostic algorithm

1. File exists? Source assumption.
2. Input ya output file?
3. Append/overwrite mode?
4. Read cursor after each method?
5. For objects: transient versus normal fields?
6. Custom write/read transformations?
7. Print formatting?
8. Compile/runtime errors?


---

# Topic 07 — Serialization Memory Models, Object State and Common Traps

## 1. `new` and `readObject()` are different paths

```java
Person p1 = new Person("A", 123);  // constructor runs
Person p2 = (Person) ois.readObject(); // object state reconstructed
```

`p2` ke ordinary fields serialized values se restore hote hain; transient ka type default aata hai. Serializable subclass constructor normally rerun nahi hota; non-serializable superclass constructors ka exceptional rule yaad rakho.

## 2. Save/read table

| Stage | ordinary String | transient String | transient int | ordinary double |
|---|---|---|---:|---:|
| Constructor values | `A` | `PIN` | 4567 | 19.5 |
| Default write | `A` | skipped | skipped | 19.5 |
| Default read | `A` | `null` | 0 | 19.5 |

Custom hooks transient values separately restore kar sakte hain. **Transient means excluded from default serialized field data**, not 'impossible ever to save'.

## 3. `toString()` auto invoked

`System.out.println(employee)` calls String conversion. `null` reference string concatenation mein literal `null` text ban jata hai.

## 4. Postprocessing after defaultReadObject

Ordinary field bhi readObject mein mutate ho sakta hai. Example `price *= 2` after `defaultReadObject()` doubles stored price on restoration. Always execute custom logic before predicting final values.

## 5. Compile-time and source omissions

`readObject()` returns `Object`, cast needed. Wrong cast -> `ClassCastException`. Special hooks need correct signature. PDF mein constructor comment placeholder present hone par original shown program as-is compile nahi karega. Intended constructor completion separately explained.

## 6. Mini challenge

```java
class A implements Serializable {
  String s = "start";
  transient String t = "secret";
  int x = 5;
  transient int y = 7;
}
```

Original object fields later set `(s="final",t="changed",x=50,y=70)` before save. Default deserialized fields are `s="final", t=null, x=50, y=0`.


---

# Topic 08 — New-Type Practice (Not Original PYQs)

> Pehle khud solve karo, then reasoning dekho. Ye questions practice ke liye khud banaye gaye hain.

## Practice 1: Token and remainder

```java
Scanner sc = new Scanner("AB CD\nEF GH\n");
System.out.println(sc.next());
System.out.println("[" + sc.nextLine() + "]");
```

**Answer:** `AB` and `[ CD]`. `next()` only AB leta hai, `nextLine()` rest with leading space.

## Practice 2: nextInt plus nextLine

`Scanner sc = new Scanner("25\nAman\n");` → `nextInt()` returns 25, immediately `nextLine()` returns empty remaining line, next `nextLine()` returns Aman.

## Practice 3: TreeSet

`TreeSet<String> s` mein `z,a,a` insert karne se printed `[a, z]`; duplicates remove, ascending sort.

## Practice 4: Output file open mode

Initial `ONE`, append `TWO`, then overwrite `X`: final content `X`. Second open truncates.

## Practice 5: transient default types

`transient boolean active=true` after normal deserialize → `false`. `transient String key="secret"` → `null`; `transient double value=5` → `0.0`.

## Practice 6: Hook arithmetic

Write `out.writeInt(code + 40)` and read `code=in.readInt()-40`: input 90 → output 90. Change decoder to `-30`: output 100.

## Practice 7: Multiplication transformation

Write `x*10` and read `/5`; input x=7 → write 70 → read 14.

## Practice 8: Distinguish formats

`DataOutputStream.writeInt(10)` writes 4-byte binary integer, not ASCII text `10`. Use `DataInputStream.readInt` to decode.

## Practice 9: File not found

`new FileInputStream("absent.txt")` fails if absent. `new FileOutputStream("absent.txt")` ordinarily creates the file if directory and permissions allow.

## Practice 10: 3 lines, 2 read calls

If a file has three lines but only two `nextLine()` calls, third line unread. Count calls, not lines in source.

## Practice 11: EOF

`FileInputStream.read()` yields integer -1 at EOF, not `null` or `""`.

## Practice 12: Method choice

Need Unicode text line-by-line? `BufferedReader` or `Scanner`. Need object state persisted in native Java format? Object streams. Need duplicate-free alphabetical words? Scanner + TreeSet.

## Final exam checklist

- Console output or file contents?
- Input cursor after each call?
- File append or overwrite?
- Serialized field ordinary, transient, or manually restored?
- Type defaults for transient values?
- Custom hook math?
- Exact whitespace and line breaks?
- Source code complete or missing constructors?



-
-
-


#
 
W
e
e
k
 
9
 
—
 
S
o
u
r
c
e
 
A
u
d
i
t
 
a
n
d
 
T
r
a
n
s
c
r
i
p
t
i
o
n
 
N
o
t
e
s




*
*
S
o
u
r
c
e
:
*
*
 
`
J
a
v
a
_
w
e
e
k
_
9
_
Q
P
.
p
d
f
`
 
(
2
4
 
p
a
g
e
s
,
 
o
n
e
 
q
u
e
s
t
i
o
n
 
p
e
r
 
p
a
g
e
)
.
 
T
h
i
s
 
a
u
d
i
t
 
d
i
s
t
i
n
g
u
i
s
h
e
s
 
o
r
i
g
i
n
a
l
 
s
o
u
r
c
e
 
m
a
t
e
r
i
a
l
 
f
r
o
m
 
a
d
d
e
d
 
t
h
e
o
r
y
 
a
n
d
 
p
r
a
c
t
i
c
e
.




-
 
*
*
2
4
/
2
4
 
q
u
e
s
t
i
o
n
 
e
n
t
r
i
e
s
*
*
 
r
e
p
r
e
s
e
n
t
e
d
 
i
n
 
t
o
p
i
c
-
w
i
s
e
 
M
a
r
k
d
o
w
n
 
w
i
t
h
 
t
y
p
e
d
 
c
o
d
e
,
 
s
t
a
t
e
m
e
n
t
,
 
o
p
t
i
o
n
s
 
a
n
d
 
s
e
p
a
r
a
t
e
l
y
 
e
x
p
l
a
i
n
e
d
 
a
n
s
w
e
r
s
.


-
 
P
Y
Q
s
 
i
n
 
t
h
e
 
u
p
l
o
a
d
e
d
 
b
a
n
k
 
a
r
e
 
a
r
r
a
n
g
e
d
 
c
h
r
o
n
o
l
o
g
i
c
a
l
l
y
 
r
a
t
h
e
r
 
t
h
a
n
 
t
o
p
i
c
-
w
i
s
e
.
 
T
h
e
y
 
a
r
e
 
r
e
g
r
o
u
p
e
d
 
b
y
 
t
e
s
t
e
d
 
c
o
n
c
e
p
t
,
 
n
o
t
 
o
r
i
g
i
n
a
l
 
f
i
l
e
n
a
m
e
 
s
e
c
t
i
o
n
 
l
a
b
e
l
s
.


-
 
S
o
m
e
 
o
r
i
g
i
n
a
l
 
c
o
d
e
 
s
c
r
e
e
n
s
h
o
t
s
 
r
e
p
l
a
c
e
 
c
o
n
s
t
r
u
c
t
o
r
 
d
e
c
l
a
r
a
t
i
o
n
s
 
w
i
t
h
 
c
o
m
m
e
n
t
s
 
`
/
/
C
o
n
s
t
r
u
c
t
o
r
 
t
o
 
i
n
i
t
i
a
l
i
z
e
 
i
n
s
t
a
n
c
e
 
v
a
r
i
a
b
l
e
s
`
 
(
n
o
t
a
b
l
y
 
q
u
e
s
t
i
o
n
s
 
4
,
 
1
3
,
 
1
5
,
 
2
2
)
.
 
S
u
c
h
 
c
o
d
e
 
i
s
 
i
n
c
o
m
p
l
e
t
e
 
a
s
 
p
r
i
n
t
e
d
 
a
n
d
 
r
e
q
u
i
r
e
s
 
a
p
p
r
o
p
r
i
a
t
e
 
c
o
n
s
t
r
u
c
t
o
r
s
 
b
e
f
o
r
e
 
i
t
 
c
a
n
 
c
o
m
p
i
l
e
.
 
T
h
e
 
e
x
p
l
a
n
a
t
i
o
n
 
d
e
s
c
r
i
b
e
s
 
i
n
t
e
n
d
e
d
 
b
e
h
a
v
i
o
u
r
 
w
i
t
h
 
c
o
n
s
t
r
u
c
t
o
r
 
v
a
l
u
e
s
 
s
h
o
w
n
 
i
n
 
`
n
e
w
 
.
.
.
(
.
.
.
)
`
.


-
 
M
a
n
y
 
s
a
m
p
l
e
 
p
r
o
g
r
a
m
s
 
o
m
i
t
 
e
x
p
l
i
c
i
t
 
s
t
r
e
a
m
 
`
c
l
o
s
e
(
)
`
.
 
I
n
 
a
c
t
u
a
l
 
J
a
v
a
 
c
o
d
e
,
 
u
s
e
 
t
r
y
-
w
i
t
h
-
r
e
s
o
u
r
c
e
s
 
w
h
e
r
e
 
a
p
p
r
o
p
r
i
a
t
e
;
 
n
o
t
e
s
 
p
r
e
s
e
r
v
e
 
e
d
u
c
a
t
i
o
n
a
l
 
s
o
u
r
c
e
 
s
t
r
u
c
t
u
r
e
 
r
a
t
h
e
r
 
t
h
a
n
 
s
i
l
e
n
t
l
y
 
r
e
p
l
a
c
i
n
g
 
c
o
d
e
.


-
 
*
*
Q
u
e
s
t
i
o
n
 
1
0
*
*
 
i
s
 
`
n
e
x
t
L
i
n
e
(
)
`
 
→
 
`
n
e
x
t
(
)
`
 
→
 
`
n
e
x
t
L
i
n
e
(
)
`
;
 
t
h
i
s
 
s
p
l
i
t
s
 
t
h
e
 
s
e
c
o
n
d
 
l
i
n
e
,
 
m
a
t
c
h
i
n
g
 
s
o
u
r
c
e
 
a
n
s
w
e
r
 
C
.
 
D
o
 
n
o
t
 
m
i
s
t
a
k
e
 
i
t
s
 
m
i
d
d
l
e
 
c
a
l
l
 
f
o
r
 
a
n
o
t
h
e
r
 
`
n
e
x
t
L
i
n
e
(
)
`
.


-
 
*
*
Q
u
e
s
t
i
o
n
 
4
*
*
 
c
u
s
t
o
m
 
c
o
d
e
 
s
t
o
r
e
s
 
`
p
i
n
*
1
0
0
0
`
 
a
n
d
 
r
e
s
t
o
r
e
s
 
`
p
i
n
=
i
n
.
r
e
a
d
I
n
t
(
)
/
1
0
0
0
`
 
(
n
o
t
 
a
d
d
i
t
i
o
n
/
s
u
b
t
r
a
c
t
i
o
n
)
.
 
S
o
u
r
c
e
 
a
n
s
w
e
r
 
C
 
i
s
 
c
o
n
s
i
s
t
e
n
t
.


-
 
`
F
i
l
e
O
u
t
p
u
t
S
t
r
e
a
m
(
.
.
.
,
 
f
a
l
s
e
)
`
 
t
r
u
n
c
a
t
e
s
;
 
`
t
r
u
e
`
 
a
p
p
e
n
d
s
.
 
A
l
l
 
f
i
l
e
-
c
o
n
t
e
n
t
s
 
e
x
a
m
p
l
e
s
 
a
s
s
u
m
e
 
f
i
l
e
 
p
a
t
h
s
 
a
r
e
 
a
c
c
e
s
s
i
b
l
e
 
p
e
r
 
q
u
e
s
t
i
o
n
 
a
s
s
u
m
p
t
i
o
n
s
.


-
 
O
r
i
g
i
n
a
l
 
c
h
o
i
c
e
s
 
s
o
m
e
t
i
m
e
s
 
i
n
c
l
u
d
e
 
s
p
a
c
i
n
g
 
v
a
r
i
a
t
i
o
n
s
 
t
h
a
t
 
a
r
e
 
h
a
r
d
 
t
o
 
e
x
p
r
e
s
s
 
i
n
 
m
o
n
o
s
p
a
c
e
 
t
e
x
t
;
 
t
r
a
i
l
i
n
g
 
a
n
d
 
l
e
a
d
i
n
g
 
s
p
a
c
e
s
 
a
r
e
 
m
a
d
e
 
e
x
p
l
i
c
i
t
 
i
n
 
e
x
p
l
a
n
a
t
i
o
n
 
w
h
e
r
e
 
r
e
l
e
v
a
n
t
.


-
 
O
r
i
g
i
n
a
l
 
s
o
u
r
c
e
'
s
 
a
n
s
w
e
r
 
l
e
t
t
e
r
s
 
a
r
e
 
r
e
c
o
r
d
e
d
,
 
b
u
t
 
e
x
a
m
 
s
t
r
a
t
e
g
y
 
i
s
 
t
o
 
d
e
r
i
v
e
 
f
r
o
m
 
c
o
d
e
 
r
a
t
h
e
r
 
t
h
a
n
 
m
e
m
o
r
i
z
e
 
l
e
t
t
e
r
s
.


-
 
T
h
e
 
s
e
l
f
-
c
r
e
a
t
e
d
 
m
i
x
e
d
-
p
r
a
c
t
i
c
e
 
t
o
p
i
c
 
i
s
 
*
*
n
o
t
*
*
 
o
r
i
g
i
n
a
l
 
s
o
u
r
c
e
 
m
a
t
e
r
i
a
l
.




*
*
V
e
r
i
f
i
c
a
t
i
o
n
:
*
*
 
O
r
i
g
i
n
a
l
 
s
c
r
e
e
n
s
h
o
t
 
f
i
l
e
s
 
w
e
r
e
 
r
e
a
d
 
a
n
d
 
q
u
e
s
t
i
o
n
 
o
u
t
p
u
t
s
 
d
e
r
i
v
e
d
 
b
y
 
J
a
v
a
 
s
e
m
a
n
t
i
c
s
.
 
S
e
l
e
c
t
e
d
 
d
e
t
a
i
l
e
d
 
e
x
a
m
p
l
e
s
 
c
a
n
 
b
e
 
r
u
n
 
l
o
c
a
l
l
y
 
o
n
c
e
 
t
h
e
 
s
o
u
r
c
e
'
s
 
o
m
i
t
t
e
d
 
c
o
n
s
t
r
u
c
t
o
r
s
 
a
r
e
 
s
u
p
p
l
i
e
d
;
 
t
h
i
s
 
p
a
c
k
a
g
e
 
s
h
o
u
l
d
 
n
o
t
 
b
e
 
c
o
n
s
t
r
u
e
d
 
a
s
 
a
 
c
l
a
i
m
 
t
h
a
t
 
e
v
e
r
y
 
i
n
c
o
m
p
l
e
t
e
 
s
o
u
r
c
e
 
s
n
i
p
p
e
t
 
c
o
m
p
i
l
e
s
 
u
n
c
h
a
n
g
e
d
.

