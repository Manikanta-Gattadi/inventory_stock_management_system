# Inventory & Stock Monitoring System
**LearnDepth Academy LLP — Python Internship Project 05**

A pre-OOP Python utility designed for warehouse and supply chain teams to track stock levels, validate incoming and outgoing stock movements, flag reorder thresholds, calculate inventory valuation, and reconcile stock balances.

---

## Project Overview
Manual stock tracking makes it difficult to spot low inventory before stockouts occur or verify whether physical stock matches transaction logs. This notebook-based tool processes product catalogues and stock movements using core Python fundamentals—dictionaries, lists, loops, conditionals, functions, and CSV file handling.

---

## Features & Deliverables

1. **Current Stock Report (`current_stock_report`)**
   * Displays all 25 products (`P001`–`P025`) across five categories (*Electronics, Stationery, Furniture, Housekeeping, Packaging, Safety*) alongside current on-hand quantity, reorder threshold, and live stock status (`OK`, `LOW STOCK`, or `OUT OF STOCK`).
2. **Movement Ledger & CSV Export (`movement_ledger`)**
   * Records every valid `RECEIPT` and `ISSUE` with reference number, date, SKU, quantity, and running post-transaction balance.
   * Automatically exports the verified audit trail to `movement_ledger.csv`.
3. **Low-Stock & Out-of-Stock Alerts (`low_stock_alerts`)**
   * Flags any item whose current quantity is at or below its configured reorder level (`qty <= reorder`).
4. **Replenishment Recommendation (`replenishment_list`)**
   * Calculates exact reorder quantities required to restore flagged items to their target stock level (`Target = Reorder Level × 2`).
5. **Inventory Valuation (`inventory_valuation`)**
   * Computes item-wise stock value (`Quantity × Unit Cost`) and total warehouse valuation (`Rs. 3,89,950` on the sample dataset).
6. **Rejected Movements Log & Balance Reconciliation (`rejected_log`, `reconciliation_check`)**
   * Logs invalid transactions with clear rejection reasons and verifies that `Opening Stock + Receipts − Issues = Current Stock` with zero negative balances.

---

## Validation & Business Rules
Every transaction passes through `record_movement()` before modifying inventory:
* **Valid SKU Check:** Rejects unknown product codes (e.g., `M023` for `P999`).
* **Movement Type Check:** Accepts only `RECEIPT` or `ISSUE` (e.g., rejects `M024` with type `TRANSFER`).
* **Positive Quantity Check:** Rejects zero or negative quantities (e.g., `M022` with `qty=0`).
* **Stock Availability Check:** Prevents issuing more units than currently available so stock never turns negative (e.g., `M021` attempting to issue `50` units of `P022` when only `10` are in stock).

---

## Project Structure
```text
├── inventory_stock_monitoring.ipynb   # Main Jupyter / Google Colab notebook
├── movement_ledger.csv                # Auto-generated audit log of accepted movements
└── README.md                          # Project documentation
```

---

## How to Run
1. Open `inventory_stock_monitoring.ipynb` in **Google Colab**, **Jupyter Notebook**, or **VS Code**.
2. Run all cells sequentially from top to bottom (**Runtime → Run all**).
3. Inspect the printed reports in Section 4 and check the generated `movement_ledger.csv` file in your working directory.

*(Note: Re-running the data setup cell resets product quantities to their opening values before reapplying the movement list.)*

---

## Permitted Python Concepts Used
* Variables & basic operators
* Lists, tuples & nested dictionaries
* Conditional statements (`if / elif / else`) & `for` loops
* Modular functions
* CSV file handling (`csv.writer`)
