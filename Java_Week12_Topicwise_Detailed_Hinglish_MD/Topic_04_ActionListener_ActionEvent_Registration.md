# Topic 04 — ActionListener, ActionEvent and Callback: Step-by-Step

> **Learning goal:** Event-driven questions ke handler ko identify aur trace karna; callback, registration, source aur command ka complete connection samajhna.

## 1. ActionListener interface kya demand karta hai?

```java
public interface ActionListener extends EventListener {
    void actionPerformed(ActionEvent e);
}
```

Jab class `implements ActionListener` karti hai, non-abstract class ko `public void actionPerformed(ActionEvent e)` implement karna hoga. Ye Java interface implementation (Week 4) se linked hai.

## 2. Three mandatory stages

```java
class Demo implements ActionListener {
    JButton b = new JButton("Open");
    Demo() {
        b.addActionListener(this);  // registration
    }
    public void actionPerformed(ActionEvent e) { // callback
        System.out.println("clicked");
    }
}
```

1. **Listener object exists**: `this` ActionListener object hai.
2. **Register**: `b.addActionListener(this)` says button should notify this object.
3. **Event occurs**: user click karta hai → framework `actionPerformed(e)` call karta hai.

**`actionPerformed` ko `main()` manually call nahi karta** in these questions.

## 3. `ActionEvent` se kya information milti hai?

- `e.getSource()` -> event generate karne wala **Object** (often exact JButton reference).
- `e.getActionCommand()` -> event ke saath associated **String command**.
- `button.setActionCommand("SAVE")` -> custom command attach kar sakte ho.

## 4. Common question patterns

```java
if (e.getSource() == b1) { ... }
if (e.getActionCommand().equals("SAVE")) { ... }
```

Dono valid, lekin different mechanism. `e.getSource().equals("SAVE")` generally button object ko String se compare karta hai → false. `e.getActionCommand().equals(b1)` String ko button se compare karta hai → false.

## 5. Important null and safety trap

`e.getActionCommand()` normally button action mein non-null command hota hai; general event code mein defensive constant-first `"SAVE".equals(e.getActionCommand())` null-safe hai. `e.getSource() == b1` reference identity check karta hai. Practical code mein source identity ke liye `==` natural hai; source PYQs mein `.equals(b1)` bhi JButton ka default identity-based behavior deta hai.

## 6. Event trace example

```text
b1 created -> b1 registered -> click b1
Event e {source=b1, command="RED"}
Condition source==b1 -> true
label.setText("Red button")
```

**Counterexample:** `b1.setActionCommand("RED")` ke baad `getActionCommand().equals("Red")` false hoga—Java String comparison case-sensitive hai.



---

## Original PYQ 12 — 2025 Aug31 ET — S21 Q20 — MCQ

**Source PDF page(s):** 21  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

What will be output when button `Click` is clicked? Will JLabel change from `Initial` to `Clicked`?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class Test extends JFrame implements ActionListener {
    JButton b = new JButton("Click");
    JLabel l = new JLabel("Initial");
    public Test() {
        add(b, "North"); add(l, "South");
        setSize(200, 100); setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        l.setText("Clicked");
    }
    public static void main(String[] args) { new Test(); }
}
```

### 3. Original options

**A.** The label will change to "Clicked" when the button is clicked.

**B.** The label remains "Initial".

**C.** The code throws a runtime error.

**D.** The button will disappear after clicking.

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Class implements `ActionListener`, callback exists.
2. Constructor `add(b,"North")`, `add(l,"South")` karta hai.
3. Critical: **`b.addActionListener(this);` missing hai.**
4. Isliye click event ke liye `Test` register hi nahi hua; `actionPerformed` call nahi hota.
5. `l` initially `Initial` tha, wahi remains.

### 6. Baaki options kyun galat?

A would require listener registration. C: absence of listener normal runtime exception nahi hai. D: click se component remove nahi hota.

### 7. Counterexample — code change hua toh kya?

Constructor mein `b.addActionListener(this);` add karo; click par now `Clicked` show hoga.

### 8. Final answer (explanation ke baad)

**Source-marked answer: B**.


---

## Original PYQ 14 — 2025 Dec18 ET — S33 Q6 — MCQ

**Source PDF page(s):** 23  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

What happens when the button labelled "Press" is clicked?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class DemoFrame extends JFrame implements ActionListener {
    JButton b = new JButton("Press");
    JLabel l = new JLabel("Start");
    public DemoFrame() {
        add(b, "North"); add(l, "South");
        b.addActionListener(this);
        setSize(200,100); setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        l.setText("Button Pressed");
    }
    public static void main(String[] args) { new DemoFrame(); }
}
```

### 3. Original options

**A.** The label will change to "Button Pressed" when the button is clicked.

**B.** The label remains "Start".

**C.** The code throws a runtime error.

**D.** The button will disappear after clicking.

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Button aur label create; label initial `Start`.
2. `b.addActionListener(this)` **present**—this is difference from Q12.
3. Click -> registered callback `actionPerformed` executes.
4. `l.setText("Button Pressed")` existing label update; target state achieved.

### 6. Baaki options kyun galat?

B Q12 ke liye correct tha because registration missing; yahan nahi. C/D no exception, no removal in given code.

### 7. Counterexample — code change hua toh kya?

Remove only `b.addActionListener(this)` line—without changing callback implementation—answer becomes B. **One-line change reverses answer.**

### 8. Final answer (explanation ke baad)

**Source-marked answer: A**.

## Registration compare

| Question | Listener attached? | Click changes label? |
|---|---|---|
| PYQ 12 | No | No |
| PYQ 14 | Yes | Yes |

**Same two lines of callback code**, lekin registration missing/present hone se answer reverse ho gaya.
