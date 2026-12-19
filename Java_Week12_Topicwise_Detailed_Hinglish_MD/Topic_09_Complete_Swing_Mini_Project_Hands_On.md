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
