# Topic 07 — JTextField, JTextArea, JLabel and Form Submission

## 1. User input ko handle karna

`JTextField` typically one-line text input hai; `JTextArea` multi-line. `JLabel` read-only display text. Question mein `getText` ka source aur `setText` ka destination identify karna hota hai.

```java
JTextField input = new JTextField(15);
JLabel output = new JLabel("Output:");
JButton submit = new JButton("Submit");
submit.addActionListener(e -> output.setText("Output: " + input.getText()));
```

## 2. Read/update direction

```text
User types: Java
    |
input.getText() -> "Java" (String)
    |
"Output: " + "Java" -> "Output: Java"
    |
output.setText(...) -> visible label changed
```

`input.setText(...)` input modify karega. `output.getText()` output read karega, modify nahi.

## 3. Important comparison

| Requirement | Correct operation |
|---|---|
| Text-field se typed input lena | `field.getText()` |
| Label par user input dikhana | `label.setText(field.getText())` |
| Prefix ke saath dikhana | `label.setText("Output: " + field.getText())` |
| Field clear karna | `field.setText("")` |
| Numeric input | `Integer.parseInt(field.getText())` (validation needed) |

## 4. Common error

```java
label.setText("Submitted");
```

Ye fixed message hai, **typed content nahi**. Agar question specifically typed text ko label par show karna chahta hai, ye sufficient nahi. Counterexample: user `Hello` type kare ya `Java`, output same `Submitted` hi rahega.

## 5. Better real-world practice

- Empty string check `field.getText().isBlank()` (modern Java).
- Long operations ActionListener mein directly chalane se UI freeze ho sakta hai; background work ke liye `SwingWorker` use hota hai.
- Swing components ko ideally Event Dispatch Thread par create/update karo.



---

## Original PYQ 15 — 2025 Dec18 ET — S33 Q7 — MSQ

**Source PDF page(s):** 24  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Choose correct CODE SEGMENT to make JLabel display the text entered in JTextField after Submit click.

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class NameEcho extends JFrame implements ActionListener {
    JButton b = new JButton("Submit");
    JTextField t = new JTextField(10);
    JLabel l = new JLabel("Output: ");
    public NameEcho() {
        JPanel p = new JPanel();
        p.add(t); p.add(b); p.add(l); add(p);
        b.addActionListener(this);
        setSize(200, 120); setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        // CODE SEGMENT
    }
    public static void main(String[] args) { new NameEcho(); }
}
```

### 3. Original options

**A**
```java
String name = t.getText();
l.setText("Output: " + name);
```
**B**
```java
l.setText("Submitted");
```
**C**
```java
l.setText(t);
```
**D**
```java
l.setText("Output: " + t.getText());
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. User text field `t` mein for example `Ravi` type karta hai.
2. `t.getText()` returns String `"Ravi"`.
3. A variable mein save karke `"Output: Ravi"` set karta; D direct String expression use karta—same output.
4. `l.setText(...)` label replace karta; field khud unchanged.

### 6. Baaki options kyun galat?

B fixed text, user input display nahi. C `JLabel.setText` expects String; `t` is JTextField object => compile error.

### 7. Counterexample — code change hua toh kya?

To display input without prefix, use `l.setText(t.getText())`. To clear field as well, add `t.setText("")` after updating label.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, D**.

## Practice with your own input

Suppose user enters `IITM` in `JTextField t`.

`label.setText("Output: " + t.getText())` → `Output: IITM`.

**Counterexample:** `label.setText("Output: ")` sirf prefix rakhega; input omit ho gaya.
