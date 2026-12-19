# Topic 06 — JCheckBox and Toggle Buttons: State-Based Events

## 1. State kya hoti hai?

Button click ek **event** hai, lekin checkbox/toggle mein current **state** bhi maintain hoti hai. `JCheckBox` selected/unselected ho sakta hai; `JToggleButton` pressed/unpressed. Week 12 PYQ mein `JButton` ke `isSelected()` ko confuse kiya gaya hai.

## 2. Difference table

| Component | User action | Useful method |
|---|---|---|
| `JButton` | Click | `addActionListener` |
| `JCheckBox` | Check/uncheck | `isSelected()` |
| `JToggleButton` | Toggle state | `isSelected()` |
| `JTextField` | Type text | `getText()` |
| `JLabel` | Display text | `setText()` |

## 3. Checkbox example

```java
JCheckBox cb = new JCheckBox("Agree");
JLabel status = new JLabel("Waiting");
cb.addActionListener(e -> {
    if (cb.isSelected()) status.setText("Checked");
    else status.setText("Unchecked");
});
```

Agar cb selected hai, `cb.isSelected()` true. `e.getSource()==cb` sirf batata hai event cb se aaya; check state batane ke liye `isSelected` use karo.

## 4. Toggle button ka simple state machine

```text
Initial state: OFF
Click #1: ON
Click #2: OFF
Click #3: ON
```

`setText("ON")` label badalta hai; actual selected state ko `setSelected(...)` se set karte hain. Action command bhi alag hai. Source Q13 mein target **label text toggle** hai, so label ke current text ko compare karte hain, button state ko nahi.

## 5. `ActionCommand` ko toggle state ke saath confuse mat karo

Button command typically constant rehta hai; selected state har click par change hoti hai. Agar dono ko synchronize karna hai toh listener mein explicitly change karo. `getActionCommand().equals("ON")` se current label text ya selected state automatically infer nahi hota.

## 6. Counterexample

```java
JCheckBox box = new JCheckBox("Agree");
System.out.println(box.isSelected()); // false initially
box.setSelected(true);
System.out.println(box.isSelected()); // true
```

`setText("Agree")` likhne se selected state true nahi ho jaayegi.



---

## Original PYQ 02 — 2022 Dec11 ET — S02 Q8 — MCQ

**Source PDF page(s):** 3–4  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

Clicking Button should show `Button Clicked`; selecting Check Box should show `CheckBox Selected`. Which `actionPerformed` code segment works?

### 2. Given Java code (typed from source)

```java
class ButtonDemo extends JFrame implements ActionListener {
    JButton btn;
    JCheckBox cb;
    JLabel label;
    JPanel p1, p2, p3;
    public ButtonDemo() {
        // p1, p2, p3 JPanel objects created
        btn = new JButton("Button");
        cb = new JCheckBox("Check Box");
        label = new JLabel();
        // btn, label, cb added to p1, p2, p3 respectively
        // p1, p2, p3 added to frame at North, Center, South
        btn.addActionListener(this);
        cb.addActionListener(this);
        setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        // CODE SEGMENT
    }
}
public class GUITest {
    public static void main(String[] args) { new ButtonDemo(); }
}
```

### 3. Original options

**A**
```java
if(e.getSource().equals(btn)) label.setText("Button Clicked");
if(cb.isSelected()) label.setText("CheckBox Selected");
```
**B**
```java
if(e.isSelected().equals(btn)) label.setText("Button Clicked");
if(e.isSelected().equals(cb)) label.setText("CheckBox Selected");
```
**C**
```java
if(e.equals(btn)) label.setText("Button Clicked");
if(e.equals(cb)) label.setText("CheckBox Selected");
```
**D**
```java
if(btn.isSelected()) label.setText("Button Clicked");
if(cb.isSelected()) label.setText("CheckBox Selected");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Button click: `e.getSource()` gives btn; first condition true → `Button Clicked`.
2. Checkbox selection: `cb.isSelected()` true → `CheckBox Selected`.
3. Separate `if`s ka matlab dono independent check honge. Given intended states mein required label milta hai.
4. Dhyan do: agar checkbox already selected ho aur button click karo toh A second `if` first result overwrite kar sakta hai. Question ke shown interaction ke liye A intended hai; general robust version `else if (e.getSource()==cb)` use karega.

### 6. Baaki options kyun galat?

B: `ActionEvent` mein `isSelected()` method nahi (compile error). C: event object JButton/JCheckBox ka same object nahi. D: ordinary JButton `isSelected()` click signal nahi; selected checkbox ke saath independent event identify nahi hota.

### 7. Counterexample — code change hua toh kya?

Robust version: `if(e.getSource()==btn) ... else if(e.getSource()==cb) label.setText(cb.isSelected()?"CheckBox Selected":"CheckBox Deselected");`

### Source caution

Original source intentionally uses `// p1,p2,p3 ... created` placeholders; unhe complete runnable setup samajhkar copy na karein.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A**.


---

## Original PYQ 06 — 2024 Apr28 ET — S11 Q24 — MCQ

**Source PDF page(s):** 10–11  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

A Toggle button must make panel `pnlColor` red on first click, blue on second, red again on third. Which action handler works?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
public class FClass extends JFrame implements ActionListener {
    JButton btnToggle;
    JPanel pnlColor, pnlBtn;
    public FClass() {
        setSize(200,200);
        btnToggle = new JButton("Toggle");
        btnToggle.addActionListener(this);
        btnToggle.setActionCommand("red");
        pnlColor = new JPanel();
        pnlBtn = new JPanel();
        pnlBtn.add(btnToggle);
        add(pnlBtn, "South");
        add(pnlColor, "Center");
        setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        // CODE BLOCK
    }
    public static void main(String[] args) { new FClass(); }
}
```

### 3. Original options

**A**
```java
if(e.getActionCommand().equals("red")) {
    btnToggle.setActionCommand("blue");
    pnlColor.setBackground(Color.red);
} else if(e.getActionCommand().equals("blue")) {
    btnToggle.setActionCommand("red");
    pnlColor.setBackground(Color.blue);
}
```
**B**
```java
if(btnToggle.isSelected()) pnlColor.setBackground(Color.red);
else pnlColor.setBackground(Color.blue);
```
**C**
```java
if(e.getActionCommand().equals("red"))
    btnToggle.setActionCommand("blue");
else if(e.getActionCommand().equals("blue"))
    btnToggle.setActionCommand("red");
```
**D**
```java
if(e.getSource().equals("red")) {
    btnToggle.setActionCommand("blue");
    pnlColor.setBackground(Color.red);
} else if(e.getSource().equals("blue")) {
    btnToggle.setActionCommand("red");
    pnlColor.setBackground(Color.blue);
}
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Initial command `red`.
2. First click branch red -> set panel **red**, change command to blue.
3. Second click command blue -> set panel **blue**, change command to red.
4. Third click red -> panel red again. State machine works.
5. `JButton` (not `JToggleButton`) command ko manually flip karna is question ka central idea hai.

### 6. Baaki options kyun galat?

B regular JButton `isSelected()` ko toggle-state mechanism samajh raha hai; ordinary JButton click par true/false alternate guarantee nahi. C command flip karta hai but panel color update nahi karta. D source Object ko String se compare karta hai.

### 7. Counterexample — code change hua toh kya?

Replace `btnToggle` with `JToggleButton` and use its `isSelected()`—then B-style logic can implement alternate colors, if initial state/first-click mapping adjusted correctly.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A**.


---

## Original PYQ 13 — 2025 Aug31 ET — S21 Q24 — MSQ

**Source PDF page(s):** 22  |  **Question type:** MSQ

### 1. Original question — kya poochha hai?

Which code segments toggle label `l` between ON and OFF each time `Toggle` button is clicked?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.event.*;
public class ToggleLabel extends JFrame implements ActionListener {
    JButton b = new JButton("Toggle");
    JLabel l = new JLabel("ON");
    public ToggleLabel() {
        JPanel p = new JPanel();
        p.add(b); p.add(l); add(p);
        b.addActionListener(this);
        setSize(200,100); setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        // CODE SEGMENT
    }
    public static void main(String[] args) { new ToggleLabel(); }
}
```

### 3. Original options

**A**
```java
if (l.getText().equals("ON")) l.setText("OFF");
else l.setText("ON");
```
**B**
```java
l.setText("OFF");
```
**C**
```java
String s = l.getText();
if (s.equals("ON")) l.setText("OFF");
else l.setText("ON");
```
**D**
```java
if (b.getText().equals("ON")) l.setText("OFF");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Label initial value `ON`.
2. A/C current **label** text read karte hain, `ON` -> `OFF`.
3. Next click `OFF` -> `ON` else branch.
4. Every subsequent click state alternate. `b` button ka visible text `Toggle` constant hai; state `l` mein stored hai.

### 6. Baaki options kyun galat?

B permanently OFF; toggle nahi. D button ke `Toggle` text ko `ON` se compare karta hai—false, label unchanged.

### 7. Counterexample — code change hua toh kya?

Change initial label `"OFF"`: A/C first click set `ON`, second `OFF`—still alternate. D still fails.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A, C**.


---

## Original PYQ 17 — 2026 Sep13 ET — S30 Q19 — MCQ

**Source PDF page(s):** 27–28  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

A traffic signal button must switch green on first click, red on next, then green again. Choose working `actionPerformed()` code segment.

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
public class TrafficSignal extends JFrame implements ActionListener {
    JButton btnSignal;
    JPanel pnlSignal;
    public TrafficSignal() {
        setSize(200,200);
        btnSignal = new JButton("Signal");
        btnSignal.addActionListener(this);
        btnSignal.setActionCommand("ON");
        pnlSignal = new JPanel();
        add(btnSignal,"South");
        add(pnlSignal,"Center");
        setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        // CODE FOR SWITCHING SIGNAL
    }
    public static void main(String[] args) { new TrafficSignal(); }
}
```

### 3. Original options

**A**
```java
if(e.getActionCommand().equals("ON")) {
    btnSignal.setActionCommand("OFF");
    pnlSignal.setBackground(Color.green);
} else if(e.getActionCommand().equals("OFF")) {
    btnSignal.setActionCommand("ON");
    pnlSignal.setBackground(Color.red);
}
```
**B**
```java
if(btnSignal.isSelected()) pnlSignal.setBackground(Color.green);
else pnlSignal.setBackground(Color.red);
```
**C**
```java
if(e.getActionCommand().equals("ON"))
    btnSignal.setActionCommand("OFF");
else if(e.getActionCommand().equals("OFF"))
    btnSignal.setActionCommand("ON");
```
**D**
```java
if(e.getSource().equals("ON")) {
    btnSignal.setActionCommand("OFF");
    pnlSignal.setBackground(Color.green);
} else if(e.getSource().equals("OFF")) {
    btnSignal.setActionCommand("ON");
    pnlSignal.setBackground(Color.red);
}
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Initial command ON.
2. First click: ON branch -> green, next command OFF.
3. Second click: OFF branch -> red, next command ON.
4. Third click again ON -> green. State machine correct.
5. Exactly Q6's red-blue command-flip pattern with green-red values.

### 6. Baaki options kyun galat?

B: normal JButton `isSelected()` is not a click-toggle state. C command flips but background untouched. D `getSource()` returns button object, not `"ON"`/`"OFF"` String.

### 7. Counterexample — code change hua toh kya?

Change `JButton` to `JToggleButton` and use `isSelected()` properly, another valid implementation can be built—but it's not what option B does for this given JButton.

### 8. Final answer (explanation ke baad)

**Source-marked answer: A**.

## Toggle trace comparison

| Q06 (red/blue) | Q17 (green/red) |
|---|---|
| Initial command red | Initial command ON |
| First click red | First click green |
| Next command blue | Next command OFF |
| Second click blue | Second click red |
| Next command red | Next command ON |

Q13 different hai: usme **label ka current text hi state** hai; action command change karna necessary nahi.
