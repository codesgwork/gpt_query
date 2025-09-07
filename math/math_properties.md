# Complete guide — Mathematical _properties_ from school level → advanced

Nice — this is going to be a long, useful map. I’ll move from basic arithmetic/algebra properties you meet in school up through higher-level properties used in algebra, analysis, topology, linear algebra, number theory, probability and beyond. For **every** property I’ll give: **definition**, a short **conceptual explanation**, a **school-level example (step-by-step)** and an **advanced example / application**. I’ve grouped related properties so you can navigate easily.

---

## How to use this guide

- Read top → down for a gentle progression.
- If you want exercises or a printable summary for selected sections, tell me which ones and I’ll produce targeted practice problems and short cheat-sheets.
- You asked for **no canvas** — done.

---

# 1. Elementary arithmetic & basic algebraic properties

**Closure**

- **Definition:** A set $S$ is _closed_ under an operation $\star$ if for every $a,b\in S$, $a\star b \in S$.
- **Concept:** Performing the operation never leaves the set.
- **School example:** Integers $\mathbb Z$ are closed under addition: $2+3=5\in\mathbb Z$. They are **not** closed under division: $1\div 2=0.5\notin\mathbb Z$. Step: take two elements, apply operation, check membership.
- **Advanced example:** Polynomials with real coefficients are closed under differentiation? No: derivative of a polynomial is still a polynomial → yes, closed. Vector subspaces are closed under addition and scalar multiplication.

---

**Commutative property**

- **Definition:** $a\star b = b\star a$ for all $a,b$.
- **Concept:** Order doesn’t matter.
- **School example:** Addition of numbers: $4+7=7+4=11$.
- **Advanced example:** Multiplication of $n\times n$ matrices is **not** generally commutative: find matrices $A,B$ where $AB\ne BA$. (Permutation groups, operators in quantum mechanics, etc.)

---

**Associative property**

- **Definition:** $(a\star b)\star c = a\star(b\star c)$.
- **Concept:** Parentheses can be moved without changing result.
- **School example:** $(1+2)+3 = 1+(2+3)$ both equal 6.
- **Advanced example:** Matrix multiplication is associative: $(AB)C = A(BC)$ — important for composing linear maps.

---

**Distributive property**

- **Definition:** $a\cdot (b+c) = a\cdot b + a\cdot c$.
- **Concept:** Multiplication distributes over addition (left and right).
- **School example:** $2(3+4)=2\cdot3+2\cdot4\Rightarrow 2\cdot7=6+8\Rightarrow 14=14$.
- **Advanced example:** In rings and algebras, distributivity links two operations — critical for expansion/factoring and for defining ring structures.

---

**Identity element**

- **Definition:** An element $e$ such that $e\star a = a\star e = a$ for all $a$.
- **Concept:** Does nothing to other elements under the operation.
- **School example:** Additive identity $0$: $a+0=a$. Multiplicative identity $1$: $a\cdot1=a$.
- **Advanced example:** Identity matrix $I$ is identity for matrix multiplication: $IA=A$.

---

**Inverse element**

- **Definition:** For $a$, an element $b$ with $a\star b = b\star a = e$ (identity).
- **Concept:** “Undo” the operation.
- **School example:** Additive inverse of $5$ is $-5$ because $5+(-5)=0$. Multiplicative inverse of $5$ is $1/5$ because $5\cdot(1/5)=1$.
- **Advanced example:** In a field every nonzero element has a multiplicative inverse; in the integers $\mathbb Z$, only $1$ and $-1$ have multiplicative inverses inside $\mathbb Z$.

---

**Zero property of multiplication**

- **Definition:** $a\cdot 0 = 0$ for any $a$.
- **Concept & example:** Multiply by 0 gives 0; useful for solving equations and factoring.

---

**Cancellation property**

- **Definition:** If $a\neq 0$ and $a b = a c$ then $b=c$. (Holds if no zero divisors.)
- **School example:** From $3x = 3y$, divide by 3 to get $x=y$.
- **Advanced example / caution:** In $\mathbb Z_6$ (integers mod 6) cancellation can fail because of zero divisors: $2\cdot 3 \equiv 2\cdot 0 \pmod{6}$ but $3\not\equiv 0$.

---

**Idempotent**

- **Definition:** $a\star a = a$.
- **School example:** For boolean OR: $A\vee A = A$.
- **Advanced example:** Projection matrix $P$ with $P^2 = P$.

---

**Nilpotent**

- **Definition:** An element $x$ with $x^k = 0$ for some positive integer $k$.
- **School example:** Nilpotent rarely appears in school algebra; matrix example: $N=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ has $N^2=0$.
- **Advanced application:** Nilpotent operators appear in Jordan normal forms.

---

# 2. Properties of relations & orderings

**Reflexive**

- **Definition:** Relation $R$ on set $S$ is reflexive if $(a,a)\in R$ for all $a\in S$.
- **Example:** Equality $=$ is reflexive: $a=a$.

**Symmetric**

- **Definition:** If $(a,b)\in R$ implies $(b,a)\in R$.
- **Example:** “Is sibling of” is symmetric.

**Antisymmetric**

- **Definition:** If $(a,b)\in R$ and $(b,a)\in R$ implies $a=b$.
- **Example:** The divisibility relation on positive integers: if $a|b$ and $b|a$ then $a=b$.

**Transitive**

- **Definition:** If $(a,b)\in R$ and $(b,c)\in R$ then $(a,c)\in R$.
- **Example:** “Is ancestor of” is transitive.

**Equivalence relation**

- **Definition:** Reflexive + symmetric + transitive.
- **School example:** Congruence modulo $n$: $a\equiv b\pmod n$.
- **Advanced concept:** Equivalence classes partition a set (e.g., $\mathbb Z$ partitioned into residue classes mod $n$).

**Partial order / Total (linear) order**

- **Definition:** Partial order = reflexive + antisymmetric + transitive. Total order also has comparability: for any $a,b$, $a\le b$ or $b\le a$.
- **Example:** $\le$ on real numbers is a total order; divisibility on integers is a partial order.

**Trichotomy (for real numbers)**

- **Definition:** For reals $a,b$, exactly one is true: $a<b$, $a=b$, or $a>b$. This fails in partial orders.

---

# 3. Properties of functions

**Injective (one-to-one)**

- **Definition:** $f(x_1)=f(x_2)\Rightarrow x_1=x_2$.
- **School example:** $f(x)=2x$ on $\mathbb R$ is injective because $2x_1=2x_2\Rightarrow x_1=x_2$.
- **Advanced:** Restriction of $x^2$ to $[0,\infty)$ is injective.

**Surjective (onto)**

- **Definition:** For every $y$ in codomain, $\exists x$ with $f(x)=y$.
- **School example:** $f(x)=x^3$ maps $\mathbb R\to\mathbb R$ surjectively.
- **Advanced:** Polynomial of odd degree with real coefficients is surjective to $\mathbb R$.

**Bijective**

- **Definition:** Both injective and surjective. Then inverse function exists.
- **Example:** $f(x)=x+5$ on $\mathbb R$ is bijective; inverse $f^{-1}(y)=y-5$.

**Composition properties**

- Composition of injective functions is injective; same for surjective and bijective.

**Monotonicity**

- **Definition:** Increasing / decreasing (strict vs non-strict).
- **School example:** $f(x)=x^3$ is strictly increasing on $\mathbb R$.
- **Advanced:** Monotone functions have at most countably many discontinuities; monotone convergence ideas matter in analysis.

**Even / Odd functions**

- Even: $f(-x)=f(x)$ (cos). Odd: $f(-x)=-f(x)$ (sin). Decompose any $f$ as $f_{\text{even}} + f_{\text{odd}}$.

**Periodicity**

- **Definition:** $f(x+T)=f(x)$ for some $T>0$. Example: $\sin(x)$ with period $2\pi$.

---

# 4. Algebraic structures — groups, rings, fields, modules

**Group axioms** (structure property: closure, associativity, identity, inverses)

- **Example (school):** $(\mathbb Z,+)$ is a group (abelian).
- **Advanced example:** Symmetric group $S_n$ (permutations) is a non-abelian finite group; group properties underpin symmetry and Galois theory.

**Abelian group** = commutative group. $(\mathbb R,+)$ is abelian.

**Semigroup** = associative binary operation + closure.

**Monoid** = semigroup + identity.

**Ring**

- **Definition:** Set with two operations $+$ and $\cdot$ where $(R,+)$ is an abelian group, multiplication is associative, and multiplication distributes over addition. Often also has multiplicative identity $1$.
- **Example:** Integers $\mathbb Z$.

**Commutative ring**: multiplication commutes (like $\mathbb Z$). **Noncommutative rings** include matrix rings.

**Integral domain**

- **Definition:** Commutative ring with unity and **no zero divisors** (if $ab=0\Rightarrow a=0$ or $b=0$).
- **Example:** $\mathbb Z$, $\mathbb Q$. $\mathbb Z_n$ is an integral domain iff $n$ is prime.

**Field**

- **Definition:** Commutative ring where every nonzero element has a multiplicative inverse.
- **Examples:** $\mathbb Q,\mathbb R,\mathbb C$, finite fields $\mathbb F_p$ (prime $p$). Fundamental in linear algebra and algebraic geometry.

**Division ring / skew field**

- Every nonzero element has inverse but multiplication might be noncommutative (example: quaternions).

**Vector space axioms (linearity properties)**

- Vector space over field $F$: closure under vector addition and scalar multiplication, associativity, distributivity $a(u+v)=au+av$, etc. **Linearity**: linear maps preserve addition and scalar multiplication.

---

# 5. Number theory properties

**Divisibility** $a\mid b$

- **Definition:** There exists integer $k$ with $b=ak$.
- **Example:** $3\mid 12$ because $12=3\cdot4$.

**gcd and lcm** — greatest common divisor, least common multiple. Euclidean algorithm is step-by-step method to compute gcd.

**Coprime (relatively prime)**

- **Definition:** $\gcd(a,b)=1$.
- **Example:** $8$ and $15$ are coprime.

**Prime and composite**

- **Definition:** Prime: integer $>1$ with no positive divisors besides 1 and itself.
- **Fundamental theorem of arithmetic:** Every integer $>1$ factors uniquely into primes (order ignored). Very important algebraic property.

**Multiplicative arithmetic functions**

- **Definition:** $f(ab)=f(a)f(b)$ when $\gcd(a,b)=1$. Example: Euler's totient $\varphi(n)$ is multiplicative.
- **Application:** Dirichlet convolution / multiplicative number theory.

**Modulo congruence properties**

- **Rules:** If $a\equiv b\pmod n$ and $c\equiv d\pmod n$ then $a\pm c\equiv b\pm d$ and $ac\equiv bd\pmod n$.
- **Advanced:** Chinese Remainder Theorem gives existence/uniqueness of solutions when moduli are coprime.

---

# 6. Linear algebra matrix & vector properties

**Linearity (of maps / transformations)**

- **Definition:** $T(u+v)=T(u)+T(v)$, $T(\alpha v)=\alpha T(v)$.
- **School example:** Matrix multiplication $A(x+y)=Ax+Ay$.
- **Advanced:** Linear operators, eigenanalysis.

**Linear independence / basis / dimension**

- **Definition:** Vectors are independent if no nontrivial linear combination gives zero. A basis is a maximal independent set. Dimension counts basis vectors.
- **Application:** Coordinate representations and solving linear systems.

**Rank / nullity (Rank–Nullity theorem)**

- **Statement:** $\text{dim}(\text{Im }A) + \text{dim}(\ker A) = n$ for linear map $A: \mathbb R^n\to\mathbb R^m$.

**Invertible (nonsingular) matrix**

- **Property:** Exists $A^{-1}$ with $AA^{-1}=I$. Equivalent to $\det(A)\ne0$.

**Symmetric / skew-symmetric matrices**

- **Definition:** $A^T=A$ (symmetric) or $A^T = -A$ (skew). Symmetric real matrices have real eigenvalues and orthogonal eigenvectors (spectral theorem).

**Orthogonal / Unitary matrices**

- **Property:** $Q^TQ=I$ (orthogonal) or $U^*U=I$ (unitary). Preserve inner products and lengths.

**Positive-definite matrices**

- **Definition:** $x^T A x >0$ for all nonzero $x$. Important in optimization and quadratic forms.

**Diagonalizable / normal matrices**

- **Definition:** $A$ is diagonalizable if $A = S\Lambda S^{-1}$. Normal matrices $A A^* = A^*A$ have orthonormal eigenbasis.

**Idempotent matrix**

- **Definition:** $P^2=P$. Represents projection onto subspace.

**Spectral properties** (eigenvalues/eigenvectors) — fundamental property of linear operators.

---

# 7. Analysis — limits, continuity, convergence

**Limit linearity & algebra of limits**

- $\lim (af_n + bg_n) = a\lim f_n + b\lim g_n$ when the limits exist.
- **Example:** $\lim_{x\to 2} (3x+4) = 3\cdot2+4 = 10$.

**Continuity (ε–δ definition)**

- **Definition:** $f$ continuous at $a$ if $\forall \varepsilon>0,\ \exists\ \delta>0$ such that $|x-a|<\delta \Rightarrow |f(x)-f(a)|<\varepsilon$.
- **School example:** Polynomials are continuous everywhere.
- **Advanced note:** Continuity preserves limits of sequences; composition of continuous functions is continuous.

**Uniform continuity**

- **Definition:** One $\delta$ works for all points in domain for each $\varepsilon$.
- **Example:** $f(x)=x^2$ is continuous on $\mathbb R$ but **not** uniformly continuous on $\mathbb R$; it is uniformly continuous on any bounded interval.

**Differentiability**

- **Definition:** $f$ differentiable at $a$ if $f'(a)=\lim_{h\to0}\frac{f(a+h)-f(a)}{h}$ exists. Differentiability implies local linear approximation.
- **Example:** $f(x)=x^2$, compute derivative: $\lim_{h\to0}\frac{(a+h)^2-a^2}{h}=\lim_{h\to0}\frac{2ah+h^2}{h}=2a$.

**Integrability (Riemann / Lebesgue)**

- **Property:** Integrable functions allow area calculation. Lebesgue integrability is stronger and handles limit operations well (monotone / dominated convergence theorems).

**Cauchy sequences & completeness**

- **Definition:** Sequence is Cauchy if elements get arbitrarily close; a space is complete if every Cauchy sequence converges in the space.
- **Example:** $\mathbb Q$ is not complete (sequence approximating $\sqrt2$ is Cauchy in $\mathbb Q$ but limit not rational). $\mathbb R$ is complete.

**Absolute vs conditional convergence (series)**

- **Definition:** $\sum a_n$ converges absolutely if $\sum |a_n|$ converges. Absolute convergence implies convergence.
- **Example:** Alternating harmonic series converges conditionally, but harmonic series diverges.

---

# 8. Metric spaces & topology properties

**Metric axioms** (a property set for a distance $d$)

1. $d(x,y)\ge 0$ (non-negativity)
2. $d(x,y)=0\iff x=y$ (identity of indiscernibles)
3. $d(x,y)=d(y,x)$ (symmetry)
4. Triangle inequality: $d(x,z)\le d(x,y)+d(y,z)$.

- **Application:** All subsequent topology notions (open sets, convergence) come from metrics.

**Open and closed sets**

- **Definition:** Open: every point has a ball inside the set. Closed: complement of open set. Many sets can be both/neither.

**Compactness**

- **Definition:** Every open cover has a finite subcover. On $\mathbb R^n$, Heine–Borel: compact ⇔ closed and bounded.
- **School example:** $[0,1]$ is compact. $(0,1)$ is not (it’s bounded but not closed).

**Connectedness**

- **Definition:** Cannot be split into two nonempty separated open sets. Intervals in $\mathbb R$ are connected.

**Hausdorff (T2) property**

- **Definition:** Distinct points have disjoint neighborhoods — many spaces of interest (metric spaces) are Hausdorff.

---

# 9. Measure & probability properties

**σ-additivity (countable additivity)**

- **Definition:** For disjoint measurable sets $A_i$, $\mu\big(\bigcup_{i} A_i\big) = \sum_i \mu(A_i)$.
- **Application:** Core axiom of measure theory; probability measure is a measure with total mass 1.

**Measurability**

- Functions or sets satisfying the rules to be integrable/measureable.

**Probability additivity**

- For events $A,B$: $P(A\cup B)=P(A)+P(B)-P(A\cap B)$. For disjoint events simplifies to sum.

**Independence**

- $P(A\cap B)=P(A)P(B)$. Independence has algebraic consequences in expectation and variance formulas.

**Linearity of expectation**

- $E[aX+bY]=aE[X]+bE[Y]$ always holds (no independence needed!). Very useful.

**Variance properties**

- $\mathrm{Var}(aX)=a^2\mathrm{Var}(X)$. $\mathrm{Var}(X+Y)=\mathrm{Var}(X)+\mathrm{Var}(Y)+2\mathrm{Cov}(X,Y)$. If independent $\mathrm{Cov}=0$.

---

# 10. Misc advanced properties & theorems worth knowing

**Archimedean property** (of $\mathbb R$)

- **Definition:** For any real $x$, $\exists n\in\mathbb N$ with $n>x$. Ensures no infinite/small positive real behaves like an integer.

**Well-ordering principle**

- **Definition:** Every nonempty subset of $\mathbb N$ has a least element. Equivalent to induction, fundamental in proofs by minimal counterexample.

**Density of rationals/irrationals**

- **Property:** Between any two reals there exists a rational (and an irrational). Useful constructing approximations and proofs.

**Completeness (least upper bound property)**

- **Definition:** Every nonempty set bounded above has a least upper bound (supremum). Equivalent characterization of $\mathbb R$.

**Convexity**

- **Definition:** Set $C$ is convex if for $x,y\in C$ and $t\in[0,1]$, $tx+(1-t)y\in C$. Convex functions satisfy $f(tx+(1-t)y)\le tf(x)+(1-t)f(y)$. Central in optimization.

**Lipschitz continuity**

- **Definition:** $|f(x)-f(y)|\le L|x-y|$ for all $x,y$. Stronger than uniform continuity, used in differential equations.

**Universal / categorical properties** (advanced algebra)

- **Idea:** Universal properties characterize objects by maps to/from them rather than elementwise structure (product, coproduct, limits). Fundamental in category theory and modern algebra.

---

# Example walkthroughs (step-by-step) — three useful demonstrations

### A. Cancellation fails in $\mathbb Z_6$ (mod 6)

1. In $\mathbb Z_6$, compute $2\cdot 3 \equiv 6 \equiv 0 \pmod 6$.
2. Also $2\cdot 0 \equiv 0$. So $2\cdot 3 \equiv 2\cdot 0$.
3. But $3\not\equiv 0$ mod 6. So we cannot cancel factor 2. Reason: 2 is a zero divisor in $\mathbb Z_6$.

### B. Show $x^2$ not injective on $\mathbb R$ but injective on $[0,\infty)$

1. On $\mathbb R$, take $x_1=2$, $x_2=-2$. Then $x_1^2=4=x_2^2$ but $x_1\ne x_2$. So not injective.
2. Restrict domain to $[0,\infty)$. If $x_1^2=x_2^2$ with $x_1,x_2\ge0$, then $|x_1|=|x_2|$ gives $x_1=x_2$. So injective there.

### C. Continuity (ε–δ) for $f(x)=2x$ at $a$

1. Want: for given $\varepsilon>0$, find $\delta>0$ so $|x-a|<\delta\Rightarrow |2x-2a|<\varepsilon$.
2. Note $|2x-2a|=2|x-a|$. Choose $\delta=\varepsilon/2$. Then $|x-a|<\delta\Rightarrow 2|x-a|<2\delta=\varepsilon$. So continuous.

---

# Quick cheat-sheet (super-compact)

- **Algebra basics:** closure, commutative, associative, distributive, identity, inverse, cancellation, idempotent, nilpotent.
- **Relations:** reflexive, symmetric, antisymmetric, transitive → equivalence/partial order.
- **Functions:** injective, surjective, bijective, monotone, periodic, even/odd.
- **Structures:** group, abelian, ring, integral domain, field, vector space, module.
- **Linear algebra:** linearity, invertible, rank/nullity, eigenstuff, orthogonality, diagonalizable, positive-definite.
- **Analysis:** limit rules, continuity (ε–δ), uniform continuity, differentiability, integrability, convergence types, Cauchy/completeness.
- **Topology/metric:** metric axioms, open/closed, compactness, connectedness, Hausdorff.
- **Measure/probability:** σ-additivity, independence, linearity of expectation.
- **Number theory:** divisibility, gcd, primes, unique factorization, modular arithmetic, multiplicative functions.
- **Advanced:** Archimedean, well-ordering, density, completeness, convexity, Lipschitz, universal properties.

---

# Want exercises or deeper examples?

I can:

- Give practice problems (easy→hard) for any of these properties.
- Prepare worked proofs (e.g., show uniqueness of additive identity, proof of cancellation in integral domains, prove Heine–Borel in $\mathbb R^n$ sketch).
- Produce quick reference one-page cheat-sheets for a chosen section (e.g., “Algebraic structures” or “Real analysis”).

Tell me which section you’d like the practice or a printable cheat-sheet for — or I can start with a short quiz of 10 questions (mix of recognition and short proofs) to test and reinforce what you’ve read. Which would you like next?
