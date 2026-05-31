# 🍳 DAX Recipes — Copy, Paste, Done

*Real business questions → ready-to-use formulas. Swap the table/column names for your own.*

All recipes use our shop **"Bella's Boutique"** with tables: `Sales`, `Products`, `Customers`, `Calendar`.

> 💡 **How to use:** Find your question below, copy the formula, paste it as a **New Measure**, then rename the columns to match your data.

---

## 🥇 Start here: the 3 base measures

Build these first — most other recipes reuse them.

```dax
Total Sales = SUM( Sales[Amount] )
```
```dax
Total Orders = COUNTROWS( Sales )
```
```dax
Total Customers = DISTINCTCOUNT( Sales[CustomerID] )
```

---

## 📊 Recipe 1 — Percentage of Total
> *"What % of all sales does each city/product make up?"*

```dax
% of Total Sales =
DIVIDE(
    [Total Sales],
    CALCULATE( [Total Sales], ALL(Sales) )
)
```
- `ALL(Sales)` removes the row's filter, giving the grand total as the denominator.
- `DIVIDE` is safer than `/` because it won't crash on divide-by-zero. ✅

> 💡 Set the measure's format to **Percentage** in Power BI.

---

## 📈 Recipe 2 — Year-over-Year (YoY) Growth
> *"How much did we grow compared to last year?"*

```dax
Sales Last Year =
CALCULATE( [Total Sales], SAMEPERIODLASTYEAR(Calendar[Date]) )
```
```dax
YoY Growth =
[Total Sales] - [Sales Last Year]
```
```dax
YoY Growth % =
DIVIDE( [Total Sales] - [Sales Last Year], [Sales Last Year] )
```

---

## 📅 Recipe 3 — Year-To-Date (YTD)
> *"How much have we sold so far this year?"*

```dax
Sales YTD = TOTALYTD( [Total Sales], Calendar[Date] )
```
For Month-To-Date and Quarter-To-Date:
```dax
Sales MTD = TOTALMTD( [Total Sales], Calendar[Date] )
Sales QTD = TOTALQTD( [Total Sales], Calendar[Date] )
```

---

## 🏃 Recipe 4 — Running / Cumulative Total
> *"Show a sales total that keeps adding up as the year goes on."*

```dax
Running Total =
CALCULATE(
    [Total Sales],
    FILTER(
        ALL( Calendar[Date] ),
        Calendar[Date] <= MAX( Calendar[Date] )
    )
)
```
> 🧠 Reads as: *"sum every day up to and including the latest date I'm looking at."*

---

## 💰 Recipe 5 — Profit & Profit Margin
> *"How much profit did we make, and what's our margin?"*

```dax
Total Cost = SUMX( Sales, Sales[Quantity] * RELATED(Products[Cost]) )
```
```dax
Total Profit = [Total Sales] - [Total Cost]
```
```dax
Profit Margin % = DIVIDE( [Total Profit], [Total Sales] )
```

---

## 🛒 Recipe 6 — Average Order Value
> *"On average, how much is each order worth?"*

```dax
Average Order Value = DIVIDE( [Total Sales], [Total Orders] )
```

---

## 🏆 Recipe 7 — Best Seller / Ranking
> *"Rank products from best to worst seller."*

```dax
Product Rank =
RANKX( ALL(Products[ProductName]), [Total Sales], , DESC )
```
> *"Show only the name of the #1 product"* (great for a card visual):
```dax
Top Product =
CALCULATE(
    MAX( Products[ProductName] ),
    TOPN( 1, ALL(Products[ProductName]), [Total Sales], DESC )
)
```

---

## 🎯 Recipe 8 — Sales for ONE specific thing
> *"Just the London sales / just the Dresses sales", regardless of the report filters."*

```dax
London Sales = CALCULATE( [Total Sales], Sales[City] = "London" )
Dress Sales  = CALCULATE( [Total Sales], Products[Category] = "Dresses" )
```

---

## 🔁 Recipe 9 — Compare Two Periods (this vs last month)
```dax
Sales This Month =
CALCULATE( [Total Sales], DATESMTD(Calendar[Date]) )
```
```dax
Sales Last Month =
CALCULATE( [Total Sales], PREVIOUSMONTH(Calendar[Date]) )
```
```dax
Month Change % =
DIVIDE( [Sales This Month] - [Sales Last Month], [Sales Last Month] )
```

---

## 👥 Recipe 10 — New vs Returning Customers
> *"How many customers were buying for the first time?"*

```dax
New Customers =
CALCULATE(
    [Total Customers],
    FILTER(
        Customers,
        Customers[FirstPurchaseDate] >= MIN(Calendar[Date]) &&
        Customers[FirstPurchaseDate] <= MAX(Calendar[Date])
    )
)
```

---

## 🚦 Recipe 11 — Traffic-Light Status (KPI label)
> *"Label performance as 🔴 / 🟠 / 🟢 based on a target."*

```dax
Sales Status =
SWITCH( TRUE(),
    [Total Sales] >= 10000, "🟢 On Track",
    [Total Sales] >= 5000,  "🟠 Watch",
    "🔴 Below Target"
)
```

---

## 🧮 Recipe 12 — Count with a Condition
> *"How many orders were over £100?"*

```dax
Big Orders =
CALCULATE(
    COUNTROWS( Sales ),
    Sales[Amount] > 100
)
```

---

## 🧰 Handy patterns to remember

| You need… | Pattern |
|-----------|---------|
| Safe division | `DIVIDE( a, b )` not `a / b` |
| Total ignoring filters | `CALCULATE( …, ALL(Table) )` |
| Filter a measure | `CALCULATE( [Measure], Column = "value" )` |
| Math between columns | `SUMX( Table, col1 * col2 )` |
| Compare to last year | `SAMEPERIODLASTYEAR( Calendar[Date] )` |
| Many-option label | `SWITCH( TRUE(), … )` |

---

*🧠 Tip: Build the 3 base measures first, then most recipes are just a twist on `CALCULATE` + `DIVIDE`. Once you spot that pattern, DAX gets a LOT easier!* 💛
