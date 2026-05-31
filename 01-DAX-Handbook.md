# 📊 The Friendly DAX Handbook

*Plain-English DAX for Power BI — with memory tricks and real shop examples.*

---

## 📑 Table of Contents

1. [What is DAX? (in one minute)](#1-what-is-dax-in-one-minute)
2. [The 3 ideas you MUST understand first](#2-the-3-ideas-you-must-understand-first)
3. [How to read any DAX formula](#3-how-to-read-any-dax-formula)
4. [The Building Blocks (Aggregation)](#4-the-building-blocks--aggregation)
5. [Counting Things](#5-counting-things)
6. [Making Decisions (Logical functions)](#6-making-decisions--logical-functions)
7. [The Boss Function: CALCULATE](#7-the-boss-function-calculate)
8. [Filtering Functions](#8-filtering-functions)
9. [Connecting Tables (RELATED)](#9-connecting-tables--related)
10. [The "X" Functions (Iterators)](#10-the-x-functions--iterators)
11. [Time Intelligence (dates made easy)](#11-time-intelligence--dates-made-easy)
12. [Ranking & Top N](#12-ranking--top-n)
13. [Text Functions](#13-text-functions)
14. [Memory Tricks Cheat-Box](#14-memory-tricks-cheat-box)
15. [Common Mistakes (and how to avoid them)](#15-common-mistakes-and-how-to-avoid-them)

---

## 1. What is DAX? (in one minute)

**DAX** stands for **D**ata **A**nalysis **E**xpressions.

Think of it like **Excel formulas' smarter cousin**. 🧮

- In **Excel**, a formula works on *cells* (like `=A1+B1`).
- In **DAX**, a formula works on *whole columns and tables at once*.

You use DAX in Power BI to answer business questions like:
- "What were our total sales?"
- "How much did we grow compared to last year?"
- "Which product is our best-seller?"

> 🧠 **Mental model:** DAX is you, the shop owner, asking a question. Power BI is the assistant that runs around the whole shop counting things and brings back the answer.

---

## 2. The 3 ideas you MUST understand first

If you only learn three things, learn these. They explain 90% of "why isn't my formula working?!" 😤

### Idea 1️⃣ — Measures vs. Calculated Columns

This is the **most important** distinction. Beginners mix these up all the time.

| | **Calculated Column** | **Measure** |
|---|---|---|
| **What it does** | Adds a new column, calculated row-by-row | Calculates a single answer that *reacts* to your report |
| **When it runs** | Once, when you create/refresh data | Every time you click/filter the report |
| **Lives in** | A table (you can see it) | The fields list (invisible until used) |
| **Real-life example** | "Profit per sale = Price − Cost" (one value *per row*) | "Total Profit" (one value for *whatever you're looking at*) |
| **Uses memory** | More (stored for every row) | Less (calculated on demand) ✅ |

> 🧠 **Memory trick:**
> - **Column** = a fact stored on *every row* (like a new column in a spreadsheet).
> - **Measure** = an *answer to a question* that changes when you slice the report.
>
> **Rule of thumb:** If you're not sure, make a **Measure**. 90% of the time that's what you want. ✅

---

### Idea 2️⃣ — Filter Context (the "what am I looking at right now?" idea)

This is the secret sauce of DAX. 🪄

**Filter Context** = all the filters currently affecting a number.

Imagine a report table showing sales by city:

| City | Total Sales |
|------|-------------|
| London | £5,000 |
| Paris | £3,000 |
| **Total** | **£8,000** |

The formula for "Total Sales" is the *same* in every row (`SUM(Sales[Amount])`).
But each cell shows a **different number**! Why? 🤔

👉 Because the **row itself filters the data**. The "London" row silently whispers to DAX: *"only count London sales."* That whisper is the **filter context**.

> 🧠 **Memory trick:** Every cell in a report is like a tiny detective 🕵️ that only looks at the slice of data belonging to its row/column/slicers.

---

### Idea 3️⃣ — Row Context (the "go row-by-row" idea)

**Row Context** = "do this calculation for each row, one at a time."

Example — a calculated column:
```dax
Profit = Sales[Price] - Sales[Cost]
```
DAX walks down the table: row 1 (£10−£6=£4), row 2 (£20−£12=£8)… It knows *"the current row"* the whole time. That awareness is **row context**.

> 🧠 **Memory trick:** Row context = a person walking down a checklist ✅, doing one line at a time.
> Filter context = a spotlight 🔦 shining only on the data that matters right now.

---

## 3. How to read any DAX formula

Every DAX formula follows the same shape:

```dax
Name of result = FUNCTION( what to work on, [extra instructions] )
```

Real example:
```dax
Total Sales = SUM( Sales[Amount] )
```
Read it out loud: *"Total Sales **equals** the **SUM** of the **Amount** column in the **Sales** table."* 🗣️

**The pattern is always:**
- `Table[Column]` → "the Column inside the Table" (note the square brackets `[ ]`)
- `[Measure]` → square brackets *without* a table name = an existing measure
- Commas `,` separate the instructions you give a function
- Functions can go *inside* other functions (like nesting boxes 📦)

> 💡 **Tip:** When a formula looks scary, read it from the **inside out**, like peeling an onion. 🧅 Find the innermost bracket first.

---

## 4. The Building Blocks — Aggregation

These squash a whole column into one number. They are the bread and butter of DAX. 🍞

| Function | Plain English | Example |
|----------|---------------|---------|
| `SUM` | Add it all up | `SUM(Sales[Amount])` |
| `AVERAGE` | The typical value | `AVERAGE(Sales[Amount])` |
| `MIN` | The smallest | `MIN(Sales[Amount])` |
| `MAX` | The biggest | `MAX(Sales[Amount])` |

### 🏪 Real example
> *"How much money did Bella's Boutique make in total?"*
```dax
Total Sales = SUM( Sales[Amount] )
```

> *"What's our average sale value?"*
```dax
Average Sale = AVERAGE( Sales[Amount] )
```

> *"What was our single biggest sale?"*
```dax
Biggest Sale = MAX( Sales[Amount] )
```

> 🧠 **Memory trick:** These are the same words Excel uses (`SUM`, `AVERAGE`, `MIN`, `MAX`). If you know Excel, you already know these! 🎉

---

## 5. Counting Things

When you want to count *how many*, not *how much*.

| Function | Counts… | Use it for |
|----------|---------|------------|
| `COUNTROWS` | rows in a table | "How many sales did we make?" |
| `DISTINCTCOUNT` | unique values | "How many *different* customers bought?" |
| `COUNT` | non-empty numbers in a column | counting filled-in number cells |
| `COUNTA` | non-empty cells (any type) | counting filled-in text cells |

### 🏪 Real examples
> *"How many orders did we have?"*
```dax
Number of Orders = COUNTROWS( Sales )
```

> *"How many unique customers bought something?"* (a customer who bought 5 times counts as **1**)
```dax
Unique Customers = DISTINCTCOUNT( Sales[CustomerID] )
```

> 🧠 **Memory trick:**
> - **COUNTROWS** = count the *lines* on the receipt 🧾
> - **DISTINCTCOUNT** = count the *different people* in the queue (ignore repeats) 🧍🧍‍♀️

---

## 6. Making Decisions — Logical functions

These let your formula choose between options. Like a fork in the road. 🛤️

### `IF` — the simple yes/no
```dax
IF( condition , value if true , value if false )
```

> 🏪 *"Label each sale as 'Big' or 'Small'."*
```dax
Sale Size = IF( Sales[Amount] > 100, "Big", "Small" )
```
Read it: *"IF the amount is over 100, say 'Big', otherwise say 'Small'."*

### `SWITCH` — better than lots of nested IFs
When you have *many* options, `SWITCH` is much cleaner than stacking `IF`s.

```dax
Size Category =
SWITCH( TRUE(),
    Sales[Amount] > 500, "Huge",
    Sales[Amount] > 100, "Big",
    Sales[Amount] > 50,  "Medium",
    "Small"   -- this is the "everything else" fallback
)
```

> 🧠 **Memory trick:** `SWITCH(TRUE(), …)` reads like a list of *"if this… then that"* rules. Always put the **last line** as the catch-all default. Think of a vending machine 🥤 — press a button, get the matching item; press nothing valid, get the default.

### `AND` / `OR` (and their shortcuts `&&` / `||`)
- `AND(a, b)` → both must be true. Shortcut: `a && b`
- `OR(a, b)` → at least one true. Shortcut: `a || b`

> 🏪 *"Flag VIP sales: over £100 AND from London."*
```dax
Is VIP Sale = IF( Sales[Amount] > 100 && Sales[City] = "London", "Yes", "No" )
```

> 🧠 **Memory trick:** `&&` = "**and** also" (two ampersands = two conditions both needed). `||` = "**or** else" (the two bars are like an either/or gate).

---

## 7. The Boss Function: CALCULATE 👑

`CALCULATE` is the **most powerful and most important** function in all of DAX. If you master one advanced function, make it this one.

**What it does:** It changes the *filter context* — meaning it lets you say *"calculate this, but pretend the filters are different."*

```dax
CALCULATE( the calculation , filter1 , filter2, … )
```

### 🏪 Real example
> *"What were our sales, but **only for London**?"* — no matter what the rest of the report shows.
```dax
London Sales = CALCULATE( SUM(Sales[Amount]), Sales[City] = "London" )
```
Read it: *"Calculate the sum of sales, **but only** where city is London."*

> *"Sales of only the 'Dresses' category"*
```dax
Dress Sales = CALCULATE( SUM(Sales[Amount]), Products[Category] = "Dresses" )
```

> 🧠 **Memory trick:** Think of `CALCULATE` as a **photographer adjusting the lens** 📷. The first thing you give it is *what to photograph* (the math). Everything after the comma is *how to adjust the focus* (the filters). It re-frames the picture before taking the shot.

> ⭐ **Why it matters:** Almost every "clever" DAX formula — % of total, last year's sales, this-vs-that comparisons — is built on `CALCULATE`. Get comfy with it!

---

## 8. Filtering Functions

These usually live *inside* `CALCULATE` to control what data is included.

### `FILTER` — keep only the rows you want
```dax
FILTER( table , condition )
```
Use it when your condition is more complex than a simple `Column = value`.

> 🏪 *"Total sales from orders bigger than £100"*
```dax
Big Order Sales =
CALCULATE(
    SUM(Sales[Amount]),
    FILTER( Sales, Sales[Amount] > 100 )
)
```

### `ALL` — remove filters (the "ignore everything" button)
`ALL` clears filters, so you see the grand total even when a row is filtered. Perfect for "% of total" calculations.

> 🏪 *"Total sales ignoring all filters"* (handy as the denominator for percentages)
```dax
Total All Sales = CALCULATE( SUM(Sales[Amount]), ALL(Sales) )
```

### `ALLEXCEPT` — remove all filters *except* the ones you name
> 🧠 **Memory trick:**
> - `FILTER` = a bouncer 💂 letting in only rows that match.
> - `ALL` = a reset button 🔄 that ignores the slicers.
> - `ALLEXCEPT` = "ignore everything *except* this one thing I care about."

---

## 9. Connecting Tables — RELATED

Your data lives in multiple tables (Sales, Products, Customers). `RELATED` lets a formula in one table grab a value from a connected table. 🔗

```dax
RELATED( OtherTable[Column] )
```
*(This works when the tables are joined by a relationship — which Power BI usually sets up for you.)*

### 🏪 Real example
The **Sales** table knows the *ProductID* but not the *Category*. The **Products** table knows the category. To pull it across:
```dax
Product Category = RELATED( Products[Category] )
```
Now each sale row knows its category! 🎉

> 🧠 **Memory trick:** `RELATED` = "go ask my **related** table for that detail." Like calling a friend who has the info you're missing. 📞
>
> - `RELATED` → grabs **one** value from the "one" side (e.g. a product's category).
> - `RELATEDTABLE` → grabs **many** rows from the "many" side (e.g. all sales of a product).

---

## 10. The "X" Functions — Iterators

Functions ending in **X** (`SUMX`, `AVERAGEX`, `MAXX`…) do a calculation **row-by-row first**, then aggregate. They're for when there's no single column to sum.

```dax
SUMX( table , expression to calculate per row )
```

### 🏪 Real example
There's no "Total" column — only `Quantity` and `Price`. You need to multiply them *per row*, then add up:
```dax
Total Revenue = SUMX( Sales, Sales[Quantity] * Sales[Price] )
```
Read it: *"For each sale, multiply quantity × price, **then** add all those up."* 🧮

> 🧠 **Memory trick:** The **X** stands for "**eXtra** step." A plain `SUM` adds an existing column. `SUMX` does a little math on *each row* first, *then* sums.
>
> Think: 🚶‍♀️ walk each aisle, do a small calc, drop it in the basket, and total the basket at the end.

> 💡 **When to use X:** If you catch yourself wishing for a column that doesn't exist (like "Quantity × Price"), reach for an **X** function instead of creating a calculated column.

---

## 11. Time Intelligence — dates made easy 📅

This is where DAX really shines. These functions answer "compared to last year / month / etc."

> ⚠️ **One requirement:** You need a proper **Calendar (Date) table** marked as a date table. Once you have that, time functions are magic. ✨

| Function | Plain English |
|----------|---------------|
| `TOTALYTD` | Total so far this year (Year-To-Date) |
| `SAMEPERIODLASTYEAR` | The same dates, but last year |
| `PREVIOUSMONTH` | The whole previous month |
| `DATEADD` | Shift dates back/forward by any amount |

### 🏪 Real examples

> *"Sales so far this year (Year-to-Date)"*
```dax
Sales YTD = TOTALYTD( SUM(Sales[Amount]), Calendar[Date] )
```

> *"What were sales in the same period last year?"* (for comparisons)
```dax
Sales Last Year =
CALCULATE( SUM(Sales[Amount]), SAMEPERIODLASTYEAR(Calendar[Date]) )
```

> *"Sales growth vs last year"* — combine the two:
```dax
YoY Growth = [Total Sales] - [Sales Last Year]
```

> 🧠 **Memory trick:** Time functions are like a **time machine** ⏰ for your filter. You're telling DAX *"take the dates I'm looking at, and hop back to the same dates last year/month."*

---

## 12. Ranking & Top N 🏆

> *"Rank our products from best-seller to worst."*
```dax
Product Rank =
RANKX( ALL(Products[ProductName]), [Total Sales], , DESC )
```
- `ALL(...)` = rank against *all* products (not just the filtered one)
- `DESC` = biggest gets rank 1

> 🧠 **Memory trick:** `RANKX` = giving out medals 🥇🥈🥉. The `X` again means "evaluate the measure for each item, then rank them."

---

## 13. Text Functions ✍️

For cleaning up and combining text.

| Function | Does | Example |
|----------|------|---------|
| `CONCATENATE` / `&` | Joins text | `"Hello " & "World"` → `Hello World` |
| `LEFT` / `RIGHT` | First / last few characters | `LEFT("Boutique", 4)` → `Bout` |
| `UPPER` / `LOWER` | Change case | `UPPER("bella")` → `BELLA` |
| `TRIM` | Remove extra spaces | cleans messy text |
| `FORMAT` | Make a number/date pretty | `FORMAT(1234.5, "£#,##0")` → `£1,235` |

### 🏪 Real example
> *"Make a full label like 'London — Dresses'"*
```dax
Label = Sales[City] & " — " & RELATED(Products[Category])
```

> 🧠 **Memory trick:** `&` is the "glue" 🩹 that sticks text together. Remember to add spaces inside your quotes (`" "`) or words will smoosh together!

---

## 14. Memory Tricks Cheat-Box 🧠

Keep these mental images handy:

| Function | Picture this… |
|----------|---------------|
| `SUM` | A calculator adding a column 🧮 |
| `CALCULATE` | A photographer adjusting the lens 📷 |
| `FILTER` | A bouncer at the door 💂 |
| `ALL` | A reset button 🔄 |
| `IF` | A fork in the road 🛤️ |
| `SWITCH` | A vending machine 🥤 |
| `RELATED` | Phoning a friend for info 📞 |
| `SUMX` (X funcs) | Walking each aisle, then totalling 🚶‍♀️ |
| `SAMEPERIODLASTYEAR` | A time machine ⏰ |
| `RANKX` | Handing out medals 🏆 |
| `&` | Glue for text 🩹 |

---

## 15. Common Mistakes (and how to avoid them) ⚠️

1. **Making a calculated column when you wanted a measure.**
   → If the number should *react* to filters/slicers, it's a **measure**. When in doubt, make a measure.

2. **Forgetting the table name.** `[Amount]` alone is ambiguous.
   → Always write columns as `Sales[Amount]`. (Measures are the exception — they use just `[Measure Name]`.)

3. **Using SUM when you needed SUMX.**
   → If you need math *between two columns* (like Qty × Price), use `SUMX`.

4. **Comparing dates without a proper Calendar table.**
   → Time-intelligence functions need a dedicated, marked Date table to work.

5. **Forgetting spaces in text glue.** `"London" & "Dresses"` → `LondonDresses`.
   → Add a separator: `"London" & " — " & "Dresses"`.

6. **Mixing up `DISTINCTCOUNT` and `COUNTROWS`.**
   → "How many people?" = `DISTINCTCOUNT`. "How many transactions?" = `COUNTROWS`.

---

### 🎉 You made it!

Remember: nobody memorises all of this. Keep the **Cheat Sheet** nearby, use the **Recipes** for real tasks, and come back here whenever you want the *why*. Every expert started exactly where you are now. 💛
