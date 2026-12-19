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
