_**Excel Syntax and Structure**_

Excel formulas follow specific rules so the computer can understand what you want it to do. Let’s break it down:

1. Cell References

Cell references tell Excel where to look for data.

- Relative Reference (A1)

Changes when you copy the formula to another cell.

Example: If =A1+B1 is copied down, it becomes =A2+B2.

- Absolute Reference ($A$1)

Always stays the same, no matter where you copy it.

Example: =$A$1+B1 will always use cell A1.

- Mixed Reference ($A1 or A$1)

Locks either the row or the column.

$A1 → Column fixed, row changes.

A$1 → Row fixed, column changes.



2. **Order of Operations (PEMDAS in Excel)**

Excel follows math rules when solving formulas:

Parentheses ( )

Exponents (^)

Multiplication (*) and Division (/)

Addition (+) and Subtraction (-)

👉 Example: =5+2*3

Excel does multiplication first → 2*3 = 6

Then adds → 5+6 = 11

If you want Excel to add first: =(5+2)*3 = 21.

✅ Keep these in mind and your formulas will always work as expected.![alt](url)


3. **Order of Operations (BODMAS Rule)**

Excel calculates formulas step by step using BODMAS:

B → Brackets ( ) → do these first

O → Orders (powers/exponents, e.g., ^2)

D → Division (÷)

M → Multiplication (×)

A → Addition (+)

S → Subtraction (-)

👉 Example:
Formula: =10+2*5

Step 1: Multiplication → 2*5 = 10

Step 2: Addition → 10+10 = 20

Another: =(10+2)*5 = 60 (because brackets first).
