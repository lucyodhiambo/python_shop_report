# Mama Le General Shop: python_shop_report

A weekly sales report for a small general shop in Kayole, Nairobi, built in plain Python. It turns one week of sales and stock data into a printed report covering revenue, profit, best day, top product, top customer and what to restock.

## What I built

A notebook that analyses one week of data for a fictional shop, **Mama Le General Shop**: nine products, 18 sales across six trading days, and six regular customers. It works from basic strings and numbers up to a complete weekly business report, using only plain Python.

No files need to be opened and no libraries need to be installed. All the data lives in lists, dictionaries and tuples inside the notebook.

## What I found

The shop took in KES 7,590 and made KES 1,210 profit. Saturday was the best day (KES 1,750), Milk 500ml was the top product (13 units), and Wanjiru was the top customer (KES 2,175). Eggs, Soap Bar and Tea Leaves are running low and need restocking.

## What I used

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

## How to run

1. Open `Cohort_9_Python_week_2_and_week_3_Practise_Project.ipynb` in VS Code.
2. Choose **Kernel → Restart & Run All**.
3. The weekly report prints at the bottom of the notebook.

Requires Python 3.6 or later (for f-strings). The cells depend on each other, so they run in order.

## Notes on the code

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

| Result | Value |
|---|---|
| Total items sold | 47 |
| Cash vs M-Pesa sales | 9 and 9 |
| Week total | KES 7,590 |
| Wanjiru's spend | KES 2,175 |
| Never-sold products | Salt 1kg |

## Article to read
[Turning a Week of Sales into One Python Report](https://dev.to/lucy_anyango_d6aa9788c23a/turning-a-week-of-sales-into-one-python-report-1hoj)
