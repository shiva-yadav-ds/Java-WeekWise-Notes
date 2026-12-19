# Topic 05 — `getSource()` vs `getActionCommand()`: Complete Mastery

> **Ye Week 12 ka most repeated PYQ pattern hai.** Same button event ko do tarikon se distinguish kar sakte ho; unhe interchange mat karo.

## 1. Compare in one table

| Code | Return type | Compare with | Example |
|---|---|---|---|
| `e.getSource()` | `Object` | `JButton b1` object | `e.getSource() == b1` |
| `e.getActionCommand()` | `String` | String command | `"RED".equals(e.getActionCommand())` |
| `b1.getText()` | `String` | Current visible label | `"Red".equals(b1.getText())` |
| `b1.setActionCommand("X")` | `void` | Configures later event command | Command becomes `X` |

## 2. One runnable example—two correct ways

```java
JButton red = new JButton("Red");
JButton green = new JButton("Green");
red.setActionCommand("RED");
green.setActionCommand("GREEN");
red.addActionListener(e -> {
    // First option: identify exact object
    if (e.getSource() == red) System.out.println("Red");
});
green.addActionListener(e -> {
    // Second option: identify command string
    if ("GREEN".equals(e.getActionCommand())) System.out.println("Green");
});
```

## 3. Why common wrong options fail

**Wrong:** `e.getActionCommand().equals(red)` — String compared to button object, false.

**Wrong:** `e.getSource().equals("RED")` — JButton compared to String, false.

**Wrong:** `e.equals(red)` — `e` is **event object**, not button object.

**Wrong:** `e.getSource().equals(red.getText())` — source Object vs String.

## 4. Default command vs explicit command

A regular `JButton("Submit")` generally uses action command equal to the button model's action command, defaulting to text when not explicitly set. But after `button.setActionCommand("SEND")`, its text `"Submit"` and command `"SEND"` differ. **Exam mein `setActionCommand` milte hi command exactly us string ko note karo.**

## 5. Question-solving checklist

1. `setActionCommand` search karo.
2. `getSource` ya `getActionCommand` check karo.
3. Left and right comparison ke types likho.
4. Exact string (case and spaces) compare karo.
5. True branch mein jis specific label ka `setText` hota hai, wahi update hoga.
6. MCQ/MSQ mein har option separately evaluate karo; ek correct milne par rukna mat.

## 6. Counterexample: same text, different buttons

```java
JButton b1 = new JButton("OK");
JButton b2 = new JButton("OK");
```

Dono ka default command same ho sakta hai, isliye `"OK"` se unmein distinction nahi hogi. `e.getSource() == b1` and `== b2` se unique object identify karoge. Isi liye source comparison generally robust hai.



---

## Original PYQ 01 — 2022 Aug07 ET — S01 Q18 — MSQ

**Source PDF page(s):** 1–2  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Choose the correct code segment inside `actionPerformed()` such that clicking Red/Green changes the label on the North panel to `Red button` / `Green button`.

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class ButtonEvents extends JFrame implements ActionListener {
    private JButton b1, b2;
    private JLabel l1;
    JPanel panel1, panel2;
    public ButtonEvents() {
        b1 = new JButton("Red");
        b2 = new JButton("Green");
        panel1 = new JPanel();
        panel1.add(b1); panel1.add(b2);
        add(panel1, "South");
        l1 = new JLabel("");
        panel2 = new JPanel(); panel2.add(l1);
        add(panel2, "North");
        setVisible(true); setSize(400, 400);
        b1.setActionCommand("RED");
        b2.setActionCommand("GREEN");
        b1.addActionListener(this);
        b2.addActionListener(this);
    }
    public void actionPerformed(ActionEvent e) {
        // CODE BLOCK
    }
    public static void main(String[] args) { new ButtonEvents(); }
}
```

### 3. Original options

**A**
```java
if(e.getSource().equals(b1)) l1.setText("Red button");
else if(e.getSource().equals(b2)) l1.setText("Green button");
```
**B**
```java
if(e.getActionCommand().equals(b1)) l1.setText("Red button");
else if(e.getActionCommand().equals(b2)) l1.setText("Green button");
```
**C**
```java
if(e.getActionCommand().equals("RED")) l1.setText("Red button");
else if(e.getActionCommand().equals("GREEN")) l1.setText("Green button");
```
**D**
```java
if(e.getSource().equals("RED")) l1.setText("Red button");
else if(e.getSource().equals("GREEN")) l1.setText("Green button");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. `b1/b2` create ho gaye; `panel1` South mein, `l1` North mein.
2. Dono buttons `this` listener ke saath registered hain.
3. Red click: `getSource()==b1`, `getActionCommand()=="RED"` (String) → A aur C ke first condition true → `l1` = `Red button`.
4. Green click: same logic second condition true → `l1` = `Green button`.
5. Layout positions label ke placement ko affect karti hain, event comparison ko nahi.

### 6. Baaki options kyun galat?

B: `String.equals(JButton)` false. D: `JButton.equals(String)` false. **MSQ mein do answers independent correct ho sakte hain.**

### 7. Counterexample — code change hua toh kya?

Change `b1.setActionCommand("BLUE")` but leave C comparing `"RED"`: ab A still work karega, C fail. Isi se source-vs-command samajh aata hai.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, C**.


---

## Original PYQ 04 — 2023 Dec24 ET — S07 Q19 — MSQ

**Source PDF page(s):** 7–8  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Clicking buttons ON / OFF should change label to `On` / `Off`. Choose all correct `actionPerformed` segments.

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class ButtonEvents extends JFrame implements ActionListener {
    private JButton b1, b2;
    private JLabel l1;
    JPanel panel1, panel2;
    public ButtonEvents() {
        b1 = new JButton("On"); b2 = new JButton("Off");
        panel1 = new JPanel(); panel1.add(b1); panel1.add(b2);
        add(panel1,"South");
        l1 = new JLabel(""); panel2 = new JPanel(); panel2.add(l1);
        add(panel2,"North");
        setSize(400,300); setVisible(true);
        b1.setActionCommand("s1");
        b2.setActionCommand("s2");
        b1.addActionListener(this); b2.addActionListener(this);
    }
    public void actionPerformed(ActionEvent e) { // CODE BLOCK }
    public static void main(String[] args) { new ButtonEvents(); }
}
```

### 3. Original options

**A**
```java
if(e.getSource().equals(b1)) l1.setText("On");
else if(e.getSource().equals(b2)) l1.setText("Off");
```
**B**
```java
if(e.getActionCommand().equals(b1)) l1.setText("On");
else if(e.getActionCommand().equals(b2)) l1.setText("Off");
```
**C**
```java
if(e.getActionCommand().equals("s1")) l1.setText("On");
else if(e.getActionCommand().equals("s2")) l1.setText("Off");
```
**D**
```java
if(e.getSource().equals("s1")) l1.setText("On");
else if(e.getSource().equals("s2")) l1.setText("Off");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. `b1` click source b1 aur command `s1`; A/C first branch executes.
2. `b2` click source b2 aur command `s2`; A/C second branch executes.
3. Note `On` button text aur `s1` command different strings hain.

### 6. Baaki options kyun galat?

B compares String with JButton object, D JButton with String. Dono false.

### 7. Counterexample — code change hua toh kya?

If action command changed to `s3`, A unaffected while C's b1 condition fails.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, C**.


---

## Original PYQ 05 — 2024 Apr28 ET — S11 Q22 — MSQ

**Source PDF page(s):** 9–10  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

On clicking Button 1 label becomes `Button 1 clicked`; clicking Button 2 changes to `Button 2 clicked`. Choose correct code segment(s).

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class ButtonEvents extends JFrame implements ActionListener {
    private JButton btn1, btn2;
    private JLabel label1;
    public ButtonEvents() {
        btn1 = new JButton("Button 1");
        btn2 = new JButton("Button 2");
        JPanel panel = new JPanel();
        panel.add(btn1); panel.add(btn2);
        add(panel,"North");
        label1 = new JLabel("No button clicked yet.");
        add(label1,"South");
        btn1.setActionCommand("btn1");
        btn2.setActionCommand("btn2");
        btn1.addActionListener(this);
        btn2.addActionListener(this);
        setVisible(true);
    }
    public void actionPerformed(ActionEvent e) { // CODE SEGMENT }
    public static void main(String[] args) { new ButtonEvents(); }
}
```

### 3. Original options

**A**
```java
if(e.getActionCommand().equals("btn1"))
    label1.setText("Button 1 clicked");
else if(e.getActionCommand().equals("btn2"))
    label1.setText("Button 2 clicked");
```
**B**
```java
if(e.getSource().equals(btn1))
    label1.setText("Button 1 clicked");
else if(e.getSource().equals(btn2))
    label1.setText("Button 2 clicked");
```
**C**
```java
if(e.getActionCommand().equals("Button 1"))
    label1.setText("Button 1 clicked");
else if(e.getActionCommand().equals("Button 2"))
    label1.setText("Button 2 clicked");
```
**D**
```java
if(e.getSource().equals("btn1"))
    label1.setText("Button 1 clicked");
else if(e.getSource().equals("btn2"))
    label1.setText("Button 2 clicked");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Source button b1/b2 object ke through identify ho sakta hai → B.
2. `setActionCommand("btn1" / "btn2")` explicitly defined, so A exactly matches.
3. Label initially no button clicked; first click correct label update karta hai; next click overwrite karta hai.

### 6. Baaki options kyun galat?

C wrong because commands `btn1`/`btn2` hain, visible texts `Button 1`/`Button 2` nahi. D source object ko string se compare karta hai.

### 7. Counterexample — code change hua toh kya?

Remove both `setActionCommand` calls: B generally still work karega, but A fail; C may then match default button text. This variation tests exact effect of `setActionCommand`.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, B**.


---

## Original PYQ 08 — 2024 Sep01 ET — S19 Q23 — MSQ

**Source PDF page(s):** 13–14  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Click Encrypt to show `Text encrypted`, click Decrypt to show `Text decrypted` on label. Which handler segments work?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class ButtonEvents extends JFrame implements ActionListener {
    private JButton b1, b2;
    private JLabel l1;
    JPanel panel1, panel2;
    public ButtonEvents() {
        b1 = new JButton("Encrypt");
        b2 = new JButton("Decrypt");
        panel1 = new JPanel();
        panel1.add(b1); panel1.add(b2);
        add(panel1,"South");
        l1 = new JLabel("");
        panel2 = new JPanel();
        panel2.add(l1); add(panel2,"North");
        setVisible(true); setSize(400,400);
        b1.setActionCommand("action1");
        b2.setActionCommand("action2");
        b1.addActionListener(this); b2.addActionListener(this);
    }
    public void actionPerformed(ActionEvent e) { // CODE BLOCK }
    public static void main(String[] args) { new ButtonEvents(); }
}
```

### 3. Original options

**A**
```java
if(e.getActionCommand().equals("action1")) l1.setText("Text encrypted");
else if(e.getActionCommand().equals("action2")) l1.setText("Text decrypted");
```
**B**
```java
if(e.getActionCommand().equals("b1")) l1.setText("Text encrypted");
else if(e.getActionCommand().equals("b2")) l1.setText("Text decrypted");
```
**C**
```java
if(e.getSource().equals(b1)) l1.setText("Text encrypted");
else if(e.getSource().equals(b2)) l1.setText("Text decrypted");
```
**D**
```java
if(e.getSource().equals("action1")) l1.setText("Text encrypted");
else if(e.getSource().equals("action2")) l1.setText("Text decrypted");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Encrypt button has source b1, command action1 → A/C first branch true.
2. Decrypt button has source b2, command action2 → A/C second branch true.
3. Both label updates use same l1 object; click changes text, no new frame constructed.

### 6. Baaki options kyun galat?

B compares action command to wrong `"b1"`/`"b2"` string; D compares Object to String.

### 7. Counterexample — code change hua toh kya?

If commands were actually `b1`, `b2`, B would work, but this question explicitly sets `action1`, `action2`.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, C**.


---

## Original PYQ 09 — 2024 Dec22 ET — S14 Q23 — MSQ

**Source PDF page(s):** 15–16  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Play click should show `Playing content` and Pause click `Content paused`. Which `actionPerformed` code segments implement behaviour?

### 2. Given Java code (typed from source)

```java
import java.awt.*;
import javax.swing.*;
import java.awt.event.*;
class ButtonDemo extends JFrame implements ActionListener {
    JButton btnPlay, btnPause;
    JLabel label1;
    JPanel p1, p2;
    public ButtonDemo() {
        p1 = new JPanel(); p2 = new JPanel();
        btnPlay = new JButton("Play");
        btnPause = new JButton("Pause");
        label1 = new JLabel("Click a button");
        p1.add(btnPlay); p1.add(btnPause);
        p2.add(label1);
        add(p1,"Center"); add(p2,"South");
        btnPlay.setActionCommand("Play");
        btnPause.setActionCommand("Pause");
        btnPlay.addActionListener(this);
        btnPause.addActionListener(this);
        setSize(300,150); setVisible(true);
    }
    public void actionPerformed(ActionEvent e) { // CODE SEGMENT }
}
public class GUITest { public static void main(String[] args) { new ButtonDemo(); } }
```

### 3. Original options

**A**
```java
if(e.getSource().equals(btnPlay)) label1.setText("Playing content");
else if(e.getSource().equals(btnPause)) label1.setText("Content paused");
```
**B**
```java
if(e.getActionCommand().equals("Play")) label1.setText("Playing content");
else if(e.getActionCommand().equals("Pause")) label1.setText("Content paused");
```
**C**
```java
if(e.getSource().equals("Play")) label1.setText("Playing content");
else if(e.getSource().equals("Pause")) label1.setText("Content paused");
```
**D**
```java
if(e.getActionCommand().equals(btnPlay)) label1.setText("Playing content");
else if(e.getActionCommand().equals(btnPause)) label1.setText("Content paused");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Play: event source `btnPlay`, command `Play` → A/B correct; label becomes Playing content.
2. Pause: source `btnPause`, command `Pause` → A/B correct; label becomes Content paused.
3. Same callback handles both buttons; no manual polling required.

### 6. Baaki options kyun galat?

C: source object vs String. D: action-command String vs button object.

### 7. Counterexample — code change hua toh kya?

Set action command `START` for Play but leave button text `Play` → A still true, B's comparison fails.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, B**.


---

## Original PYQ 11 — 2025 Apr13 ET — S20 Q24 — MSQ

**Source PDF page(s):** 19–20  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Order button should show `Order placed successfully`; Cancel Order should show `Order canceled`. Choose all working actionPerformed segments.

### 2. Given Java code (typed from source)

```java
import java.awt.*;
import javax.swing.*;
import java.awt.event.*;
class OrderDemo extends JFrame implements ActionListener {
    JButton btnOrder, btnCancel;
    JLabel label1;
    JPanel p1, p2;
    public OrderDemo() {
        p1 = new JPanel(); p2 = new JPanel();
        btnOrder = new JButton("Order");
        btnCancel = new JButton("Cancel Order");
        label1 = new JLabel("Select an option");
        p1.add(btnOrder); p1.add(btnCancel); p2.add(label1);
        add(p1,"Center"); add(p2,"South");
        btnOrder.setActionCommand("Order");
        btnCancel.setActionCommand("Cancel");
        btnOrder.addActionListener(this);
        btnCancel.addActionListener(this);
        setSize(350,150); setVisible(true);
    }
    public void actionPerformed(ActionEvent e) { // CODE SEGMENT }
}
public class OrderTest { public static void main(String[] args) { new OrderDemo(); } }
```

### 3. Original options

**A**
```java
if(e.getSource().equals(btnOrder)) label1.setText("Order placed successfully");
else if(e.getSource().equals(btnCancel)) label1.setText("Order canceled");
```
**B**
```java
if(e.getSource().equals("Order")) label1.setText("Order placed successfully");
else if(e.getSource().equals("Cancel")) label1.setText("Order canceled");
```
**C**
```java
if(e.getActionCommand().equals("Order")) label1.setText("Order placed successfully");
else if(e.getActionCommand().equals("Cancel")) label1.setText("Order canceled");
```
**D**
```java
if(e.getActionCommand().equals(btnOrder)) label1.setText("Order placed successfully");
else if(e.getActionCommand().equals(btnCancel)) label1.setText("Order canceled");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Order has source btnOrder and action command `Order` → A/C correct.
2. Cancel Order has source btnCancel but action command `Cancel` (not visible text `Cancel Order`) → A/C second branch correct.
3. Important code reading clue: `setActionCommand("Cancel")` differs from `new JButton("Cancel Order")`.

### 6. Baaki options kyun galat?

B: JButton object compared to String. D: String action command compared to JButton object.

### 7. Counterexample — code change hua toh kya?

If code changes to `btnCancel.setActionCommand("Cancel Order")`, option C needs corresponding string update, A still valid.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, C**.

## All repeated PYQs — link in your thinking

Q01 Red/Green → Q04 On/Off → Q05 Button1/Button2 → Q08 Encrypt/Decrypt → Q09 Play/Pause → Q11 Order/Cancel. Har question ka core same: **source object vs action-command String**. Unhe alag facts mat ratto.
