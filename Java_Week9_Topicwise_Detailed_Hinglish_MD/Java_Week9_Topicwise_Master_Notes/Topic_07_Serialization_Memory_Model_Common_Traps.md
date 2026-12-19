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
