# Topic 10 — Unseen Questions, Solving Patterns and Final Revision

> **New practice (not from PDF):** Har question par pehle output/compile behaviour khud predict karo. Then explanation check karo.

## Question 1 — Listener present or missing?

```java
JButton b = new JButton("Click");
JLabel l = new JLabel("A");
b.addActionListener(e -> l.setText("B"));
```

After click, label? **Answer: B.** Listener registered hai; handler setText changes same label.

## Question 2 — No listener

Same code, but `b.addActionListener(...)` remove karo. After click? **Answer: A**, because no handler registered. Source Q12 vs Q14 connect.

## Question 3 — Command vs visible text

```java
JButton b = new JButton("Save");
b.setActionCommand("STORE");
b.addActionListener(e -> System.out.println(e.getActionCommand()));
```

Click output? **`STORE`**, not Save. `setActionCommand` overrides identifying string.

## Question 4 — Object vs String

```java
if (e.getSource().equals("STORE")) label.setText("Saved");
```

Will it work for JButton source? **No**. `getSource()` returns JButton Object, not `"STORE"` String.

## Question 5 — Two buttons, same visible text

```java
JButton a = new JButton("OK");
JButton b = new JButton("OK");
```

How identify which was clicked? **`e.getSource() == a` or `== b`**. Command may be identical.

## Question 6 — Label toggle

```java
String s = label.getText();
label.setText(s.equals("ON") ? "OFF" : "ON");
```

Initial ON, after three clicks? **OFF** (ON→OFF→ON→OFF).

## Question 7 — Text field vs Label

```java
field.setText("Java");
label.setText(field.getText());
```

Visible label? **Java**. `getText()` String returns current content; `setText` updates label.

## Question 8 — `setText` on wrong component

```java
button.setText("Clicked");
```

Does JLabel change? **No**, it modifies button label only.

## Question 9 — BorderLayout mapping

Want submit button at bottom. Place it using **`add(buttonPanel, BorderLayout.SOUTH)`**.

## Question 10 — JButton vs JToggleButton

Does regular JButton `.isSelected()` automatically alternate true/false after clicks? **No**. Use JToggleButton for selection state or explicitly implement state-changing command.

## Question 11 — Event interface

`implements ActionListener` but `public void actionPerformed()` without ActionEvent argument. Will concrete class compile? **No** (does not implement required signature `actionPerformed(ActionEvent)`).

## Question 12 — GUI threading

Why `SwingUtilities.invokeLater`? It schedules GUI creation/update on **Event Dispatch Thread**. Don't confuse EDT with additional click registration.

## 8-step final checklist

1. Source question says *MCQ* or *MSQ*?
2. Which objects are constructed, and in which container?
3. Which components are registered with listeners?
4. Event source type vs action-command type?
5. Any explicit `setActionCommand`?
6. Which exact component's `setText`/`setBackground` changes state?
7. In layout PYQ, identify North/Center/South **for each component**.
8. Counterexample: what would happen if one line changed?

## One important source contradiction

PYQ 16 source key C vs GUI target: [Source Audit](SOURCE_AUDIT.md). Distinguish **published answer** from **what code logically does**.



## All 17 original PYQs

Each relevant chapter has complete typed question/code/options. Use [Answer Key](01_PYQ_Answer_Key_and_Connections.md) for quick recall only after studying theory and worked solutions.
