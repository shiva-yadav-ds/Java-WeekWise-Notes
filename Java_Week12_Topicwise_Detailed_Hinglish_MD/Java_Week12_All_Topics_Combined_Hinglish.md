# Java Week 12 — Event-Driven Programming and Swing: Topic-wise Master Notes

> **Roman Hinglish, text-only, beginner-first.** Based on `Java_week_12_QP.pdf` (28 pages; 17 indexed PYQs). Code and answer options in English. No screenshot/image links.

## Read in this order

| # | Topic | Source questions |
|---|---|---|
| 01 | [Topic 01 — GUI and Event-Driven Programming: Bilkul Zero Se](Topic_01_Event_Driven_Programming_GUI_From_Zero.md) | Theory-first |
| 02 | [Topic 02 — Swing Toolkit: JFrame, JPanel, JButton, JLabel, JTextField](Topic_02_Swing_Toolkit_Containers_Components.md) | Theory-first |
| 03 | [Topic 03 — Swing Layouts: BorderLayout, FlowLayout, Panels and Forms](Topic_03_Swing_Layouts_BorderLayout_FlowLayout_Panels.md) | Q03, Q07, Q10, Q16 |
| 04 | [Topic 04 — ActionListener, ActionEvent and Callback: Step-by-Step](Topic_04_ActionListener_ActionEvent_Registration.md) | Q12, Q14 |
| 05 | [Topic 05 — `getSource()` vs `getActionCommand()`: Complete Mastery](Topic_05_getSource_vs_getActionCommand_Deep_Comparison.md) | Q01, Q04, Q05, Q08, Q09, Q11 |
| 06 | [Topic 06 — JCheckBox and Toggle Buttons: State-Based Events](Topic_06_Checkbox_ToggleButtons_State_Change.md) | Q02, Q06, Q13, Q17 |
| 07 | [Topic 07 — JTextField, JTextArea, JLabel and Form Submission](Topic_07_TextFields_Forms_Input_Output.md) | Q15 |
| 08 | [Topic 08 — GUI Mistakes, Event Dispatch Thread and New-PYQ Strategy](Topic_08_Swing_Error_Patterns_EDT_Exam_Approach.md) | Theory-first |
| 09 | [Topic 09 — Complete Swing Mini Project: Form + Buttons + State (Hands-On)](Topic_09_Complete_Swing_Mini_Project_Hands_On.md) | Theory-first |
| 10 | [Topic 10 — Unseen Questions, Solving Patterns and Final Revision](Topic_10_Unseen_Practice_Exam_Revision.md) | Theory-first |

## Study method

1. Theory ko pehle samjho; original answer dekhne se pehle code aur state trace karo.
2. `// CODE SEGMENT` blank ke liye har option ka return type/check manually evaluate karo.
3. Ek complete PYQ solve karne ke baad related question ko **without answer** solve karo.
4. Counterexample run karne ki koshish karo. GUI run karne ke liye desktop/display environment chahiye.

**Very important:** PYQ 16 mein source-marked answer aur visible target GUI + panel-membership comments conflict karte hain; see Source Audit. All source answer keys are preserved for comparison.


---



---

<!-- Topic_01_Event_Driven_Programming_GUI_From_Zero.md -->

# Topic 01 — GUI and Event-Driven Programming: Bilkul Zero Se

> **Learning goal:** GUI kaise banta hai, event kya hai, event listener ko kaise pata chalta hai ki click hua, aur normal sequential Java code se iski thinking kaise alag hai.

## 1. Sabse pehle: GUI ki zaroorat kyun?

Ab tak tumne `System.out.println()` se output aur `Scanner` se input liya hoga. Ye **console-based program** hai. Usmein user ko commands type karne padte hain. GUI (*Graphical User Interface*) mein user **window, button, text field, checkbox, label** ke through program ke saath interact karta hai. Example: login screen, calculator, booking form, traffic-light simulator.

GUI ke do important parts: **appearance (kya dikh raha hai)** aur **behaviour (click ke baad kya hota hai)**. Ye dono alag design karte hain. Window achhi ban sakti hai lekin button click par kuch na ho agar listener nahi lagaya.

## 2. Sequential vs event-driven program

```java
System.out.println("Step 1");
System.out.println("Step 2");
```

Upar execution fixed order mein hota hai. GUI mein screen banne ke baad Java event dispatch system user ke clicks ka response deta hai. **User decide karta hai next event kab aayega.** Isliye `actionPerformed` ke andar kya hoga ye click par dependent hai, constructor ke code order par nahi.

```text
Program starts
    |
Create JFrame / buttons / labels
    |
Register listener
    |
Display GUI
    |
User clicks button -> ActionEvent generated
    |
Listener's actionPerformed(event) called
    |
Update label / button / other component
```

## 3. Important vocabulary

| Word | Meaning | Example |
|---|---|---|
| Component | Screen par reusable UI object | `JButton`, `JLabel` |
| Container | Dusre components hold karta hai | `JPanel`, `JFrame` |
| Event | Kisi action ki information | Button clicked |
| Source | Jis object ne event generate kiya | `b1` button |
| Listener | Event receive karne wala handler | `ActionListener` |
| Callback | Framework tumhara method baad mein invoke kare | `actionPerformed` |
| State | Current value of UI / program | Label text, checkbox checked |
| Layout | Components ka arrangement | `BorderLayout` |

## 4. Mini working example: pehle samjho, phir execute karo

```java
import javax.swing.*;
import java.awt.event.*;

public class HelloGUI {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("My First GUI");
            JButton button = new JButton("Click");
            JLabel label = new JLabel("Ready");
            JPanel panel = new JPanel();
            panel.add(button);
            panel.add(label);
            button.addActionListener(e -> label.setText("Clicked!"));
            frame.setContentPane(panel);
            frame.setSize(320, 150);
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setVisible(true);
        });
    }
}
```

### Har important line ka meaning

1. `new JFrame` ek top-level window banata hai; abhi user ko automatically visible nahi hota.
2. `new JButton("Click")` button object banata hai; `"Click"` us button par visible text hai.
3. `new JLabel("Ready")` output dikhane wala label object banata hai.
4. `panel.add(button)` component ko container mein attach karta hai.
5. `button.addActionListener(...)` reaction register karta hai. **Ye line nahi hogi toh button click se label update nahi hoga.**
6. `e -> label.setText(...)` listener callback hai: click hone par text replace karega.
7. `setVisible(true)` window show karta hai.

## 5. Event-driven programming ke 5 guaranteed questions

- **Event kab run hota hai?** Button click / checkbox action jaise event ke baad.
- **Constructor aur handler ka order?** Constructor pehle execute hota hai; handler later, event par.
- **Listener sirf implement kiya, register nahi kiya?** Click se callback automatically register nahi hota.
- **Label update vs button text change?** `label.setText` label ko badalta hai; `button.setText` button ko.
- **Ek handler multiple buttons ko manage kar sakta hai?** Haan, source ya action command identify karke.

## 6. Counterexample: Listener lagana bhool gaye

```java
JButton b = new JButton("Go");
JLabel l = new JLabel("Waiting");
// b.addActionListener(...) missing
```

Button click visual interaction ho sakta hai, lekin `l` ab bhi `Waiting` rahega. **Sirf `implements ActionListener` likhne se connection nahi banta.**

## 7. Quick practice

**Q:** GUI mein `JButton b = new JButton("Save")` ke baad `b.setText("Submit")` chalaya. Kya button press hone par automatically save hoga? **Ans:** Nahi. `setText` sirf button ka label update karta hai; event response alag register karna hota hai.



## Additional self-test

**Q1:** Swing ka event handler constructor se pehle run hota hai? **Ans:** Nahi. Usually constructor first creates UI, handler later triggered by event.

**Q2:** `new JButton("Send")` aur `button.addActionListener(this)` same kaam? **Ans:** Nahi; creation vs registration.


---

<!-- Topic_02_Swing_Toolkit_Containers_Components.md -->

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


---

<!-- Topic_03_Swing_Layouts_BorderLayout_FlowLayout_Panels.md -->

# Topic 03 — Swing Layouts: BorderLayout, FlowLayout, Panels and Forms

> **Learning goal:** Image dekhe bina code se UI structure imagine kar paana; `North`, `South`, `Center` ka role samajhna.

## 1. Layout kyun hota hai?

Window ke andar components manually x/y coordinates par rakhna possible hai, lekin resize par break ho sakta hai. **LayoutManager** placement control karta hai. `JFrame` content pane generally `BorderLayout` use karta hai; `JPanel` default `FlowLayout` use karta hai.

## 2. BorderLayout ka mental picture

```text
+-------------------------+
|          NORTH          |
+-----+-------------+-----+
|WEST |   CENTER    | EAST|
+-----+-------------+-----+
|          SOUTH          |
+-------------------------+
```

Code: `add(panel1, "North")`, `add(panel2, "South")`, `add(panel3, "Center")`. `BorderLayout.NORTH` jaise constants more reliable hain compared with raw strings. Outer JFrame ke region mein panel rakho, phir panel ke andar components FlowLayout ke according aa sakte hain.

## 3. Panel = container; label = component

```java
JPanel top = new JPanel();
JLabel name = new JLabel("Name:");
JTextField input = new JTextField(15);
top.add(name);
top.add(input);
add(top, BorderLayout.NORTH);
```

`top` north mein; label aur text field `top` ke andar. `new JTextField(15)` mein 15 **columns**, 15 entered characters ki hard limit nahi.

## 4. Visual-to-code question ka 4-step approach

1. Image mein component order identify karo: top label? input? bottom button?
2. Source se determine karo **kaunsa object kis panel mein add hua**.
3. Options mein `add(panel, "North" / "Center" / "South")` compare karo.
4. Remember `CENTER` available space fill karta; `NORTH/SOUTH` typically preferred height lete hain.

**Important exception:** `FlowLayout` panel ke andar insertion order important hai. `BorderLayout` container ke andar **region label** important hai; sirf add order se North/Center decide nahi hota.

## 5. Four placement patterns

| Target | Common code |
|---|---|
| Label near top | `add(labelPanel, BorderLayout.NORTH)` |
| Form in middle | `add(formPanel, BorderLayout.CENTER)` |
| Buttons at bottom | `add(buttonPanel, BorderLayout.SOUTH)` |
| Center area blank | No central panel |

## 6. Counterexample

```java
add(buttonPanel, BorderLayout.NORTH);
add(inputPanel, BorderLayout.SOUTH);
```

Agar screenshot mein input top aur button bottom dikhaya hai, ye placement ulta ho gaya. Component names `buttonPanel`/`inputPanel` output define nahi karte—`add(..., position)` karta hai.

## 7. Extra properties jo questions mein zaroori hain

- Same BorderLayout region mein add kiye naye component se previous component effectively replace/obscure ho sakta hai; five region ko exclusive slots samjho.
- `add(panel1, "North")` is not same as `panel1.add(component)`; **pehla window region select karta hai, dusra panel membership**.
- AWT `Frame` vs Swing `JFrame` and Swing `JPanel` ko mix mat karo.



---

## Original PYQ 03 — 2023 Apr30 ET — S05 Q15 — MCQ

**Source PDF page(s):** 5–6  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

Which `CODE BLOCK` places the Name/TextField/Check Status row at top, radio buttons in middle, and status label at bottom as in target GUI?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
public class GUITest extends JFrame {
    JPanel fPanel, sPanel, tPanel;
    JLabel name, status;
    JRadioButton aadhar, pan;
    JTextField input;
    JButton button;
    public GUITest() {
        name = new JLabel("Enter Name");
        input = new JTextField(10);
        button = new JButton("Check Status");
        fPanel = new JPanel();
        // name, input and button are added to fPanel
        aadhar = new JRadioButton("AADHAR");
        pan = new JRadioButton("PAN");
        sPanel = new JPanel();
        // aadhar and pan are added to sPanel
        status = new JLabel("See status here:");
        tPanel = new JPanel();
        // status is added to tPanel
        setVisible(true);
        // CODE BLOCK
    }
    public static void main(String[] args) { new GUITest(); }
}
```

### 3. Original options

**A**
```java
add(tPanel,"Center"); add(fPanel,"North"); add(sPanel,"South");
```
**B**
```java
add(tPanel,"South"); add(sPanel,"Center"); add(fPanel,"North");
```
**C**
```java
add(sPanel,"Center"); add(tPanel,"East"); add(fPanel,"West");
```
**D**
```java
add(sPanel,"Center"); add(tPanel,"West"); add(fPanel,"East");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Target upper row has Name/Input/Button → `fPanel` North.
2. AADHAR/PAN middle → `sPanel` Center.
3. "See status here" bottom → `tPanel` South.
4. In B all three exact positions match. Add statements ka order irrelevant hai as long as region correct.

### 6. Baaki options kyun galat?

A: status Center and radio buttons South—wrong. C: East/West target placement mismatch. D: radio North and name Center—wrong.

### 7. Counterexample — code change hua toh kya?

Agar target radio buttons bottom chahiye, `add(sPanel,"South")` option become relevant; target screenshot read kiye bina memorise mat karo.

### Source caution

Source code contains explicit placeholder comments for `JPanel` construction and `add` operations; complete GUI demonstration ke liye un lines ka implementation zaroori hai.

### 8. Final answer (explanation ke baad)

**Source-marked answer: B**.


---

## Original PYQ 07 — 2024 Sep01 ET — S19 Q19 — MCQ

**Source PDF page(s):** 12–13  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

Which CODE BLOCK puts the Phone no. input near top, OTP input centrally, and Login button at bottom?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.*;
public class GUITest extends JFrame {
    JPanel pnlLbl, pnlTxt, pnlBtn;
    JLabel lblId, lblPwd;
    JTextField txtId, txtPwd;
    JButton btn;
    public GUITest() {
        lblId = new JLabel("Phone no:");
        lblPwd = new JLabel("OTP:");
        txtId = new JTextField(10);
        txtPwd = new JTextField(10);
        btn = new JButton("Login");
        pnlLbl = new JPanel();
        // add lblId and txtId to pnlLbl
        pnlTxt = new JPanel();
        // add lblPwd and txtPwd to pnlTxt
        pnlBtn = new JPanel();
        // add btn to pnlBtn
        // CODE BLOCK
        setVisible(true);
        setSize(300, 200);
    }
    public static void main(String[] args) { new GUITest(); }
}
```

### 3. Original options

**A**
```java
add(pnlLbl, "Center"); add(pnlTxt, "North"); add(pnlBtn, "South");
```
**B**
```java
add(pnlLbl, "North"); add(pnlTxt, "South"); add(pnlBtn, "Center");
```
**C**
```java
add(pnlLbl, "North"); add(pnlTxt, "Center"); add(pnlBtn, "South");
```
**D**
```java
add(pnlLbl, "South"); add(pnlTxt, "Center"); add(pnlBtn, "North");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. `pnlLbl` holds Phone no./input—target top row → North.
2. `pnlTxt` holds OTP/input—target next central area → Center.
3. `pnlBtn` holds Login button—target bottom → South.
4. C exactly matches. Added component names se nahi, **target placement** se derive kiya.

### 6. Baaki options kyun galat?

A moves OTP top and phone middle; B puts login in Center; D moves Login North and phone South.

### 7. Counterexample — code change hua toh kya?

If screenshot instead showed Login top, phone bottom, OTP middle, D would become the layout mapping. Context matters.

### Source caution

Source contains placeholders for component-to-panel addition; those comments are preserved.

### 8. Final answer (explanation ke baad)

**Source-marked answer: C**.


---

## Original PYQ 10 — 2025 Apr13 ET — S20 Q17 — MCQ

**Source PDF page(s):** 17–18  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

Which CODE BLOCK makes feedback form have Name row top, Feedback textarea in middle, Submit bottom?

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.*;
public class FeedbackForm extends JFrame {
    JPanel pnlName, pnlFeedback, pnlSubmit;
    JLabel lblName, lblFeedback;
    JTextField txtName;
    JTextArea txtFeedback;
    JButton btnSubmit;
    public FeedbackForm() {
        lblName = new JLabel("Name:");
        lblFeedback = new JLabel("Feedback:");
        txtName = new JTextField(15);
        txtFeedback = new JTextArea(5,20);
        btnSubmit = new JButton("Submit");
        pnlName = new JPanel();
        // add lblName and txtName to pnlName
        pnlFeedback = new JPanel();
        // add lblFeedback and txtFeedback to pnlFeedback
        pnlSubmit = new JPanel();
        // add btnSubmit to pnlSubmit
        // CODE BLOCK
        setVisible(true);
        setSize(400,300);
    }
    public static void main(String[] args) { new FeedbackForm(); }
}
```

### 3. Original options

**A**
```java
add(pnlName,"Center"); add(pnlFeedback,"North"); add(pnlSubmit,"South");
```
**B**
```java
add(pnlName,"South"); add(pnlFeedback,"Center"); add(pnlSubmit,"North");
```
**C**
```java
add(pnlName,"North"); add(pnlFeedback,"Center"); add(pnlSubmit,"South");
```
**D**
```java
add(pnlName,"South"); add(pnlFeedback,"Center"); add(pnlSubmit,"North");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. Screenshot shows name at top → pnlName NORTH.
2. Feedback multi-line middle → pnlFeedback CENTER.
3. Submit at bottom → pnlSubmit SOUTH.
4. Correct layout is option C, not based on order of add calls but specific region arguments.

### 6. Baaki options kyun galat?

A swaps Name/Feedback positions. B places Submit top, Name bottom. D places Submit CENTER and Feedback SOUTH.

### 7. Counterexample — code change hua toh kya?

If target has feedback bottom and Submit middle, D would be applicable; visual mapping not fixed by component class.

### 8. Final answer (explanation ke baad)

**Source-marked answer: C**.


---

## Original PYQ 16 — 2026 May06 ET — S29 Q20 — MCQ

**Source PDF page(s):** 25–26  |  **Question type:** MCQ

### 1. Original question — kya poochha hai?

Fill CODE BLOCK to create a ticket booking GUI with To row at top, From row in middle, Book Ticket button at bottom.

### 2. Given Java code (typed from source)

```java
import javax.swing.*;
import java.awt.*;
public class GUITest extends JFrame {
    JPanel pnlLbl, pnlTxt, pnlBtn;
    JLabel lblFrom, lblTo;
    JTextField txtFrom, txtTo;
    JButton btn;
    public GUITest() {
        lblFrom = new JLabel("From:");
        lblTo = new JLabel("To:");
        txtFrom = new JTextField(10);
        txtTo = new JTextField(10);
        btn = new JButton("Book Ticket");
        pnlLbl = new JPanel();
        // add lblFrom and txtFrom to pnlLbl
        pnlTxt = new JPanel();
        // add lblTo and txtTo to pnlTxt
        pnlBtn = new JPanel();
        // add btn to pnlBtn
        // CODE BLOCK
        setVisible(true); setSize(300,200);
    }
    public static void main(String[] args) { new GUITest(); }
}
```

### 3. Original options

**A**
```java
add(pnlLbl,"Center"); add(pnlTxt,"North"); add(pnlBtn,"South");
```
**B**
```java
add(pnlLbl,"North"); add(pnlTxt,"South"); add(pnlBtn,"Center");
```
**C**
```java
add(pnlLbl,"North"); add(pnlTxt,"Center"); add(pnlBtn,"South");
```
**D**
```java
add(pnlLbl,"South"); add(pnlTxt,"Center"); add(pnlBtn,"North");
```

### 4. Question ka actual goal samjho

Yahan sirf Java syntax identify nahi karna hai. **Given UI state** aur **required UI state** compare karna hai: kaunsa event trigger hoga, uska source/command kya hoga, aur kaunsa component mutate hoga. Code mein agar `// CODE SEGMENT`/placeholder hai toh wo question ka blank hai, actual method body nahi.

### 5. Line-by-line solution / execution trace

1. **Source code** ke mutabik `pnlLbl` mein **From** row hai; `pnlTxt` mein **To** row.
2. Source-marked option C: `pnlLbl` North, `pnlTxt` Center, `pnlBtn` South.
3. Iska actual order **From (top), To (middle), Book Ticket (bottom)** hoga, jabki supplied target GUI picture mein **To (top), From (middle)** hai.
4. **Ye original PDF mein contradiction hai.** Source answer C mark hai, isliye source-key answer C record karo; lekin target picture se match karne ke liye `pnlTxt` North, `pnlLbl` Center, `pnlBtn` South chahiye, jo provided options mein nahi.
5. Ye case exam mein source mistake spot karne ka important example hai: code read karke visual aur key ko blindly assume mat karo.

### 6. Baaki options kyun galat?

A: `pnlLbl` Center and `pnlTxt` North, `pnlBtn` South → actual target **To top, From middle, button bottom** match karta hai! Therefore screenshot ke basis par **option A** correct, not source-marked C. B/D panel positions mismatch. **Source key C contradicts screenshot and comments**. Do not silently replace original answer.

### 7. Counterexample — code change hua toh kya?

If target bottom mein From row and center mein Book Ticket, B would correspond. Always read required screen layout.

### Source caution

**Verified source-key conflict:** PDF page 25–26 marks C, but `pnlLbl` contains From and `pnlTxt` contains To; GUI screenshot needs To above From, so option A matches visually. Notes preserve **both** interpretations.

### 8. Final answer (explanation ke baad)

**Source-marked answer: C** — *see source-key contradiction above*.

## Layout revision table

| PYQ | Top panel | Middle panel | Bottom panel | Source answer |
|---|---|---|---|---|
| 03 | fPanel | sPanel | tPanel | B |
| 07 | pnlLbl (Phone) | pnlTxt (OTP) | pnlBtn (Login) | C |
| 10 | pnlName | pnlFeedback | pnlSubmit | C |
| 16 | source: pnlLbl (From) | source: pnlTxt (To) | pnlBtn | Source C; visually A (conflict) |

**Remember:** Source Q16 mein visual/code contradiction hai; audit padho.


---

<!-- Topic_04_ActionListener_ActionEvent_Registration.md -->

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


---

<!-- Topic_05_getSource_vs_getActionCommand_Deep_Comparison.md -->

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


---

<!-- Topic_06_Checkbox_ToggleButtons_State_Change.md -->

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


---

<!-- Topic_07_TextFields_Forms_Input_Output.md -->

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


---

<!-- Topic_08_Swing_Error_Patterns_EDT_Exam_Approach.md -->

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


---

<!-- Topic_09_Complete_Swing_Mini_Project_Hands_On.md -->

# Topic 09 — Complete Swing Mini Project: Form + Buttons + State (Hands-On)

> **Goal:** Is chapter ko padhne ke baad tum ek working Swing application khud bana sakte ho. Ye additional practical teaching hai, original PDF ka PYQ nahi.

## 1. Our mini app ka behaviour

Ek window banao jahan student apna name type kare. `Show` button click karne par label `Hello, <name>` show ho. `Clear` click par field aur label reset ho. Aur `Enable/Disable` checkbox se Show button enable/disable ho.

## 2. Complete runnable Java code

Save as `StudentForm.java` (file name must match public class):

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class StudentForm extends JFrame implements ActionListener {
    private final JTextField name = new JTextField(14);
    private final JButton show = new JButton("Show");
    private final JButton clear = new JButton("Clear");
    private final JLabel result = new JLabel("Enter name and click Show");
    private final JCheckBox enabled = new JCheckBox("Enable Show", true);

    public StudentForm() {
        super("Student Form");
        JPanel top = new JPanel();
        top.add(new JLabel("Name:"));
        top.add(name);
        JPanel middle = new JPanel();
        middle.add(enabled);
        middle.add(result);
        JPanel bottom = new JPanel();
        bottom.add(show);
        bottom.add(clear);

        add(top, BorderLayout.NORTH);
        add(middle, BorderLayout.CENTER);
        add(bottom, BorderLayout.SOUTH);

        show.setActionCommand("SHOW");
        clear.setActionCommand("CLEAR");
        show.addActionListener(this);
        clear.addActionListener(this);
        enabled.addActionListener(this);

        setSize(410, 190);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == enabled) {
            show.setEnabled(enabled.isSelected());
        } else if ("SHOW".equals(e.getActionCommand())) {
            result.setText("Hello, " + name.getText().trim());
        } else if ("CLEAR".equals(e.getActionCommand())) {
            name.setText("");
            result.setText("Enter name and click Show");
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(StudentForm::new);
    }
}
```

## 3. Dry run

| User action | Relevant event data | Changed state |
|---|---|---|
| Type `Ravi` | no action listener yet | `name.getText()` becomes `Ravi` |
| Click Show | command SHOW | label = `Hello, Ravi` |
| Uncheck Enable Show | source enabled | `show.setEnabled(false)` |
| Click disabled Show | normally no action generated | label remains unchanged |
| Re-check and click Clear | command CLEAR | name empty, label reset |

## 4. How different Week 12 concepts connect

- **GUI creation:** JFrame and JPanel; Topic 01–02.
- **Layout:** top/middle/bottom BorderLayout; Topic 03.
- **Interface implementation and callback:** `implements ActionListener`, Topic 04.
- **String vs object comparisons:** `e.getSource()` and `e.getActionCommand()`, Topic 05.
- **Checkbox state:** `enabled.isSelected()`, Topic 06.
- **Input echo:** `name.getText()` and `result.setText()`, Topic 07.
- **EDT:** `SwingUtilities.invokeLater`, Topic 08.

## 5. Practice variations

1. Replace `show.setActionCommand("SHOW")` with `"PRINT"`, but keep handler `"SHOW"`: Show click won't update result. Fix: update handler too.
2. Remove `show.addActionListener(this)` completely: no Show reaction.
3. Replace `name.getText().trim()` with `name.getText()`: leading/trailing spaces preserved.
4. Change `add(top, BorderLayout.NORTH)` to SOUTH: name row moves to bottom; avoid colliding with bottom panel.
5. When user types only spaces, result `Hello, ` appears—add validation for blank inputs if building real app.



## Link to real questions

Q12/Q14 compare listener registration; Q15 shows echo of user text; Q03/Q07/Q10 are layout examples.


---

<!-- Topic_10_Unseen_Practice_Exam_Revision.md -->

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


# Week 12 — PYQ answer key and concept connections

| PDF Q | Source | Topic | Source-marked answer |
|---|---|---|---|
| Q01 | 2022 Aug07 ET — S01 Q18 — MSQ | Topic 05 | **A, C** |
| Q02 | 2022 Dec11 ET — S02 Q8 — MCQ | Topic 06 | **A** |
| Q03 | 2023 Apr30 ET — S05 Q15 — MCQ | Topic 03 | **B** |
| Q04 | 2023 Dec24 ET — S07 Q19 — MSQ | Topic 05 | **A, C** |
| Q05 | 2024 Apr28 ET — S11 Q22 — MSQ | Topic 05 | **A, B** |
| Q06 | 2024 Apr28 ET — S11 Q24 — MCQ | Topic 06 | **A** |
| Q07 | 2024 Sep01 ET — S19 Q19 — MCQ | Topic 03 | **C** |
| Q08 | 2024 Sep01 ET — S19 Q23 — MSQ | Topic 05 | **A, C** |
| Q09 | 2024 Dec22 ET — S14 Q23 — MSQ | Topic 05 | **A, B** |
| Q10 | 2025 Apr13 ET — S20 Q17 — MCQ | Topic 03 | **C** |
| Q11 | 2025 Apr13 ET — S20 Q24 — MSQ | Topic 05 | **A, C** |
| Q12 | 2025 Aug31 ET — S21 Q20 — MCQ | Topic 04 | **B** |
| Q13 | 2025 Aug31 ET — S21 Q24 — MSQ | Topic 06 | **A, C** |
| Q14 | 2025 Dec18 ET — S33 Q6 — MCQ | Topic 04 | **A** |
| Q15 | 2025 Dec18 ET — S33 Q7 — MSQ | Topic 07 | **A, D** |
| Q16 | 2026 May06 ET — S29 Q20 — MCQ | Topic 03 | **C** (conflict: visually A) |
| Q17 | 2026 Sep13 ET — S30 Q19 — MCQ | Topic 06 | **A** |

## Connect repeated questions

- **Source vs command:** Q01, Q04, Q05, Q08, Q09, Q11.
- **Layout mapping:** Q03, Q07, Q10, Q16.
- **Two-state toggles:** Q06 and Q17 (command toggling), Q13 (label text toggling).
- **Registration vs callback:** Q12 (no listener), Q14 (registered listener).
- **Input echo:** Q15.
- **Checkbox state:** Q02.

See `SOURCE_AUDIT.md` before relying on Q16's source key.


# Source Audit — Week 12 PDF

## What was inspected

Original uploaded file `Java_week_12_QP.pdf`, 28 PDF pages; 17 numbered PYQs. Each question includes original code, options (sometimes continued on next page), source answer, and often GUI screenshots. All question content in the notes is **text-only reconstruction**; illustrations are described in words. The source PDF remains the authority for exact formatting.

## Important transparency

- The typed questions preserve source code structure and complete option choices. Some whitespace, brace styling, and source comments have been normalized to readable Markdown. Where source intentionally uses `// CODE BLOCK` or `// ... created` placeholders, they stay identified as placeholders, not runnable code.
- Several source files lack complete component setup (e.g., panel `add` steps represented by comments). For running independently, add the setup, imports and separate public class files as required; don't assume a question fragment is a ready project.
- Source Q16 **material mismatch**: PDF page 25 says `pnlLbl` contains From and `pnlTxt` contains To, while target picture shows To above From. Option C is source-marked, but code would put From at top. **Option A matches visual**, so source answer and visual requirements conflict. Notes explicitly preserve both interpretations and do not silently invent a correction.
- Source Q02 answer A can produce overwriting if checkbox remains selected and button clicked again. It is valid for the depicted interactions but a robust handler should differentiate event sources.
- GUI screenshots replaced with text descriptions so Markdown does not depend on image rendering.
- Java Swing source questions are desktop GUI programs: do not expect runnable GUI on a headless server.

## Page-to-question map

- Q01: PDF p. 1–2 — 2022 Aug07 ET — S01 Q18 — MSQ; key **A, C**.
- Q02: PDF p. 3–4 — 2022 Dec11 ET — S02 Q8 — MCQ; key **A**.
- Q03: PDF p. 5–6 — 2023 Apr30 ET — S05 Q15 — MCQ; key **B**.
- Q04: PDF p. 7–8 — 2023 Dec24 ET — S07 Q19 — MSQ; key **A, C**.
- Q05: PDF p. 9–10 — 2024 Apr28 ET — S11 Q22 — MSQ; key **A, B**.
- Q06: PDF p. 10–11 — 2024 Apr28 ET — S11 Q24 — MCQ; key **A**.
- Q07: PDF p. 12–13 — 2024 Sep01 ET — S19 Q19 — MCQ; key **C**.
- Q08: PDF p. 13–14 — 2024 Sep01 ET — S19 Q23 — MSQ; key **A, C**.
- Q09: PDF p. 15–16 — 2024 Dec22 ET — S14 Q23 — MSQ; key **A, B**.
- Q10: PDF p. 17–18 — 2025 Apr13 ET — S20 Q17 — MCQ; key **C**.
- Q11: PDF p. 19–20 — 2025 Apr13 ET — S20 Q24 — MSQ; key **A, C**.
- Q12: PDF p. 21 — 2025 Aug31 ET — S21 Q20 — MCQ; key **B**.
- Q13: PDF p. 22 — 2025 Aug31 ET — S21 Q24 — MSQ; key **A, C**.
- Q14: PDF p. 23 — 2025 Dec18 ET — S33 Q6 — MCQ; key **A**.
- Q15: PDF p. 24 — 2025 Dec18 ET — S33 Q7 — MSQ; key **A, D**.
- Q16: PDF p. 25–26 — 2026 May06 ET — S29 Q20 — MCQ; key **C**.
- Q17: PDF p. 27–28 — 2026 Sep13 ET — S30 Q19 — MCQ; key **A**.
