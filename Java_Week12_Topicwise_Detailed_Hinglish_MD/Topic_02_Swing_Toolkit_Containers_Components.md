# Topic 02 — Swing Toolkit: JFrame, JPanel, JButton, JLabel, JTextField

> **Learning goal:** Objects ko identify karke decide kar paana ki question mein UI create ho rahi hai, visible text change ho raha hai, ya user input read ho raha hai.

## 1. Swing vs AWT

Java ke `java.awt` mein GUI ke older components/layout/event utilities hain; `javax.swing` mein lightweight Swing components hain: `JFrame`, `JPanel`, `JButton`, `JLabel`, `JTextField`, `JTextArea`, `JCheckBox`. Swing AWT ka event/layout infrastructure use karta hai. `J` prefix dekhkar usually Swing class identify kar sakte ho.

## 2. Container hierarchy (text diagram)

```text
JFrame (outer window)
  └─ Content pane (container)
       ├─ JPanel (group)
       │    ├─ JButton (click)
       │    └─ JTextField (type input)
       └─ JLabel (display output)
```

`JFrame` usually top-level window hai; `JPanel` children ko group karne ke liye; `JLabel` text dikhata; `JTextField` user ko type karne deta. **Object create karna aur GUI mein add karna do independent steps hain.**

## 3. Methods table — kya badalta hai?

| Expression | Effect |
|---|---|
| `new JButton("OK")` | OK text wala button object banata |
| `new JLabel("Start")` | Label ka initial text Start |
| `label.setText("Done")` | Existing label ka text change |
| `label.getText()` | Label ka present text read |
| `field.getText()` | User ke typed text ka String |
| `field.setText("abc")` | Text field mein abc set |
| `button.addActionListener(this)` | Button events current object ko send |
| `frame.add(panel)` | Panel window mein add |
| `frame.setVisible(true)` | GUI visible |
| `frame.setSize(300,200)` | Window dimensions (pixels) |

## 4. Fields and scope: `this` kya hai?

```java
class Screen extends JFrame implements ActionListener {
    JButton b = new JButton("Go");
    JLabel l = new JLabel("Not clicked");
    Screen() {
        add(b, "North");
        add(l, "Center");
        b.addActionListener(this);
        setSize(300, 150);
        setVisible(true);
    }
    @Override public void actionPerformed(ActionEvent e) {
        l.setText("Clicked");
    }
}
```

`this` jis `Screen` object ka constructor chal raha hai, wahi reference hai. Class `ActionListener` implement karti hai isliye `this` listener ke roop mein accept hota hai. Handler ke paas same `l` field accessible hai; naye label object ki zaroorat nahi.

## 5. Common traps

- **`new JLabel()` without text**: initially blank.
- **`getText()` without `setText()`**: sirf reads, UI update nahi karta.
- **`setVisible(true)`**: user click event ka substitute nahi.
- **`new Screen()`**: constructor run kar sakta hai even without storing reference.
- **Swing thread**: production code GUI changes **Event Dispatch Thread (EDT)** par karna best practice hai (`SwingUtilities.invokeLater`). Old PYQs often omit it; exam ke intended flow ko accordingly trace karo.

## 6. Counterexample

```java
JLabel a = new JLabel("One");
JLabel b = new JLabel("Two");
a.setText("Three");
```

Final `a` ka text `Three` aur `b` ka `Two`. `setText` globally saare labels update nahi karta—**jis object par call hua, wahi change hota hai**.



## Additional self-test

**Q:** `new JLabel("A")` ke baad `setText("B")` karne par naye label object ki zaroorat hai? **Ans:** Nahi; existing label ki state mutate hui.
