# Topic 08 — GUI Mistakes, Event Dispatch Thread and New-PYQ Strategy

## 1. Compilation, display aur event response: three independent checks

Jab GUI question mile, pehle check karo:

1. **Compile?** `public void actionPerformed(ActionEvent e)` correct signature hai? Imports aur class names valid hain?
2. **UI created?** `JFrame`/components add + visible kiye gaye hain?
3. **Behaviour wired?** `button.addActionListener(this)` hua hai? Handler mein correct target update hota hai?

Agar compile nahi hoga toh listener-output reasoning irrelevant. Agar listener register nahi hua toh handler code valid hone par bhi click se call nahi hoga.

## 2. Event Dispatch Thread (EDT)

Swing single-threaded UI toolkit hai. User interactions EDT par dispatch hote hain. Real applications mein:

```java
public static void main(String[] args) {
    javax.swing.SwingUtilities.invokeLater(() -> new MyWindow());
}
```

Long network/file work EDT par mat chalao. Ye **extra practical knowledge** hai; source PYQ mein EDT absent ho toh question ko isi absence ke basis par wrong na mark karo, jab tak specifically thread-safety poochha na ho.

## 3. `setVisible`, `setSize`, `pack`

- `setSize(w,h)` window dimensions set karta hai.
- `pack()` preferred sizes/layout ke basis par size set karta hai.
- `setVisible(true)` window display karta hai.
- `setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE)` close behaviour specify karta hai.

## 4. 7 exam trap rules

| Trap | Correct mental model |
|---|---|
| `getSource()` compared with `"ON"` | Object vs String mismatch |
| `getActionCommand()` compared with `JButton` | String vs Object mismatch |
| Handler defined but not registered | Click cannot invoke that listener |
| `getText()` instead of `setText()` | Read vs update |
| `getSource()` compared to action-command string | Incorrect object/string comparison |
| Layout options have same add order but different regions | Inspect `North/Center/South` |
| MCQ options vs MSQ options | In MSQ **every** option independently test |

## 5. Universal step-by-step procedure

```text
Question asks: what do we want after click?
 -> Identify component that user clicks
 -> Identify callback registration
 -> Build event {source, command}
 -> Evaluate each option's conditions
 -> Update exact target component
 -> Describe final UI state in text
 -> Select option(s)
```

## 6. One powerful counterexample

```java
JButton a = new JButton("ON");
JButton b = new JButton("ON");
a.addActionListener(e -> System.out.println(e.getActionCommand()));
b.addActionListener(e -> System.out.println(e.getActionCommand()));
```

Dono click same command `ON` de sakte hain. Unique sender detect karna hai toh `getSource()` best. Agar actions semantically same hai, common command useful ho sakta hai.



## Troubleshooting GUI questions

1. Agar source code mein `// CODE SEGMENT` hai, compare the proposed inserted fragment—blank ko compilation error mat treat karo.
2. Agar source comments mein `// panels are created` hai, source as posed assumes setup done; independently runnable project banane ke liye real creation lines add hongi.
3. Agar question key aur GUI illustration contradict karein, dono ko clearly identify karo (PYQ 16).
4. Real Java application mein use `SwingUtilities.invokeLater(...)`, listener registrations and proper close policy.
