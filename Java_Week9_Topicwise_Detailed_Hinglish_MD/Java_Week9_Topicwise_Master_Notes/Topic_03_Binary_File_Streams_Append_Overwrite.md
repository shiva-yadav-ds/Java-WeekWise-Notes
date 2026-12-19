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


