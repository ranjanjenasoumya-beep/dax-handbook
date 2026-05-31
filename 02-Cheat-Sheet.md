# 🖨️ DAX Cheat Sheet (Print Me!)

*Quick reminders only. For the "why", see the [Handbook](01-DAX-Handbook.md).*

---

## 🧱 Aggregation — squash a column into one number
```dax
SUM( Sales[Amount] )            -- add up
AVERAGE( Sales[Amount] )        -- typical value
MIN( Sales[Amount] )            -- smallest
MAX( Sales[Amount] )            -- biggest
```

## 🔢 Counting
```dax
COUNTROWS( Sales )                  -- how many rows / orders
DISTINCTCOUNT( Sales[CustomerID] )  -- how many UNIQUE customers
COUNT( Sales[Amount] )              -- non-empty numbers
COUNTA( Sales[Notes] )              -- non-empty cells (text too)
```

## 🍴 Decisions
```dax
IF( Sales[Amount] > 100, "Big", "Small" )

SWITCH( TRUE(),
    Sales[Amount] > 500, "Huge",
    Sales[Amount] > 100, "Big",
    "Small"                         -- default / catch-all
)

-- AND = &&   |   OR = ||
IF( Sales[Amount] > 100 && Sales[City] = "London", "VIP", "No" )
```

## 👑 CALCULATE — "do the math, but change the filters"
```dax
CALCULATE( SUM(Sales[Amount]), Sales[City] = "London" )
CALCULATE( SUM(Sales[Amount]), Products[Category] = "Dresses" )
```
> First argument = the math. Everything after = the filters to apply.

## 🚪 Filtering (used inside CALCULATE)
```dax
FILTER( Sales, Sales[Amount] > 100 )    -- keep matching rows
ALL( Sales )                            -- ignore all filters (for % of total)
ALLEXCEPT( Sales, Sales[City] )         -- ignore filters except City
```

## 🔗 Connecting tables
```dax
RELATED( Products[Category] )       -- grab ONE value from related table
RELATEDTABLE( Sales )               -- grab MANY related rows
```

## ✖️ "X" functions — calculate per row, THEN aggregate
```dax
SUMX( Sales, Sales[Quantity] * Sales[Price] )      -- multiply per row, then sum
AVERAGEX( Sales, Sales[Quantity] * Sales[Price] )
MAXX( Sales, Sales[Quantity] * Sales[Price] )
```
> Use X when you need math *between columns* (no ready-made column to sum).

## 📅 Time Intelligence (needs a Calendar/Date table)
```dax
TOTALYTD( SUM(Sales[Amount]), Calendar[Date] )                    -- year to date
CALCULATE( SUM(Sales[Amount]), SAMEPERIODLASTYEAR(Calendar[Date]) ) -- last year
CALCULATE( SUM(Sales[Amount]), PREVIOUSMONTH(Calendar[Date]) )    -- last month
DATEADD( Calendar[Date], -1, YEAR )                               -- shift dates
```

## 🏆 Ranking
```dax
RANKX( ALL(Products[ProductName]), [Total Sales], , DESC )   -- rank 1 = biggest
```

## ✍️ Text
```dax
"London" & " — " & "Dresses"        -- glue text (mind the spaces!)
LEFT( "Boutique", 4 )               -- "Bout"
RIGHT( "Boutique", 3 )              -- "que"
UPPER( "bella" )                    -- "BELLA"
TRIM( Sales[Notes] )                -- remove extra spaces
FORMAT( 1234.5, "£#,##0" )          -- "£1,235"
```

---

## 📝 Syntax reminders
- `Table[Column]` → a column (square brackets, table name in front)
- `[MeasureName]` → an existing measure (brackets, NO table name)
- Commas `,` separate a function's instructions
- Read scary formulas **inside-out** 🧅
- Comments: `-- this is a note` or `/* ... */`

## 🧠 Quick "which one?" guide
| I want to… | Use |
|------------|-----|
| Add up a column | `SUM` |
| Multiply two columns then add | `SUMX` |
| Count transactions | `COUNTROWS` |
| Count unique people | `DISTINCTCOUNT` |
| Filter a number to one category | `CALCULATE` |
| Compare to last year | `SAMEPERIODLASTYEAR` |
| Rank best to worst | `RANKX` |
| A value should react to slicers | make a **Measure** |
| A fact stored on every row | make a **Calculated Column** |

---
*🤔 When in doubt: make a Measure, and read formulas inside-out.*
