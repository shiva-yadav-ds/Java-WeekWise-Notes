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
