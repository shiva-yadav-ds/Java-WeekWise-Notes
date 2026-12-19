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


