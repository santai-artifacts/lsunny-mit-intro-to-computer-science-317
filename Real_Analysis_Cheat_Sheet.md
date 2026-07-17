# REAL ANALYSIS – ONE SHEET CHEAT SHEET
## MIT 18.100A | Spring 2023

---

## KEY DEFINITIONS

| Concept | Definition |
|---------|-----------|
| **Convergence** | Sequence $(a_n) \to L$ if: for all $\epsilon > 0$, $\exists N$ such that $\|a_n - L\| < \epsilon$ for all $n > N$ |
| **Continuity** | $f$ is continuous at $c$ if: for all $\epsilon > 0$, $\exists \delta > 0$ such that $\|x-c\| < \delta \Rightarrow \|f(x)-f(c)\| < \epsilon$ |
| **Series** | $\sum_{n=1}^{\infty} a_n$ converges if partial sums $S_N = \sum_{n=1}^{N} a_n \to L$ |
| **Differentiable** | $f'(c) = \lim_{h \to 0} \frac{f(c+h)-f(c)}{h}$ exists |
| **Bounded** | $\|a_n\| \leq M$ for all $n$ and some constant $M$ |
| **Cauchy Sequence** | For all $\epsilon > 0$, $\exists N$ such that $\|a_m - a_n\| < \epsilon$ for all $m,n > N$ |

---

## MAJOR THEOREMS

| Theorem | What It Says | When to Use |
|---------|-------------|-----------|
| **Intermediate Value** | Continuous $f$ on $[a,b]$ takes all values between $f(a)$ and $f(b)$ | Proving solutions exist |
| **Extreme Value** | Continuous $f$ on $[a,b]$ attains max and min | Finding extrema |
| **Bolzano-Weierstrass** | Every bounded sequence has convergent subsequence | Extracting convergence |
| **Monotone Convergence** | Bounded monotone sequence converges | Proving convergence directly |
| **Squeeze Theorem** | If $a_n \leq b_n \leq c_n$ and $\lim a_n = \lim c_n = L$, then $\lim b_n = L$ | Bounding sequences |
| **Fundamental Theorem (Calc)** | $\frac{d}{dx}\int_a^x f(t)\,dt = f(x)$ | Relating differentiation & integration |

---

## SERIES CONVERGENCE TESTS

| Test | Applies When | Conclusion |
|------|-------------|-----------|
| **Divergence** | $\lim a_n \neq 0$ (or doesn't exist) | $\sum a_n$ DIVERGES |
| **Geometric** | $\sum r^n$ | Converges if $\|r\| < 1$ to $\frac{1}{1-r}$ |
| **p-Series** | $\sum \frac{1}{n^p}$ | Converges if $p > 1$; diverges if $p \leq 1$ |
| **Comparison** | $0 \leq a_n \leq b_n$ | If $\sum b_n$ converges, so does $\sum a_n$ |
| **Limit Comparison** | $a_n, b_n > 0$ and $\lim \frac{a_n}{b_n} = c > 0$ | $\sum a_n$ and $\sum b_n$ converge or diverge together |
| **Ratio** | $a_n > 0$ and $\lim \frac{a_{n+1}}{a_n} = L$ | Converges if $L < 1$; diverges if $L > 1$ |
| **Root** | $a_n \geq 0$ and $\lim \sqrt[n]{a_n} = L$ | Converges if $L < 1$; diverges if $L > 1$ |
| **Alternating** | $\sum (-1)^n a_n$ with $a_n > 0$ | Converges if $a_n \to 0$ AND $a_n$ decreasing |

---

## EPSILON-DELTA PROOF TEMPLATE

**To prove:** $\lim_{x \to c} f(x) = L$

1. Let $\epsilon > 0$ be given
2. Choose $\delta = \ldots$ (express in terms of $\epsilon$)
3. Assume $0 < \|x - c\| < \delta$
4. Show that $\|f(x) - L\| < \epsilon$ follows from steps 2–3

**Tips:** Often $\delta = \epsilon / k$ for some constant $k$, or $\delta = \sqrt{\epsilon}$, etc.

---

## QUICK DECISION TREES

### Sequence Convergence?
1. **Check if bounded monotone** → Monotone Convergence applies
2. **Can you squeeze it?** → Apply Squeeze Theorem
3. **Is it Cauchy?** → Cauchy Convergence Criterion (implies convergence in $\mathbb{R}$)
4. **Extract subsequence** → Bolzano-Weierstrass

### Does a Series Converge?
1. **$\lim a_n \neq 0$?** → DIVERGES (Divergence Test) ✗
2. **Geometric ($r^n$)?** → Converges if $\|r\| < 1$ ✓
3. **p-Series ($1/n^p$)?** → Converges if $p > 1$ ✓
4. **Compare/Limit Compare** → Use with known series
5. **Alternating?** → Check $a_n \to 0$ and decreasing
6. **Use Ratio/Root Test** → If above don't work

### Prove Continuity?
- **Use $\epsilon$-$\delta$ definition**, OR
- **Show $\lim_{x \to c} f(x) = f(c)$**, OR
- **Use composition:** if $f$ and $g$ continuous, so is $f \circ g$

---

## COMMON MISTAKES TO AVOID

❌ **Forgetting "$N$ depends on $\epsilon$"** in limit proofs  
❌ **Assuming continuity without proof**  
❌ **Confusing absolute vs conditional convergence**  
❌ **Applying tests without checking hypotheses**  
❌ **Mixing up $\limsup$ and $\lim$**  
❌ **Assuming boundedness implies convergence** (need monotone!)  
❌ **Rearranging terms in conditionally convergent series** (can change sum!)

---

## ESSENTIAL PROPERTIES & RULES

| Property | Formula | Use |
|----------|---------|-----|
| **Triangle Inequality** | $\|x + y\| \leq \|x\| + \|y\|$ | Bounding sums |
| **Reverse Triangle** | $\|\|x\| - \|y\|\| \leq \|x - y\|$ | Bounding differences |
| **Limit Laws (if $\lim a_n = A$, $\lim b_n = B$)** | $\lim(a_n \pm b_n) = A \pm B$; $\lim(a_n \cdot b_n) = A \cdot B$; $\lim(a_n/b_n) = A/B$ ($B \neq 0$) | Computing limits |
| **Power Rule** | $\lim (a_n)^p = (\lim a_n)^p$ | Limits of powers |
| **Absolute Convergence** | If $\sum \|a_n\|$ converges, then $\sum a_n$ converges | Testing complex/alternating series |

---

## KEY FACTS TO REMEMBER

✓ **Every convergent sequence is bounded**  
✓ **Every Cauchy sequence in $\mathbb{R}$ converges**  
✓ **Continuous image of compact set is compact**  
✓ **Continuous function on $[a,b]$ is uniformly continuous**  
✓ **Differentiability $\Rightarrow$ Continuity** (but not vice versa)  
✓ **Absolute convergence $\Rightarrow$ Convergence** (but not vice versa)  
✓ **Bounded + monotone $\Rightarrow$ Convergent**  
✓ **Closed & bounded in $\mathbb{R}$ is compact (Heine-Borel)**

---

## PROOF TECHNIQUE CHECKLIST

| Technique | When to Use |
|-----------|-----------|
| **Direct Proof** | You can follow a straightforward logical chain from hypotheses to conclusion |
| **Induction** | Proving statements about all positive integers |
| **Contradiction** | Assuming negation leads to impossibility |
| **$\epsilon$-$\delta$** | Proving limits, continuity, differentiability |
| **Contrapositive** | $P \Rightarrow Q$ equivalent to $\neg Q \Rightarrow \neg P$ |

---

**Study Tips:** Work problems independently first. Understand the *why* behind each theorem, not just the statement. Connect concepts—show how limits, continuity, and derivatives relate. Practice proof-writing carefully. Use multiple sources (textbook, lectures, problems) for reinforcement.

*Real Analysis is about rigor and precision. Take time to understand definitions deeply.*

