Nice — let’s build the whole number system from playground level up to the deep stuff (transcendental numbers), step-by-step, with lots of worked examples. I’ll keep each idea simple, then explain a bit more for advanced aptitude questions. Ready? 🚀

---

# Number System — Quick map

Think of the number system as a set of nested boxes:

- **Natural numbers** ⊂ **Whole numbers** ⊂ **Integers** ⊂ **Rational numbers** ∪ **Irrational numbers** = **Real numbers** ⊂ **Complex numbers**
- **Algebraic numbers** ⊂ **All numbers**; **Transcendental numbers** = numbers that are **not** algebraic

We’ll open each box, one at a time, from very simple to advanced.

---

# 1. Numerals & Place Value (the foundation)

What a numeral is: digits (0–9) put together to show a number.

**Decimal (base-10) place value:**
Take 352 as an example. Each digit represents:

1. 3 is in the hundreds place → 3 × 100 = 300
2. 5 is in the tens place → 5 × 10 = 50
3. 2 is in the ones place → 2 × 1 = 2
   Sum: 300 + 50 + 2 = **352**

**Other bases (common in aptitude & CS):**

- **Binary (base-2)** digits: 0,1. Example: `1101₂` = 1×8 + 1×4 + 0×2 + 1×1 = **13₁₀**
- **Octal (base-8)** digits: 0–7. Example: `57₈` = 5×8 + 7 = **47₁₀**
- **Hexadecimal (base-16)** digits: 0–9, A–F (A=10). Example: `2F₁₆` = 2×16 + 15 = **47₁₀**

**Convert decimal 45 to binary (step-by-step):**
45 ÷ 2 = 22 remainder 1 → LSB = 1
22 ÷ 2 = 11 remainder 0 → next = 0
11 ÷ 2 = 5 remainder 1 → next = 1
5 ÷ 2 = 2 remainder 1 → next = 1
2 ÷ 2 = 1 remainder 0 → next = 0
1 ÷ 2 = 0 remainder 1 → MSB = 1
Read remainders upward: `101101₂` = 45.

---

# 2. Natural Numbers, Whole Numbers, Integers

**Natural numbers (N):** 1, 2, 3, 4... (used for counting). Some texts include 0; check context.

**Whole numbers (W):** 0, 1, 2, 3, ...

**Integers (Z):** ..., −3, −2, −1, 0, 1, 2, 3, ... (adds negatives)

**Number line:** places every integer evenly spaced — helps visualize order, distance, absolute value.

**Example:** Which is bigger: −2 or −5? −2 is bigger because it is to the right on the number line.

---

# 3. Even, Odd, Consecutive Numbers

**Even:** divisible by 2 (e.g., 4, 12, −6). Form: 2k.
**Odd:** not divisible by 2 (e.g., 3, 15, −1). Form: 2k+1.

**Consecutive numbers:** numbers that follow one another: e.g., 5, 6, 7 are consecutive. Consecutive even numbers: 2, 4, 6.

**Aptitude trick:** sum of two consecutive integers is odd (k + (k+1) = 2k+1).

---

# 4. Prime and Composite Numbers

**Prime number:** positive integer > 1 with exactly two positive divisors: 1 and itself. Examples: 2, 3, 5, 7, 11.

**Composite number:** integer > 1 with more than two divisors. Example: 12 (divisors 1,2,3,4,6,12).

**Special:** 1 is neither prime nor composite.

## How to test if a number n is prime (aptitude-friendly methods)

### A. Trial division up to √n (most used)

If n has a factor > 1 and < n, at least one factor ≤ √n. So test divisibility by primes ≤ √n.

**Example: Is 97 prime?**
√97 ≈ 9.85 → test primes 2,3,5,7. 97 mod 2 ≠ 0; mod 3 ≠ 0; mod 5 ≠ 0; mod 7 ≠ 0 → **97 is prime**.

**Example: Is 221 prime?**
√221 ≈ 14.86 → test primes: 2,3,5,7,11,13.
221 ÷ 13 = 17 exactly → **221 = 13 × 17**, so composite.

### B. Sieve of Eratosthenes (find many primes efficiently)

To list primes ≤ 30:

1. Write numbers 2..30.
2. Cross out multiples of 2 (except 2), then multiples of next un-crossed number 3, etc.
   Remaining: 2,3,5,7,11,13,17,19,23,29.

(Useful for small lists and mental prep.)

### C. Advanced probabilistic tests (for big numbers)

- **Miller-Rabin** — probabilistic, fast (used in programming).
- **AKS** — deterministic polynomial-time (theoretical).

For aptitude you rarely need these; trial division + small tricks suffice.

---

# 5. Prime Factorization (the building block)

Break number into primes. Use for GCD, LCM, divisibility, etc.

**Example: 360 → prime factors**
360 ÷ 2 = 180
180 ÷ 2 = 90
90 ÷ 2 = 45
45 ÷ 3 = 15
15 ÷ 3 = 5
5 ÷ 5 = 1
So 360 = 2³ × 3² × 5

**Prime factorization tree** is a visual way to get there.

---

# 6. GCD (Greatest Common Divisor) and LCM (Least Common Multiple)

## A. GCD by Euclidean algorithm

Find GCD(270, 192):

1. 270 = 192×1 + 78
2. 192 = 78×2 + 36
3. 78 = 36×2 + 6
4. 36 = 6×6 + 0 → stop. GCD = 6.

**Why this works:** remainder sequence decreases until zero; last non-zero remainder divides both.

## B. LCM via GCD

LCM(a,b) = |a×b| / GCD(a,b)

**Example:** find LCM(18, 24). GCD(18,24)=6 → LCM = (18×24)/6 = (432)/6 = **72**.

## C. Using prime factors

Given 360 = 2³·3²·5 and 48 = 2⁴·3¹
GCD = take min powers: 2³·3¹ = 8×3 = 24
LCM = take max powers: 2⁴·3²·5 = 16×9×5 = 720

---

# 7. Co-prime, Perfect numbers, Abundant/Deficient

**Co-prime (relatively prime):** GCD(a,b)=1. Example: 8 and 15 are co-prime.

**Perfect number:** sum of proper divisors equals the number (6: divisors 1,2,3 → sum 6). Next: 28.

**Abundant:** sum of proper divisors > number (12: 1+2+3+4+6=16 > 12).
**Deficient:** sum < number (8: 1+2+4=7 < 8).

---

# 8. Rational Numbers — fractions & decimals

**Definition:** any number expressible as p/q with integers p and q (q ≠ 0).

**Examples:** 1/2, −3/4, 7 (7 = 7/1).

**Decimals:**

- **Terminating decimal:** denominator (in lowest terms) has prime factors only 2 and/or 5.
  Example: 1/8 = 0.125 (terminating).
- **Repeating decimal:** otherwise. Example: 1/3 = 0.333... = 0.\overline{3}.

### Convert repeating decimal to fraction (classic trick)

Convert x = 0.\overline{72} = 0.727272...

1. Let x = 0.727272...
2. Multiply by 100 (because repeat length 2): 100x = 72.727272...
3. Subtract: 100x − x = 72.7272... − 0.7272... → 99x = 72
4. x = 72 / 99 = simplify divide by 9 → 8/11.

**Reducing fractions:** divide numerator & denominator by GCD.

---

# 9. Irrational Numbers

**Definition:** real numbers that cannot be written as p/q. Their decimal expansions are non-terminating and non-repeating.

**Famous examples:** √2, π, e.

### Proof √2 is irrational (simple contradiction)

Assume √2 = a/b with a,b integers in lowest terms (no common factors).
Square both sides: 2 = a²/b² → a² = 2b² → a² is even → a is even (only even squared is even). Let a = 2k.
Then a² = 4k² = 2b² → 2k² = b² → b² even → b even. Now both a and b even → they share factor 2 → contradicts lowest terms. So √2 is irrational.

**Irrationals are “everywhere”**: between any two reals there’s an irrational.

---

# 10. Real Numbers

**Real numbers (R) = rationals ∪ irrationals.** They can be placed on the number line.

**Properties used in aptitude:**

- **Density:** between any two reals there’s a rational AND an irrational.
- **Order:** real numbers can be compared, and intervals described (e.g., (a,b), \[a,b)).
- **Absolute value:** |x| = distance from 0. |−3| = 3.

---

# 11. Complex & Imaginary Numbers

**Imaginary unit:** i where i² = −1.

**Complex number:** a + bi (a = real part, b = imaginary part).

**Arithmetic examples:**

- (2 + 3i) + (1 − 4i) = 3 − i
- (2 + 3i) × (1 − 4i) = 2(1) + 2(−4i) + 3i(1) + 3i(−4i)
  \= 2 − 8i + 3i − 12i² = 2 − 5i − 12(−1) = 2 − 5i + 12 = 14 − 5i

**Modulus (magnitude):** |a + bi| = √(a² + b²). Example: |3 + 4i| = 5.

**Conjugate:** For a + bi, conjugate is a − bi. Multiply a complex number by its conjugate to get a real: (a+bi)(a−bi) = a² + b².

**Polar form & De Moivre (advanced aptitudes):** numbers can be written r(cosθ + i sinθ) or re^{iθ}.

---

# 12. Algebraic vs Transcendental Numbers

**Algebraic number:** root of some non-zero polynomial with integer coefficients.

- Example: √2 solves x² − 2 = 0 → √2 is algebraic.

**Transcendental number:** **not** algebraic (not a root of any polynomial with integer coefficients).

- Famous examples: π and e.

**Simple reason transcentals exist (no deep proof here):**

- Polynomials with integer coefficients are countable (you can list them).
- Real numbers are uncountable (Cantor’s diagonal argument).
- So there are more reals than algebraic numbers → many reals are **not** algebraic → hence transcendental numbers exist.

**Note:** Proving that a specific number is transcendental (e.g., π) is hard — requires advanced theorems (Lindemann–Weierstrass).

---

# 13. Special number sequences & types (often seen in aptitude)

- **Square numbers:** 1,4,9,16,... (n²)
- **Cube numbers:** 1,8,27,... (n³)
- **Triangular numbers:** 1,3,6,10,... (n(n+1)/2)
- **Perfect squares ending digits** patterns, useful in quick checks.
- **Factorials:** n! = n×(n−1)×...×1 — growth is fast (used in counting).

---

# 14. Divisibility Rules (handy in aptitude tests)

Short list and quick examples:

- **2:** last digit even. Example: 274 → yes.
- **3:** sum of digits divisible by 3. 2+7+4 = 13 → no.
- **4:** last two digits divisible by 4. 274 → 74 mod 4 = 2 → no.
- **5:** last digit 0 or 5. 275 → yes.
- **6:** divisible by 2 and 3. 276 is → yes.
- **7:** trickier; one method: double last digit and subtract from remaining truncated number. Example: 203 → 20 − 2×3 = 14 → divisible by 7.
- **8:** last three digits divisible by 8.
- **9:** sum of digits divisible by 9.
- **10:** last digit 0.
- **11:** alternating sum of digits divisible by 11. Example: 2728 → (2−7+2−8) = −11 → divisible by 11.

(Practice these—fast checks save time.)

---

# 15. Modular arithmetic (great for last digits, cycles)

**Meaning:** a ≡ b (mod m) means m divides (a − b).

**Useful pattern:** powers repeat modulo m — use cycle length.

**Example: Last digit of 7¹⁰⁰**

- Look at powers of 7 mod 10: 7¹ = 7, 7² = 49 → 9, 7³ = 63 → 3, 7⁴ → 1 (cycle length 4: 7,9,3,1).
- 100 mod 4 = 0 → corresponds to 4th element = 1 → last digit **1**.

**Example: remainder when 2²⁰ divided by 7** — use modular reduction with cycle.

---

# 16. Useful formulas & shortcuts for aptitude

- Sum of first n natural numbers: $1+2+\dots+n = \dfrac{n(n+1)}{2}$
  Example: n = 10 → sum = 10×11/2 = 55.
- Sum of squares: $1^2 + 2^2 + \dots + n^2 = \dfrac{n(n+1)(2n+1)}{6}$
- Sum of cubes: $1^3 + 2^3 + \dots + n^3 = \left(\dfrac{n(n+1)}{2}\right)^2$
- Arithmetic progression (AP) sum: $S_n = \dfrac{n}{2}(2a + (n-1)d)$
- Geometric progression (GP) sum: $S_n = a \dfrac{1-r^n}{1-r}$ for r≠1
- Product of consecutive integers divisible by factorials: e.g., n(n+1)(n+2) divisible by 3!.

---

# 17. Density, Countability, and Infinity (simple intuition)

- **Integers, rationals** are **countable** (you can list them in a sequence).
- **Real numbers** are **uncountable** (Cantor’s diagonal argument shows no list covers them).
- **Consequence:** “Most” real numbers are irrational and many are transcendental.

Simple metaphor: imagine trying to list all points on a line — you can’t reach them all by finite listing.

---

# 18. Worked Practice Problems (with step-by-step solutions)

1. **Is 391 prime?**
   √391 ≈ 19.78 → test primes 2,3,5,7,11,13,17,19.
   391 ÷ 17 = 23 → 17×23=391 → **composite**.

2. **GCD(48, 180)** via Euclidean:
   180 = 48×3 + 36
   48 = 36×1 + 12
   36 = 12×3 + 0 → GCD = 12.

3. **LCM(48, 180)** = (48×180)/GCD = (8640)/12 = 720.

4. **Convert 0.\overline{36} to fraction**
   x = 0.363636... ; 100x = 36.3636... → subtract → 99x = 36 → x = 36/99 = simplify divide by 9 → 4/11.

5. **Last digit of 3³⁷**
   Powers of 3 mod 10 cycle: 3,9,7,1 (cycle 4). 37 mod 4 = 1 → last digit = 3.

6. **Sum of first 20 natural numbers** = 20×21/2 = 210.

7. **Show √3 is irrational (sketch)** — similar contradiction to √2 proof: assume √3 = a/b etc., leads to both a and b divisible by 3 → contradiction.

---

# 19. Aptitude tips & exam tricks

- Always check divisibility rules before attempting factorization.
- For primality, test up to √n only.
- Use prime factorization for GCD/LCM when numbers aren’t huge.
- For last digits and remainders, use modular arithmetic and cycles.
- Convert repeating decimals by algebra trick.
- Memorize small primes up to 50 (2,3,5,7,11,13,17,19,23,29,31,37,41,43,47) — they appear often.

---

# 20. Quick reference cheat-sheet

- Sum of n numbers: n(n+1)/2
- Sum of squares: n(n+1)(2n+1)/6
- Sum of cubes: \[n(n+1)/2]²
- GCD via Euclid, LCM = |ab|/GCD
- Prime test: trial division to √n
- Rational ↔ repeating or terminating decimal; Irrational ↔ non repeating non terminating
- Complex: a+bi, modulus √(a²+b²)
- Transcendental: not root of any integer-coefficient polynomial (examples π,e)

---

# 21. Where to go next (practice path)

1. Drill divisibility and prime factorization.
2. Practice Euclid’s algorithm (fast mental GCD).
3. Do many last-digit / remainder problems (modular arithmetic).
4. Solve fraction ↔ decimal conversions and repeating-decimal exercises.
5. Read a short intro to complex numbers once comfortable with reals.

---

If you want, I can:

- Create a printable **one-page cheat sheet** with the most important rules and examples.
- Generate **20 practice problems** (beginner → advanced) with step-by-step solutions.
- Make a **progressive lesson plan** for 10 days (daily exercises + concepts).

Which of those would help you most next? (I’ll produce it right away — no waiting.)
