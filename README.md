# Mama Le General Shop: python_shop_report

A beginner-friendly Python project built around one week of sales and stock data from a small general shop in Kayole, Nairobi. It covers the core building blocks of the language using only plain Python.

## About the project

The notebook contains data for a fictional shop, **Mama Le General Shop**: nine products, 18 sales across six trading days, and a handful of regular customers. Learners answer a series of questions on this data, starting with simple string and number work and ending with a complete weekly business report.

No files need to be opened and no libraries need to be installed. All the data lives in Python lists, dictionaries and tuples inside the notebook.

## Concepts practised

- Variables, strings (f-strings, `len`, `.upper()`) and arithmetic
- Lists, tuples and slicing (including tuple immutability)
- Dictionaries (lookup, update, add, `.get()`) and sets (union, intersection, difference)
- Loops, `if / elif / else` and `break`
- List, dictionary and set comprehensions
- Functions, default arguments and return values

## The data

| Item | Description |
|---|---|
| `shop_name`, `location` | Shop details used in strings |
| `opening_float` | Cash in the till each morning (KES 2,000) |
| `vat_rate` | VAT rate (16%) |
| `products` | Dictionary of product name to category, buy price, sell price and stock |
| `sales` | List of 18 sales, each with id, day, product, quantity, payment method and customer |
| `week_days` | Tuple of trading days, Monday to Saturday |

All amounts are in Kenyan shillings (KES).

## Structure of the notebook

| Part | Topic | Questions |
|---|---|---|
| A | Variables, strings and numbers | A1 to A5 |
| B | Lists and tuples | B1 to B6 |
| C | Dictionaries and sets | C1 to C7 |
| D | Loops and conditionals | D1 to D6 |
| E | Comprehensions | E1 to E10 |
| F | Functions | F1 to F6 |
| G | Mini project: the weekly report | G1 to G7 |

## Getting started

1. Open `Cohort_9_Python_week_2_and_week_3_Practise_Project.ipynb` in Jupyter Notebook, JupyterLab, Google Colab or VS Code.
2. **Make a copy** of the notebook before editing. Do not edit the original.
3. Run the data in the first cell first (Shift + Enter).
4. Answer each question in the empty code cell beneath it.
5. Work **in order**. Later questions build on earlier changes.
6. If something breaks, use **Kernel → Restart & Run All** to start fresh.

Requires Python 3.6 or later (for f-strings).

## Things to know

- **Order matters.** C2 changes the Sugar 1kg price to 175 and C3 adds a new product, Salt 1kg. Many later answers, such as the week total and the "never sold" set in E8, depend on these changes.
- **`record_sale` changes the data.** The function in F6 reduces stock in the real `products` dictionary, so run it only once. If the numbers look wrong, restart and run all cells.
- **B6 raises an error on purpose.** It demonstrates that tuples cannot be changed. Comment the line out afterwards so Run All still works.
- **Rounding.** Python's `round()` rounds halves to the nearest even number, so `round(157.5)` gives `158` and `round(31.5)` gives `32`.

## The final deliverable: the weekly report

Part G combines the earlier functions and comprehensions into a formatted report:

```
========================================
WEEKLY REPORT — MAMA LE GENERAL SHOP
========================================
Mon: KES 685
Tue: KES 1,285
Wed: KES 1,670
Thu: KES 460
Fri: KES 1,740
Sat: KES 1,750
----------------------------------------
Week total:    KES 7,590
Week profit:   KES 1,210
Best day:      Sat (KES 1,750)
Top product:   Milk 500ml (13 units)
Top customer:  Wanjiru (KES 2,175)
Restock:       Eggs (tray), Soap Bar, Tea Leaves 250g
========================================
```

## Key results to check your work against

| Check | Expected |
|---|---|
| Total items sold (B4) | 47 |
| Cash vs M-Pesa sales (D3) | 9 and 9 |
| Week total (D4) | KES 7,590 |
| Wanjiru's spend (F4) | KES 2,175 |
| Never-sold products (E8) | 'Salt 1kg' |

## Article to read
[Turning a Week of Sales into One Python Report](https://dev.to/lucy_anyango_d6aa9788c23a/turning-a-week-of-sales-into-one-python-report-1hoj)
