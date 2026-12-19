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
