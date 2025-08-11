# Creating-a-GUI-Bank-Balance-Application

import java.math.BigDecimal;
import java.math.RoundingMode;

/** Simple BankAccount model using BigDecimal for precise currency handling. */
public class BankAccount {
    private BigDecimal balance;

    public BankAccount(BigDecimal initial) {
        if (initial == null) throw new IllegalArgumentException("Initial balance cannot be null.");
        if (initial.compareTo(BigDecimal.ZERO) < 0) throw new IllegalArgumentException("Initial balance cannot be negative.");
        this.balance = initial.setScale(2, RoundingMode.HALF_UP);
    }

    public synchronized BigDecimal getBalance() {
        return balance;
    }

    public synchronized void deposit(BigDecimal amount) {
        validateAmount(amount);
        balance = balance.add(amount).setScale(2, RoundingMode.HALF_UP);
    }

    public synchronized void withdraw(BigDecimal amount) {
        validateAmount(amount);
        if (balance.compareTo(amount) < 0) throw new IllegalArgumentException("Insufficient funds.");
        balance = balance.subtract(amount).setScale(2, RoundingMode.HALF_UP);
    }

    private void validateAmount(BigDecimal amount) {
        if (amount == null) throw new IllegalArgumentException("Amount cannot be null.");
        if (amount.compareTo(BigDecimal.ZERO) <= 0) throw new IllegalArgumentException("Amount must be greater than zero.");
    }
}



import java.awt.*;
import java.awt.event.*;
import java.math.BigDecimal;
import javax.swing.*;

public class BankBalanceApp extends JFrame {

    private JTextField initialBalanceField;
    private JButton createAccountBtn;

    private JTextField amountField;
    private JButton depositBtn;
    private JButton withdrawBtn;
    private JButton showBalanceBtn;
    private JButton exitBtn;

    private JLabel balanceLabel;
    private BankAccount account; // starts null until created

    public BankBalanceApp() {
        super("Bank Balance App");
        setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
        setSize(480, 360);
        setLocationRelativeTo(null);
        setLayout(new BorderLayout(12, 12));

        add(buildHeaderPanel(), BorderLayout.NORTH);
        add(buildActionPanel(), BorderLayout.CENTER);
        add(buildStatusPanel(), BorderLayout.SOUTH);

        // Window close hook: show remaining balance before exit
        addWindowListener(new WindowAdapter() {
            @Override
            public void windowClosing(WindowEvent e) {
                handleExit();
            }
        });
    }

    private JPanel buildHeaderPanel() {
        JPanel panel = new JPanel();
        panel.setBorder(BorderFactory.createTitledBorder("Create Account"));
        panel.setLayout(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(6, 6, 6, 6);
        gbc.gridx = 0; gbc.gridy = 0; gbc.anchor = GridBagConstraints.WEST;
        panel.add(new JLabel("Initial Balance ($):"), gbc);

        initialBalanceField = new JTextField(12);
        gbc.gridx = 1; gbc.gridy = 0; gbc.fill = GridBagConstraints.HORIZONTAL; gbc.weightx = 1.0;
        panel.add(initialBalanceField, gbc);

        createAccountBtn = new JButton("Create Account");
        gbc.gridx = 2; gbc.gridy = 0; gbc.fill = GridBagConstraints.NONE; gbc.weightx = 0;
        panel.add(createAccountBtn, gbc);

        createAccountBtn.addActionListener(evt -> onCreateAccount());
        return panel;
    }

    private JPanel buildActionPanel() {
        JPanel panel = new JPanel();
        panel.setBorder(BorderFactory.createTitledBorder("Transactions"));
        panel.setLayout(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(6, 6, 6, 6);

        JLabel amountLbl = new JLabel("Amount ($):");
        amountField = new JTextField(12);
        depositBtn = new JButton("Deposit");
        withdrawBtn = new JButton("Withdraw");
        showBalanceBtn = new JButton("Show Balance");
        exitBtn = new JButton("Exit");

        // Row 0
        gbc.gridx = 0; gbc.gridy = 0; gbc.anchor = GridBagConstraints.WEST;
        panel.add(amountLbl, gbc);
        gbc.gridx = 1; gbc.gridy = 0; gbc.fill = GridBagConstraints.HORIZONTAL; gbc.weightx = 1.0;
        panel.add(amountField, gbc);

        // Row 1
        gbc.gridx = 0; gbc.gridy = 1; gbc.fill = GridBagConstraints.NONE; gbc.weightx = 0;
        panel.add(depositBtn, gbc);
        gbc.gridx = 1; gbc.gridy = 1;
        panel.add(withdrawBtn, gbc);
        gbc.gridx = 2; gbc.gridy = 1;
        panel.add(showBalanceBtn, gbc);
        gbc.gridx = 3; gbc.gridy = 1;
        panel.add(exitBtn, gbc);

        // Actions
        depositBtn.addActionListener(evt -> onDeposit());
        withdrawBtn.addActionListener(evt -> onWithdraw());
        showBalanceBtn.addActionListener(evt -> updateBalanceLabel());
        exitBtn.addActionListener(evt -> handleExit());

        return panel;
    }

    private JPanel buildStatusPanel() {
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBorder(BorderFactory.createEmptyBorder(8, 12, 12, 12));
        balanceLabel = new JLabel("Balance: $0.00");
        balanceLabel.setFont(balanceLabel.getFont().deriveFont(Font.BOLD, 16f));
        panel.add(balanceLabel, BorderLayout.WEST);
        return panel;
    }

    private void onCreateAccount() {
        try {
            BigDecimal initial = parseCurrency(initialBalanceField.getText());
            account = new BankAccount(initial);
            updateBalanceLabel();
            JOptionPane.showMessageDialog(this,
                    "Account created with balance: $" + initial.setScale(2),
                    "Success", JOptionPane.INFORMATION_MESSAGE);
        } catch (Exception ex) {
            showError(ex.getMessage());
        }
    }

    private void onDeposit() {
        if (!ensureAccount()) return;
        try {
            BigDecimal amt = parseCurrency(amountField.getText());
            account.deposit(amt);
            updateBalanceLabel();
            amountField.setText("");
        } catch (Exception ex) {
            showError(ex.getMessage());
        }
    }

    private void onWithdraw() {
        if (!ensureAccount()) return;
        try {
            BigDecimal amt = parseCurrency(amountField.getText());
            account.withdraw(amt);
            updateBalanceLabel();
            amountField.setText("");
        } catch (Exception ex) {
            showError(ex.getMessage());
        }
    }

    private void handleExit() {
        String remaining = (account == null) ? "0.00" : account.getBalance().setScale(2).toString();
        int choice = JOptionPane.showConfirmDialog(
                this,
                "Remaining balance: $" + remaining + "\n\nExit the program?",
                "Confirm Exit",
                JOptionPane.OK_CANCEL_OPTION,
                JOptionPane.INFORMATION_MESSAGE
        );
        if (choice == JOptionPane.OK_OPTION) {
            dispose();
            System.exit(0);
        }
    }

    private boolean ensureAccount() {
        if (account == null) {
            showError("Please create an account first by entering an initial balance.");
            return false;
        }
        return true;
    }

    private void updateBalanceLabel() {
        String text = (account == null) ? "Balance: $0.00"
                : "Balance: $" + account.getBalance().setScale(2);
        balanceLabel.setText(text);
    }

    private BigDecimal parseCurrency(String raw) {
        if (raw == null || raw.trim().isEmpty()) throw new IllegalArgumentException("Enter an amount.");
        String clean = raw.replace(",", "").replace("$", "").trim();
        BigDecimal val = new BigDecimal(clean);
        if (val.scale() > 2) {
            val = val.setScale(2, java.math.RoundingMode.HALF_UP);
        }
        if (val.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative.");
        }
        return val;
    }

    // ✅ Put helper methods like this at class level (NOT inside main or lambdas)
    private void showError(String msg) {
        JOptionPane.showMessageDialog(this, msg, "Error", JOptionPane.ERROR_MESSAGE);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            try {
                UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
            } catch (Exception ignored) {}
            new BankBalanceApp().setVisible(true);
        });
    }
}


<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 11 25 AM" src="https://github.com/user-attachments/assets/f43c872c-a3f9-4ff2-81d8-7d4421be06b8" />
<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 11 35 AM" src="https://github.com/user-attachments/assets/b133a445-a6fe-4a24-9725-c942a09028b1" />
<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 11 59 AM" src="https://github.com/user-attachments/assets/287fb58c-d957-482a-a558-acfa999f3e05" />
<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 12 06 AM" src="https://github.com/user-attachments/assets/e7649e90-b58e-471f-811a-ac10d46a0960" />
<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 12 13 AM" src="https://github.com/user-attachments/assets/78fcf029-f055-4aa5-8f53-bc100979c801" />
<img width="1710" height="992" alt="Screenshot 2025-08-11 at 12 54 22 AM" src="https://github.com/user-attachments/assets/0d813abc-57a2-4ce5-916e-a3fe0c121a94" />
<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 11 44 AM" src="https://github.com/user-attachments/assets/62c41034-11ec-4647-89a3-3a2e495949ed" />
<img width="1400" height="992" alt="Screenshot 2025-08-11 at 1 11 51 AM" src="https://github.com/user-attachments/assets/8b9c66a8-7c1e-486b-8ae4-9038e2882d62" />
