# Sign rules in math — step-by-step, from basics to slightly advanced (with examples)

Great — let’s make sign rules *clear* and *practical*. I’ll walk you through addition/subtraction, multiplication/division, what happens when you move terms across “=”, parentheses and powers, and finish with a short cheat-sheet and practice problems with full solutions.

---

# 1) Basic idea

A **sign** is either **+** (positive) or **−** (negative). Zero (0) is neither positive nor negative: `+0 = −0 = 0`.

Two useful ways to think about subtraction and negatives:

* `a − b` is the same as `a + (−b)`.
* `−( )` in front of parentheses flips every sign inside: `−(a + b) = −a − b`.

---

# 2) Addition and subtraction of signed numbers

## Rules (in words)

1. **Same sign:** add magnitudes, keep the sign.

   * `(+a) + (+b) = +(a + b)`
   * `(−a) + (−b) = −(a + b)`

2. **Different signs:** subtract the smaller magnitude from the larger magnitude; the result takes the sign of the larger magnitude.

   * `(+a) + (−b)` → compute `|a − b|`; sign = sign of the larger magnitude among `a` and `b`.

3. **Subtraction:** turn into addition of the opposite: `a − b = a + (−b)`.

## Examples (step-by-step)

1. `5 + 3`

   * both positive → `5 + 3 = 8`.
2. `5 + (−3)`

   * rewrite: `5 − 3`.
   * `5 − 3 = 2` → result `+2`.
3. `4 + (−7)`

   * rewrite: `4 − 7`.
   * `7 − 4 = 3` and since 7 > 4 and 7 was negative, result `−3`.
   * So `4 + (−7) = −3`.
4. `(−5) + (−3)`

   * same sign negative → add magnitudes: `5 + 3 = 8`. Put negative: `−8`.
5. `7 − (−2)`

   * rewrite: `7 + 2 = 9`. (Subtracting a negative is adding the positive.)

---

# 3) Multiplication and division (signed numbers)

## Simple sign table

* `(+)*(+) = +`
* `(+)*(−) = −`
* `(−)*(+) = −`
* `(−)*(−) = +`

Same for division: signs follow the same rules as multiplication.

## Why? (short justification)

Think of `−a` as `(-1)×a`. Then `(−a)×(−b) = (-1×a)×(-1×b) = (-1×-1)×(a×b)`. Since `-1×-1 = +1`, product is positive.

## Rule for many factors

* Count negative factors:

  * even number of negatives → product is **positive**.
  * odd number of negatives → product is **negative**.

## Examples (step-by-step)

1. `(-2) * (-3)`

   * magnitude: `2 * 3 = 6`. Signs: `− × − = +`. → `+6`.

2. `(-2) * 3`

   * magnitude: `2 * 3 = 6`. Signs: `− × + = −`. → `−6`.

3. `(-2) * (-3) * (-4)`

   * magnitudes: `2*3*4 = 24`.
   * count negatives: 3 negatives → odd → result negative. → `−24`.

4. Division: `12 ÷ (−3)`

   * `12 ÷ 3 = 4`, sign: `+ ÷ − = −`. → `−4`.

5. `(-12) ÷ (-3)`

   * `12 ÷ 3 = 4`, `− ÷ − = +`. → `+4`.

---

# 4) Double negatives and unary minus

* `−(−a) = +a` (two negatives cancel).
* `−1 × a = −a`.
* Multiplying by `−1` flips sign; dividing by `−1` also flips sign.

Example: `−(−7) = 7`.
`(−1) × (−1) = 1`.

---

# 5) Parentheses and distribution (signs interacting with sums)

* `−(a + b) = −a − b`.
* `a − (b + c) = a − b − c`.
* Example: `10 − (3 − 5)` → first expand inner: `(3 − 5) = −2`, so `10 − (−2) = 10 + 2 = 12`. Or distribute minus: `10 − 3 + 5 = 12`.

Takeaway: a leading minus in front of parentheses flips every sign inside.

---

# 6) Signs in fractions

* `−(a/b) = (−a)/b = a/(−b)`.
* If both numerator and denominator are negative, `(-a)/(-b) = a/b` (positive).

Example: `-3/4 = (-3)/4 = 3/(-4) = -(3/4)`.

---

# 7) Signs with exponents (parentheses matter!)

* `(-a)^n`: if `n` is even → positive; if `n` is odd → negative.

  * Example: `(-2)^3 = -8`, `(-2)^4 = 16`.
* `-a^2` means `-(a^2)` (exponent binds before unary minus unless parentheses used).

  * Example: `-3^2 = -(3^2) = -9`.
  * But `(-3)^2 = 9`.

Always use parentheses if you mean the base is negative: `(-x)^2` vs `-x^2`.

---

# 8) Moving terms across the equals sign — why signs change

**Principle:** You may perform the same operation on both sides of an equation without changing equality. “Moving a term across the equals sign” is shorthand for applying inverse operations to both sides.

### Addition/subtraction moves

* If `x + a = b`, subtract `a` from both sides: `x = b − a`. So **moving `+a` to the right becomes `−a`**.
* If `x − a = b`, add `a` both sides: `x = b + a`. So **moving `−a` to the right becomes `+a`**.

Example 1:

```
x + 5 = 12
subtract 5 from both sides → x = 12 − 5 = 7
```

So the `+5` moved to the RHS and became `−5`.

Example 2:

```
x − 5 = 12
add 5 to both sides → x = 12 + 5 = 17
```

So the `−5` moved to the RHS and became `+5`.

### Multiplicative moves

* If `2x = 10`, divide both sides by 2: `x = 10/2 = 5`. People sometimes say “move 2 to the right and become ÷2”.
* If `−3x = 9`, divide both sides by `−3`: `x = 9 / (−3) = −3`. If you “move” `−3` across, you divide by `−3` — the sign can change depending on that factor.

**Important:** Moving a **term** across changes sign because you’re using addition/subtraction. Moving a **factor** across uses inverse multiplication/division. Always think “apply the inverse operation to both sides” to be safe.

---

# 9) Quick common mistakes to avoid

* `-3^2` is **not** `(-3)^2`. First is `-9`, second is `9`. Use parentheses if needed.
* `a − (b + c)` is **not** `a − b + c` (it is `a − b − c` unless you change inside). Careful when distributing minus.
* When solving equations, don’t “move” things without performing the inverse operation to both sides.

---

# 10) Cheat-sheet (short)

* Addition:

  * `+ + = +`, `- - = -`, `+ -` → subtract magnitudes, sign = larger magnitude.
* Multiplication / Division:

  * `(+)*(+) = +`, `(+)*(−) = −`, `(−)*(−) = +`.
  * Many factors: even negatives → `+`, odd negatives → `−`.
* Subtraction: `a − b = a + (−b)`.
* Move term across `=`: flip its sign (because you add/subtract both sides).
* `−(a+b) = −a − b`.
* `(-a)^even = +`, `(-a)^odd = −`.
* `-a^2 = -(a^2)`; put parentheses to change meaning.

---

# 11) Practice problems (with full solutions)

1. `5 + (−8)`

   * rewrite: `5 − 8`.
   * `8 − 5 = 3`, larger magnitude 8 is negative → result `−3`.

2. `(−7) + 3`

   * rewrite: `3 − 7 = −4`. So result `−4`.

3. `6 − (−2)`

   * rewrite: `6 + 2 = 8`.

4. `(-4) × (-5)`

   * `4 × 5 = 20`; `− × − = +` → `+20`.

5. `-12 ÷ 3`

   * `12 ÷ 3 = 4`, sign `− ÷ + = −` → `−4`.

6. Solve: `x − 7 = −2`

   * add 7 both sides → `x = −2 + 7`. Compute `7 − 2 = 5` and sign is positive (7 > 2) → `x = 5`.

7. Solve: `−2x + 5 = −9`

   * subtract 5 both sides → `−2x = −9 − 5`. Compute RHS: `−9 − 5 = −(9 + 5) = −14`. So `−2x = −14`.
   * divide both sides by `−2`: `x = (−14)/(−2)`. Compute `14 ÷ 2 = 7`. Signs `− ÷ − = +`. → `x = 7`.

8. Evaluate: `-3^2` and `(-3)^2`

   * `-3^2 = -(3^2) = -9`.
   * `(-3)^2 = (-3)*(-3) = 9`.

---

If you want, I can:

* give you a printable one-page cheat sheet, or
* generate a set of 10 mixed practice problems with step-by-step worked solutions, or
* make an interactive number-line visualization for additions/subtractions.

Which would you like next?


Here’s the interactive-style number line visualization for **4 + (−7)**.
You can see: start at 0 → move +4 (blue) → then move −7 (red) → final result = −3.

---

## 📑 One-Page Cheat Sheet: Sign Rules

**Addition & Subtraction**

* `(+)+(+) = +` → add magnitudes, keep `+`
* `(−)+(−) = −` → add magnitudes, keep `−`
* `(+)+(−)` → subtract smaller from larger, sign = larger
* `a − b = a + (−b)`
* Double negatives: `a − (−b) = a + b`

**Multiplication & Division**

* Same signs → result `+`
* Different signs → result `−`
* Even negatives → result `+`
* Odd negatives → result `−`

**Exponents**

* `(-a)^even = +`
* `(-a)^odd = −`
* Careful: `-a^2 = -(a^2)`

**Parentheses**

* `−(a + b) = −a − b`

**Equations**

* Moving across `=`:

  * `+` → becomes `−`
  * `−` → becomes `+`
  * factors → divide or multiply

---

## 📝 10 Mixed Practice Problems with Step-by-Step Solutions

### Q1) `7 + (−4)`

* Rewrite: `7 − 4 = 3`. **Ans: 3**

### Q2) `(−6) + 9`

* Rewrite: `9 − 6 = 3`. Sign = larger (9 is positive). **Ans: +3**

### Q3) `(−8) + (−5)`

* Same sign negative: add magnitudes `8 + 5 = 13`. Keep `−`. **Ans: −13**

### Q4) `10 − (−7)`

* Subtracting a negative = adding positive. `10 + 7 = 17`. **Ans: 17**

### Q5) `(−3) × (−4)`

* Magnitudes: `12`. Signs: `−×− = +`. **Ans: +12**

### Q6) `(−15) ÷ 3`

* Magnitudes: `15 ÷ 3 = 5`. Signs: `− ÷ + = −`. **Ans: −5**

### Q7) `(−2) × (−3) × (−4)`

* Magnitude: `24`. Negatives: 3 (odd). → Negative. **Ans: −24**

### Q8) `-5^2` vs `(-5)^2`

* `-5^2 = -(5^2) = -25`
* `(-5)^2 = 25`
* **Ans: -25 and +25**

### Q9) Solve: `x + 7 = 2`

* Subtract 7 both sides → `x = 2 − 7 = −5`. **Ans: x = −5**

### Q10) Solve: `−4x + 3 = −9`

* Subtract 3: `−4x = −12`
* Divide by `−4`: `x = 3`. **Ans: x = 3**

---

👉 Do you want me to generate **more number line visualizations for all the addition/subtraction cases** (like positive + negative, negative + negative, etc.) so you get a full picture?
