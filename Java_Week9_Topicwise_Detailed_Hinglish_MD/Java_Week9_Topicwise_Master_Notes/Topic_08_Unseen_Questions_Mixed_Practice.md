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
