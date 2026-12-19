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
