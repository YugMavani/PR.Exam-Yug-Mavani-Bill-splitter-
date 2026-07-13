# 🧾 Bill Splitter App

A simple Python console program that splits a restaurant bill (including tip) equally among a group of people.

---

## 🎯 Objective

The objective of this program is to help a group of people quickly calculate how much each person owes after adding a tip to the total bill amount — removing the need for manual, error-prone mental math when splitting bills.

---

## 📋 Problem Statement

When a group of people eat out together, they often need to:
1. Add a tip on top of the original bill amount.
2. Split the final (bill + tip) amount equally among everyone at the table.

Doing this manually can be slow and mistake-prone, especially with larger groups or awkward tip percentages. This program automates the process — the user enters the bill amount, number of people, and tip percentage, and the program instantly outputs the tip amount, the total bill, and the amount each person must pay.

---

## 🔄 Program Flow

1. **Welcome banner** — the program prints a decorative welcome message for the "Bill Splitter" app.
2. **Input collection** — the user is prompted to enter:
   - `a` → Bill Amount
   - `b` → Number of people
   - `c` → Tip percentage (suggested values: 0 / 5 / 10 / 15 / 20)
3. **Tip calculation** — the tip amount `F` is calculated using the bill amount and tip percentage.
4. **Total calculation** — the total bill `G` is computed by adding the tip amount to the original bill.
5. **Split calculation** — the total bill `G` is divided by the number of people `b` to get `H`, the amount each person owes.
6. **Output** — the program displays:
   - Tip Amount
   - Total Bill Amount (with tip)
   - Amount each person should pay
7. **Closing banner** — a thank-you message is printed, signing off the app.

### Flow Diagram
```
Start
  │
  ▼
Display Welcome Banner
  │
  ▼
Input: Bill Amount (a), Number of People (b), Tip % (c)
  │
  ▼
Calculate Tip Amount (F)
  │
  ▼
Calculate Total Bill = Bill Amount + Tip (G)
  │
  ▼
Calculate Amount Per Person = Total Bill / People (H)
  │
  ▼
Display Tip Amount, Total Bill, Amount Per Person
  │
  ▼
Display Thank You Message
  │
  ▼
End
```

---

## 🖥️ Sample Output

Below is a sample run of the program with:
- Bill Amount = `5000`
- Number of People = `5`
- Tip Percentage = `10`

![Program Output](output.png)

```
Tip Amount     :  500.0
Total Bill     :  5500.0
Each Person Pays: 1100.0
```

---

## ⚙️ How to Run

```bash
python "PRACTICAL,Loop.py"
```

Then follow the on-screen prompts to enter the bill amount, number of people, and tip percentage.

---

## 👤 Author

**Yug Mavani**

---

## 📝 Note

This README documents the program exactly as it currently behaves. The tip amount is calculated as `Bill Amount // Tip Percentage`, so results will vary depending on how the tip percentage is entered.
