# TIF-Language
Honestly the most weirdest and painful language, and actually pretty useless and meant just for fun



# tinyF Language Documentation

tinyF is a tiny interpreted programming language for .tify files. It features a strict 500-character cumulative budget, explicit variable declarations, simple arithmetic, input handling, and conditionals — all parsed in two passes.

Note: Earlier drafts of this language used the .tif extension, which collides with the TIFF image format. The canonical extension is now .tify.

---

Table of Contents

1. Installation & Running
2. Character Budget
3. Print Statement
4. Arithmetic
5. Variable Assignment
6. User Input
7. Conditionals
8. Error Reference
9. Full Grammar Summary
10. Examples

---

Installation & Running

```
Currently Not Final, and will update this soon
```

Save your program with the .tify extension. If you use a different extension, tinyF still runs but prints a warning.

Exit codes:

Code Meaning
0 Success
1 tinyF compile-time or run-time error (message on stderr)
2 File not found / bad usage

---

## Character Budget

tinyF maintains a cumulative character budget of 500 per file.

· Every ```show[N]()``` call reserves N characters from the budget — not the length of the string.

· The budget is pre-scanned across the entire file (including inside if/but_if/else_try bodies) before any output is produced.

· If the total reserved space exceeds 500, the program is rejected with Data too heavy before any output.

Worked example

```
show[10]("Hello")
show[10]("World")
```

· Line 1 reserves 10 → running total 10 / 500
· Line 2 reserves 10 → running total 20 / 500
· ✅ Compiles; output is:
  ```
  Hello
  World
  ```

Now:

```
show[250]("A")
show[250]("B")
show[1]("C")     # ← total would be 501
```

· 250 + 250 = 500 ✅
· · 1 = 501 → Data too heavy ❌ — the program refuses to compile and produces no output at all.

Note: [math ...], [handle ...], and variable declarations do not consume budget. Only show[N] counts.

---

## Print Statement

Syntax

```
show[N]("text")
```

Rules

Rule Behavior
N is required Missing [N] → reserved space not specified
N must be ≥ the string's length show[5]("Hello World") → reserved space too small
N is added to the cumulative budget See Character Budget
Argument must be a string literal Numeric or bare identifiers → malformed syntax

Valid

```
show[11]("Hello World")     # exactly 11 chars — OK
show[20]("Hi")              # reserves 20, uses 2 — OK (wasteful but legal)
show[0]("")                 # reserves 0 — OK
```

Invalid

```
show("Hello")               # reserved space not specified
show[3]("Hello")            # reserved space too small
show[10](name)              # malformed syntax — argument must be a literal
```

---

## Arithmetic

Syntax

```
[math <expression>]
```

Rules

· Supports +, -, *, /, //, %, **, parentheses, and unary +/-.
· Operands may be numeric literals or declared type.variable variables.
· The result is printed automatically in the form [math ...] — no extra show needed.
· Integer results print without a decimal; floats print as-is (2.5), except whole floats print as integers (4.0 → 4).
· Division by zero → division by zero.
· Non-arithmetic tokens (strings, function calls, etc.) → malformed syntax.

Examples

```tinyf
[math 5 + 5]                     # → 10
[math (3 + 4) * 2]               # → 14
[math 10 / 4]                    # → 2.5
[math 10 // 4]                   # → 2
[math 2 ** 10]                   # → 1024

type.variable x (unite : 7)
[math x * 3]                     # → 21
```

Invalid

```tinyf
[math 5 + name]                  # variable doesn't exist (if undeclared)
[math 5 / 0]                     # division by zero
[math "a" + 1]                   # malformed syntax
```

---

## Variable Assignment

tinyF has two variable types:

Kind Declaration form Holds
Numeric type.<typename> NAME (unite : <number>) int / float
String type.reg NAME (unite : "<text>") string

<typename> is an arbitrary identifier you choose (e.g. variable, int, num). It is not enforced by the interpreter — what matters is that it isn't reg.

Rules

· A name is required. Anonymous forms exist syntactically but are useless (you can't reference the value afterward).
· The initial value is required — there is no "declare empty" form. Variables must be seeded with a literal.
· The unite : keyword is mandatory.
· Declaration must precede use. Pass 1 checks all references; using a variable before it's declared → variable doesn't exist.
· Any name = value assignment outside the declaration syntax → variable doesn't exist.

Examples

```tinyf
type.variable count (unite : 0)
type.variable pi (unite : 3.14)
type.reg greeting (unite : "Hello")

[math count + 1]                # → 1
show[5]("Hello")                # cannot print a variable directly — see note
```

Note: show only accepts string literals, not variable names. To "print" a variable, use [math var] for numbers. Strings cannot be printed from a variable in tinyF.

Invalid

```tinyf
type.variable (a : )            # malformed syntax — missing name, unite, value
a = 5                           # variable doesn't exist — use the declaration form
type.reg x (unite : 42)         # type mismatch — reg requires a string
type.variable y (unite : "Hi")  # type mismatch — numeric requires a number
```

---

## User Input

Syntax

```tinyf
[handle[N]()]           # standalone — reads input and prints it
[handle[N](name)]       # stores input into an existing numeric or string variable
```

Rules

Case Behavior
N = maximum input length Input longer than N is truncated to N characters (documented policy — no re-prompt)
[handle[N]()] Reads a line, truncates, prints the result
[handle[N](name)] Reads a line, truncates, coerces, stores into name
name not declared variable doesn't exist (caught at compile time)
Numeric variable + non-numeric input type mismatch (caught at run time)
String variable Always accepts input
EOF on stdin Treated as empty string ""

Coercion for numeric variables

Input is tried as int first (e.g. 42, -7), then float (e.g. 3.14). Anything else → type mismatch.

Examples

Standalone echo:

```tinyf
[handle[10]()]
```

Type hello → program prints hello.
Type this is a very long line → truncated to this is a  (10 chars) and printed.

Store into a number:

```tinyf
type.variable n (unite : 0)
[handle[10](n)]
[math n * 2]
```

Input 21 → prints 42.

Store into a string:

```tinyf
type.reg name (unite : "anon")
[handle[20](name)]
```

Input Alice → name becomes "Alice" (overwriting "anon").

There is no way to display a string variable afterward, since show only accepts literals. String variables can only be used as operands in if comparisons.

---

## Conditionals

Syntax

```tinyf
if <operand> (<comparator>) <operand>:
    <body>
but_if <operand> (<comparator>) <operand>:
    <body>
else_try:
    <body>
```

· but_if = elif; else_try = else.
· else_try takes no condition.
· Indentation defines blocks. Either 4 spaces or 1 tab per level (not mixed).
· Conditions are checked top-to-bottom; the first match runs, then the whole chain is skipped.

Comparators

tinyF Python equivalent
(greater) >
(less) <
(equal) ==
(greater_equal) >=
(less_equal) <=
(not_equal) !=

Operands

Each operand can be:

· A numeric literal: 24, -5, 3.14
· A string literal: "yes", 'no'
· A variable name: user_name, score (must be declared)

Undefined variable → variable doesn't exist.
Mismatched operand types at runtime (e.g. comparing "abc" > 5) → type mismatch.

Example

```tinyf
type.variable user_age (unite : 0)
[handle[10](user_age)]

if user_age (greater) 24:
    show[5]("Old")
but_if user_age (equal) 24:
    show[6]("Same")
else_try:
    show[6]("Young")
```

· Input 30 → Old
· Input 24 → Same
· Input 10 → Young

Nested blocks

```tinyf
if user_age (greater) 0:
    if user_age (greater) 100:
        show[7]("Really?")
    else_try:
        show[6]("Okay")
else_try:
    show[8]("Too low")
```

---

## Error Reference

All error messages are exact and printed to stderr. The interpreter exits with code 1.

Message Trigger
Data too heavy Cumulative show[N] reserved space > 500
reserved space not specified show("...") — missing [N]
reserved space too small show[N]("...") where the string is longer than N
variable doesn't exist Reference to an undeclared variable, OR a bare name = ... assignment
type mismatch Assigning a string to a numeric variable (or vice versa); comparing mismatched types; feeding non-numeric input to a numeric variable
division by zero [math 5 / 0]
malformed syntax Anything that doesn't match a valid statement — including bad indentation, bad declaration forms, missing brackets around handle, etc.

Errors are caught in Pass 1 (compile) whenever possible — e.g. undefined variables, budget overflow, missing [N] — so no partial output occurs on a compile error. Runtime-only errors (type mismatch on handle, division by zero) abort mid-execution.

---

Full Grammar Summary

```
program      := block

block        := statement+
statement    := show_stmt
              | math_stmt
              | decl_stmt
              | handle_stmt
              | if_chain

show_stmt    := 'show' '[' INTEGER ']' '(' STRING_LITERAL ')'

math_stmt    := '[' 'math' EXPR ']'
              ; EXPR uses Python arithmetic: + - * / // % ** ( ) and
              ; identifiers that name numeric variables

decl_stmt    := 'type' '.' IDENT   IDENT 'unite :' number ')'
              | 'type' '.' IDENT   'unite :' number ')'
              | 'type' '.' 'reg'   IDENT 'unite :' STRING ')'
              | 'type' '.' 'reg'   'unite :' STRING ')'
              ; anonymous (nameless) forms are accepted but useless

handle_stmt  := '[' 'handle' '[' INTEGER ']' '(' IDENT? ')' ']'

if_chain     := if_clause (but_if_clause)* (else_clause)?
if_clause    := 'if' operand '(' comparator ')' operand ':' INDENT block DEDENT
but_if_clause:= 'but_if' operand '(' comparator ')' operand ':' INDENT block DEDENT
else_clause  := 'else_try' ':' INDENT block DEDENT

comparator   := 'greater' | 'less' | 'equal'
              | 'greater_equal' | 'less_equal' | 'not_equal'

operand      := STRING_LITERAL | NUMBER | IDENT

STRING_LITERAL := '"' ... '"'   or   "'" ... "'"
NUMBER         := INTEGER | FLOAT
INDENT         := 4 spaces  or  1 tab
```

Comments: lines beginning with # (after optional leading whitespace) are ignored.

---

Examples

Example 1 — Hello World (hello.tify)

```tinyf
show[11]("Hello World")
```

Output:

```
Hello World
```

Budget used: 11 / 500 ✅

---

Example 2 — Arithmetic (arith.tify)

```tinyf
show[7]("Numbers")
type.variable a (unite : 12)
type.variable b (unite : 4)

[math a + b]
[math a - b]
[math a * b]
[math a / b]
[math a ** 2]
[math (a + b) * (a - b)]
```

Output:

```
Numbers
16
8
48
3
144
128
```

Budget used: 7 / 500 ✅

---

Example 3 — If/Else with Input (age.tify)

```tinyf
show[14]("Enter your age")
type.variable user_age (unite : 0)
[handle[10](user_age)]

if user_age (greater) 24:
    show[5]("Good")
but_if user_age (less) 24:
    show[3]("Bad")
else_try:
    show[7]("Nothing")
```

Sample run (user types 30):

```
Enter your age
30
Good
```

Sample run (user types 18):

```
Enter your age
18
Bad
```

Sample run (user types 24):

```
Enter your age
24
Nothing
```

Budget used: 14 + 5 + 3 + 7 = 29 / 500 ✅

---

Example 4 — Addition Calculator (calc.tify)

```tinyf
show[10]("ADDITION")
type.variable a (unite : 0)
[handle[10](a)]
type.variable b (unite : 0)
[handle[10](b)]
show[10]("Result:")
[math a + b]
```

Sample run (user types 5 then 7):

```
ADDITION
5
7
Result:
12
```

Budget used: 10 + 10 = 20 / 500 ✅

---

Example 5 — Nested Conditionals (grade.tify)

```tinyf
type.variable score (unite : 0)
[handle[10](score)]

if score (greater_equal) 90:
    show[3]("A")
but_if score (greater_equal) 80:
    show[3]("B")
but_if score (greater_equal) 70:
    show[3]("C")
else_try:
    show[1]("F")
```

Sample run (user types 85):

```
85
B
```

Budget used: 3 + 3 + 3 + 1 = 10 / 500 ✅

---

Quick Tips

· Always declare with an initial value. type.variable x (unite : 0) — there's no empty declaration.
· Bracket your handles. It's [handle[10](x)], not handle[10](x).
· Indent with 4 spaces or 1 tab consistently — mixing within one line is malformed syntax.
· Budget first, code second. Sketch all your show[N] calls and sum the Ns; if the total exceeds 500, redesign.
· Only show prints arbitrary text. Numeric variables print via [math var]. String variables can be compared in if but never printed.
