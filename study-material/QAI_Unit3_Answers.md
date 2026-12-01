# ⚛️ QAI Unit III: Quantum Algorithms — Complete Answers (Subtopic by Subtopic)

> **Subject:** Quantum Artificial Intelligence (417523A) — SPPU B.E. AI & DS (Sem VII)
> **Unit III Syllabus Sequence:**
> 1. Probabilistic Versus Quantum Algorithms
> 2. Phase Kick-Back
> 3. The Deutsch Algorithm
> 4. The Deutsch–Jozsa Algorithm
> 5. Simon's Algorithm
> 6. Shor's Algorithm
> 7. Factoring Integers
> 8. Grover's Algorithm
>
> **Prerequisite Link:** Read [QAI_Unit3_Prerequisites.md](QAI_Unit3_Prerequisites.md) first if you are new to qubits, Dirac notation, gates, or modular arithmetic!

---

## Subtopic 1: Probabilistic Versus Quantum Algorithms

> *(Syllabus Topic 1 — Not yet asked directly in 2023–2025 papers, making it a prime candidate for upcoming exams. Also explains WHY quantum interference beats classical probability!)*

### Expected / Gap Question: "Differentiate between Probabilistic and Quantum Algorithms. How does quantum interference distinguish quantum computation from classical probabilistic computation?" *(Expected 6–8 marks)*

#### 💡 Simple Intuition
A **probabilistic algorithm** flips a weighted coin at each step and adds up **positive probabilities** ($p \ge 0$) along different paths — probabilities can only increase when paths combine. A **quantum algorithm** assigns **complex numbers called amplitudes** ($\alpha \in \mathbb{C}$, which can be positive OR negative) to paths — allowing wrong paths to **cancel out** (**destructive interference**) while right paths **add up** (**constructive interference**)!

![Probabilistic vs Quantum Algorithms](diagrams/probabilistic_vs_quantum.png)

#### 1. Comparison Table (From SPPU PPT Notes & Kaye §6.1)

| Parameter | Classical Probabilistic Algorithms | Quantum Algorithms |
|-----------|----------------------------------|-------------------|
| **Nature / Hardware** | Classical computers using classical bits (`0` or `1`) and classical randomized logic | Quantum computers using **qubits** ($\alpha\lvert 0\rangle + \beta\lvert 1\rangle$) and quantum mechanics |
| **State Space ($n$ units)** | Represents 1 state at a time from $2^n$ possibilities | Represents a **superposition** of all $2^n$ states simultaneously |
| **Mathematical Weights** | Non-negative real probabilities $p \in [0, 1]$, where $\sum p_i = 1$ | Complex probability amplitudes $\alpha \in \mathbb{C}$, where $\sum \lvert\alpha_i\rvert^2 = 1$ |
| **Combining Paths** | Adds probabilities directly: $P = \sum_j p_{0,j} q_{j,3}$ (**no cancellation**) | Adds amplitudes FIRST, then squares: $P = \left\lvert\sum_j \alpha_{0,j} \beta_{j,3}\right\rvert^2$ (**interference!**) |
| **Core Phenomena Used** | Random sampling, pseudo-random numbers (PRNG) | **Superposition**, **Entanglement**, and **Quantum Interference** |
| **Reversibility** | Not required (gates like `AND`/`OR` erase inputs) | Always **reversible / unitary** ($U^\dagger U = I$) until measurement |
| **Efficiency / Speedup** | Often faster than deterministic brute force for approximations | Achieves exponential (**Shor's**) or quadratic (**Grover's**) speedups over best classical methods |
| **Examples** | Monte Carlo integration, Miller–Rabin primality test, Randomized QuickSort | Deutsch–Jozsa, Simon's Algorithm, Shor's Algorithm, Grover's Algorithm |

#### 2. Mathematical Proof of the Difference (Kaye, Laflamme & Mosca §6.1)
Consider a 2-step computation starting in state `0` and wanting to reach final state `3` via 4 intermediate states $j \in \{0, 1, 2, 3\}$:

1. **Classical Probabilistic Case:**
   - Step 1 transitions `0 → j` with probability $p_{0,j} \ge 0$.
   - Step 2 transitions `j → 3` with probability $q_{j,3} \ge 0$.
   - Total probability of ending at `3`:
     $$\text{Prob}(3) = \sum_{j=0}^{3} p_{0,j} q_{j,3}$$
   - Since all terms are non-negative, adding another path can **never decrease** the probability of outcome `3`.

2. **Quantum Case (No Intermediate Measurement):**
   - Step 1 transitions `0 → j` with complex amplitude $\alpha_{0,j}$.
   - Step 2 transitions `j → 3` with complex amplitude $\beta_{j,3}$.
   - Because we **do not measure** after Step 1, we don't know which path was taken, so amplitudes interfere:
     $$\text{Prob}(3) = \left|\sum_{j=0}^{3} \alpha_{0,j} \beta_{j,3}\right|^2$$
   - Because amplitudes can be positive or negative, two paths ($+\frac{1}{2}$ and $-\frac{1}{2}$) can cancel completely!

#### 3. Concrete Circuit Proof (`H` Followed by `H`)
- **Circuit 1 (With Intermediate Measurement — behaves classically):**
  $|0\rangle \xrightarrow{H} \frac{|0\rangle+|1\rangle}{\sqrt{2}} \xrightarrow{\text{Measure}} \begin{cases} |0\rangle \text{ (prob } 1/2) \\ |1\rangle \text{ (prob } 1/2) \end{cases} \xrightarrow{H} \text{Final measurement gives } |0\rangle \text{ (50\%) or } |1\rangle \text{ (50\%)}$.
- **Circuit 2 (No Intermediate Measurement — genuine quantum interference):**
  $$|0\rangle \xrightarrow{H} \frac{1}{\sqrt{2}}|0\rangle + \frac{1}{\sqrt{2}}|1\rangle \xrightarrow{H} \frac{1}{\sqrt{2}}\left(\frac{|0\rangle+|1\rangle}{\sqrt{2}}\right) + \frac{1}{\sqrt{2}}\left(\frac{|0\rangle-|1\rangle}{\sqrt{2}}\right) = \left(\frac{1}{2}+\frac{1}{2}\right)|0\rangle + \left(\frac{1}{2}-\frac{1}{2}\right)|1\rangle = |0\rangle$$
  The two paths leading to $|1\rangle$ have amplitudes $+\frac{1}{2}$ and $-\frac{1}{2}$, which **destructively interfere to 0**, leaving $|0\rangle$ with **100% probability**!

---

## Subtopic 2: Phase Kick-Back

> **Frequency:** 2/3 papers (Nov 2023, Nov 2025) — **HIGH PRIORITY!**

### Q1. "Write a short note on: Phase Kick-Back." *(Nov 2023 — 6 marks)*
### Q2. "Write a short note on Phase Kick-Back and its usage." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
Normally, in a controlled gate (like `CNOT`), we expect the **control** qubit to stay untouched while changing the **target** qubit. **Phase Kick-Back** flips this intuition upside down: when the target qubit is prepared in a special **eigenstate**, applying a controlled operation leaves the target **completely unchanged**, and instead **"kicks" a phase sign ($-1$ or $e^{i\phi}$) backward onto the control qubit**!

![Phase Kick-Back Mechanism](diagrams/phase_kickback.png)

#### 1. Definition
**Phase Kick-Back** is a quantum phenomenon occurring in multi-qubit controlled operations where an eigenvalue phase shift generated on a **target eigenstate** is transferred ("kicked back") onto the **control qubit(s)** without altering the target qubit's state.

#### 2. Mathematical Derivation (2 Key Cases)

##### Case A: General Controlled-$U$ Gate with Eigenstate Target
Suppose $|u\rangle$ is an eigenstate of unitary operator $U$ with eigenvalue $e^{i\phi}$, meaning:
$$U|u\rangle = e^{i\phi}|u\rangle$$
Let the control qubit be in superposition $|\psi\rangle_c = \alpha|0\rangle + \beta|1\rangle$ and target be $|u\rangle$:
1. **Initial state:** $(\alpha|0\rangle + \beta|1\rangle) \otimes |u\rangle = \alpha|0\rangle|u\rangle + \beta|1\rangle|u\rangle$
2. **Apply Controlled-$U$ ($c\text{-}U$):**
   - If control is $|0\rangle$: $U$ is **not** applied ➔ $\alpha|0\rangle|u\rangle$
   - If control is $|1\rangle$: $U$ **is** applied to target ➔ $\beta|1\rangle(U|u\rangle) = \beta|1\rangle(e^{i\phi}|u\rangle) = e^{i\phi}\beta|1\rangle|u\rangle$
3. **Factor out $|u\rangle$:**
   $$c\text{-}U\big[(\alpha|0\rangle + \beta|1\rangle)|u\rangle\big] = \big(\alpha|0\rangle + e^{i\phi}\beta|1\rangle\big) \otimes |u\rangle$$
**Notice:** Target $|u\rangle$ stays unchanged, while the phase $e^{i\phi}$ kicked back onto the $|1\rangle$ term of the **control qubit**!

##### Case B: Oracle $U_f$ Phase Kick-Back (Used in Deutsch, Deutsch–Jozsa & Grover)
Consider a black-box oracle $U_f : |x\rangle|y\rangle \to |x\rangle|y \oplus f(x)\rangle$. Prepare the target qubit in $|-\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}}$:
$$U_f\left(|x\rangle \frac{|0\rangle - |1\rangle}{\sqrt{2}}\right) = |x\rangle \frac{|0 \oplus f(x)\rangle - |1 \oplus f(x)\rangle}{\sqrt{2}}$$
- If $f(x) = 0$: $\frac{|0\rangle - |1\rangle}{\sqrt{2}} = \mathbf{(+1)}\frac{|0\rangle - |1\rangle}{\sqrt{2}}$
- If $f(x) = 1$: $\frac{|1\rangle - |0\rangle}{\sqrt{2}} = \mathbf{(-1)}\frac{|0\rangle - |1\rangle}{\sqrt{2}}$

Combining both cases compactly:
$$U_f\left(|x\rangle |-\rangle\right) = (-1)^{f(x)}|x\rangle |-\rangle$$
When the control qubit is in superposition $\frac{|0\rangle + |1\rangle}{\sqrt{2}}$, we get:
$$\frac{(-1)^{f(0)}|0\rangle + (-1)^{f(1)}|1\rangle}{\sqrt{2}} \otimes |-\rangle$$
The answer $f(x)$ has now been encoded directly into the **phase** of the control qubit!

#### 3. Worked CNOT Example
Let control be $|+\rangle = \frac{|0\rangle+|1\rangle}{\sqrt{2}}$ and target be $|-\rangle = \frac{|0\rangle-|1\rangle}{\sqrt{2}}$ (eigenstate of $X$ with eigenvalue $-1$):
$$\text{CNOT}\big(|+\rangle|-\rangle\big) = \frac{1}{2}\text{CNOT}\big(|00\rangle - |01\rangle + |10\rangle - |11\rangle\big) = \frac{1}{2}\big(|00\rangle - |01\rangle + |11\rangle - |10\rangle\big) = \left(\frac{|0\rangle - |1\rangle}{\sqrt{2}}\right)\left(\frac{|0\rangle - |1\rangle}{\sqrt{2}}\right) = |-\rangle|-\rangle$$
Control changed from $|+\rangle \to |-\rangle$, while target $|-\rangle$ never changed!

#### 4. Usage & Applications of Phase Kick-Back *(Explicitly asked in Nov 2025!)*
1. **Deutsch & Deutsch–Jozsa Algorithms:** Kicks $(-1)^{f(x)}$ back to the input register so a single $H$ layer reveals whether $f$ is constant or balanced in **1 query**.
2. **Grover's Search Algorithm:** The oracle uses phase kick-back ($|x\rangle|-\rangle \to (-1)^{f(x)}|x\rangle|-\rangle$) to flip the sign of the target state $|w\rangle$ for amplitude amplification.
3. **Quantum Phase Estimation (QPE):** Uses repeated controlled-$U^{2^k}$ gates to kick binary digits of eigenphase $\phi$ onto a control register.
4. **Shor's Factoring Algorithm:** Uses QPE + phase kick-back with modular multiplication $U_a$ to extract the hidden period $r$.
5. **Quantum Error Correction & Syndrome Measurement:** Detects parity/stabilizer errors on data qubits by kicking eigenvalues into ancilla syndrome qubits.

---

## Subtopic 3: The Deutsch Algorithm

> **Frequency:** 3/3 papers (Nov 2023, Nov 2024, Nov 2025 comparison) — **100% MUST PREPARE!**

### Q1. "Discuss analysis of Deutsch algorithm in details." *(Nov 2023 — 6 marks)*

#### 💡 Simple Intuition
Someone hands you a sealed black box implementing a 1-bit function $f(x) \in \{0, 1\}$. You want to know: **are both outputs the same (Constant: $f(0)=f(1)$) or different (Balanced: $f(0) \neq f(1)$)?**
- **Classically:** You MUST check $f(0)$ AND then check $f(1)$ ➔ **2 queries**.
- **Deutsch's Algorithm (1985):** Feeds a superposition of `0` and `1` simultaneously, uses **phase kick-back** + **Hadamard interference**, and gives the exact answer in **just 1 query**!

![Deutsch Algorithm Circuit](diagrams/deutsch_circuit_1795931540083.jpg)

#### 1. Problem Statement & Possible Functions
Given a black-box quantum oracle $U_f : |x\rangle|y\rangle \to |x\rangle|y \oplus f(x)\rangle$ for an unknown function $f: \{0,1\} \to \{0,1\}$, determine $f(0) \oplus f(1)$:
- **Constant:** $f(0) = f(1) \implies f(0) \oplus f(1) = 0$ (Cases: $f(x)=0$ always, or $f(x)=1$ always)
- **Balanced:** $f(0) \neq f(1) \implies f(0) \oplus f(1) = 1$ (Cases: $f(x)=x$, or $f(x)=\bar{x}$)

#### 2. Step-by-Step Mathematical Analysis
Let us trace the 2-qubit quantum state at each stage of the circuit shown above:

- **Stage 0 (Initialization):** Set input qubit to $|0\rangle$ and output/ancilla qubit to $|1\rangle$:
  $$|\psi_0\rangle = |0\rangle|1\rangle$$

- **Stage 1 (Superposition via Hadamard Gates $H \otimes H$):**
  Apply $H$ to both qubits:
  $$|\psi_1\rangle = (H|0\rangle) \otimes (H|1\rangle) = \left(\frac{|0\rangle + |1\rangle}{\sqrt{2}}\right)\left(\frac{|0\rangle - |1\rangle}{\sqrt{2}}\right)$$

- **Stage 2 (Oracle Query $U_f$ & Phase Kick-Back):**
  Recall from Phase Kick-Back that $U_f|x\rangle|-\rangle = (-1)^{f(x)}|x\rangle|-\rangle$. Applying $U_f$ to $|\psi_1\rangle$:
  $$|\psi_2\rangle = \left(\frac{(-1)^{f(0)}|0\rangle + (-1)^{f(1)}|1\rangle}{\sqrt{2}}\right)\left(\frac{|0\rangle - |1\rangle}{\sqrt{2}}\right)$$
  Factoring out $(-1)^{f(0)}$ and noting $(-1)^{f(1)-f(0)} = (-1)^{f(0)\oplus f(1)}$:
  $$|\psi_2\rangle = (-1)^{f(0)} \left(\frac{|0\rangle + (-1)^{f(0)\oplus f(1)}|1\rangle}{\sqrt{2}}\right) |-\rangle$$

- **Stage 3 (Interference via Final $H$ on First Qubit):**
  Split into the two possible cases using $H|+\rangle = |0\rangle$ and $H|-\rangle = |1\rangle$:
  - **Case 1 — $f$ is Constant ($f(0) = f(1)$, so $f(0)\oplus f(1)=0$):**
    $$|\psi_2\rangle = (-1)^{f(0)} |+\rangle|-\rangle \xrightarrow{H \otimes I} |\psi_3\rangle = (-1)^{f(0)} \mathbf{|0\rangle}|-\rangle$$
  - **Case 2 — $f$ is Balanced ($f(0) \neq f(1)$, so $f(0)\oplus f(1)=1$):**
    $$|\psi_2\rangle = (-1)^{f(0)} |-\rangle|-\rangle \xrightarrow{H \otimes I} |\psi_3\rangle = (-1)^{f(0)} \mathbf{|1\rangle}|-\rangle$$

  Both cases collapse into one unified formula:
  $$|\psi_3\rangle = (-1)^{f(0)} \mathbf{|f(0) \oplus f(1)\rangle} \left(\frac{|0\rangle - |1\rangle}{\sqrt{2}}\right)$$

- **Stage 4 (Measurement):**
  Measure only the top (input) qubit:
  - Outcome **`0`** (100% prob) $\implies f(0)\oplus f(1) = 0 \implies$ **$f$ is Constant**
  - Outcome **`1`** (100% prob) $\implies f(0)\oplus f(1) = 1 \implies$ **$f$ is Balanced**

---

### Q2. "Discuss analysis of Deutsch algorithm in details." *(Nov 2024 — 9 marks)*

> *(For a **9-mark** answer, include the complete 4-stage derivation above PLUS the 4-function truth-table verification, visual state evolution diagram, classical vs quantum analysis, and significance below!)*

![Deutsch State Evolution and Analysis](diagrams/deutsch_vs_jozsa_comparison.png)

#### 1. Exhaustive Verification Table (All 4 Possible 1-Bit Functions)

| Function Type | Definition | Phase Kicked ($\lvert\psi_2\rangle$ Top Qubit) | After Final $H$ ($\lvert\psi_3\rangle$) | Measured Bit | Output Verdict |
|---------------|-----------|------------------------------------------|-----------------------------------|--------------|----------------|
| **Constant 0** | $f(0)=0, f(1)=0$ | $+\frac{\lvert 0\rangle+\lvert 1\rangle}{\sqrt{2}} = +\lvert +\rangle$ | $+\lvert 0\rangle$ | **`0`** | Constant |
| **Constant 1** | $f(0)=1, f(1)=1$ | $-\frac{\lvert 0\rangle+\lvert 1\rangle}{\sqrt{2}} = -\lvert +\rangle$ | $-\lvert 0\rangle$ | **`0`** | Constant |
| **Balanced (Identity)** | $f(0)=0, f(1)=1$ | $+\frac{\lvert 0\rangle-\lvert 1\rangle}{\sqrt{2}} = +\lvert -\rangle$ | $+\lvert 1\rangle$ | **`1`** | Balanced |
| **Balanced (NOT)** | $f(0)=1, f(1)=0$ | $-\frac{\lvert 0\rangle-\lvert 1\rangle}{\sqrt{2}} = -\lvert -\rangle$ | $-\lvert 1\rangle$ | **`1`** | Balanced |

*(Note: A global phase factor $\pm 1$ is unobservable upon measurement since $|\pm 1|^2 = 1$, so measurement probabilities are 100% deterministic!)*

#### 2. Why Simple Quantum Parallelism Alone Fails (Crucial Textbook Insight — N&C §1.4.2, Kaye §6.3)
If we instead prepared $|0\rangle|0\rangle$, applied $H$ only to the first qubit, and queried $U_f$, we would get:
$$\frac{1}{\sqrt{2}}\big(|0\rangle|f(0)\rangle + |1\rangle|f(1)\rangle\big)$$
While this computes *both* $f(0)$ and $f(1)$ simultaneously, measuring it randomly gives **only one** value ($|0, f(0)\rangle$ or $|1, f(1)\rangle$) with 50% probability — no better than a classical computer!
**Deutsch's insight:** We don't want the individual values $f(0)$ and $f(1)$; we want a **global property** $f(0)\oplus f(1)$. Using the ancilla $|-\rangle$ (phase kick-back) and recombining paths via the final $H$ gate lets the paths **interfere**, extracting the global property in **1 query instead of 2**.

#### 3. Classical vs Quantum Complexity & Significance
- **Classical queries required:** $2$ queries (worst case & deterministic case — knowing only $f(0)$ tells you nothing about $f(1)$).
- **Deutsch quantum queries required:** $1$ query (50% reduction in queries).
- **Significance:** Historically the **first quantum algorithm** (David Deutsch, 1985) proving quantum mechanics can outperform classical Turing computation on black-box query problems. Directly inspired **Deutsch–Jozsa**, **Simon's**, and **Shor's** algorithms.

---

## Subtopic 4: The Deutsch–Jozsa Algorithm

> **Frequency:** 1/3 papers (Nov 2025 — compare question with Deutsch) — **HIGH RISING PRIORITY!**

### Q1. "Compare Deutsch algorithm and Deutsch-Jozsa algorithm." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
- **Deutsch's Algorithm** checks a **1-bit** black box ($2$ inputs: `0` and `1`). Classically takes **2 queries**; quantum takes **1 query**.
- **Deutsch–Jozsa Algorithm (1992)** scales the exact same idea up to an **$n$-bit** black box ($2^n$ inputs)! Classically, in the worst case, you might test half the inputs ($2^{n-1}$ of them) and get all `0`s — you STILL need 1 more query ($2^{n-1} + 1$ queries total) to be sure it isn't balanced. **Deutsch–Jozsa solves it in STILL JUST 1 QUERY!**

![Deutsch-Jozsa Algorithm Circuit](diagrams/deutsch_jozsa_circuit_1795931549256.jpg)

#### 1. Side-by-Side Comparison: Deutsch vs Deutsch–Jozsa

| Feature | Deutsch Algorithm (1985) | Deutsch–Jozsa Algorithm (1992) |
|---------|-------------------------|-------------------------------|
| **Inventors** | David Deutsch | David Deutsch & Richard Jozsa |
| **Function Domain** | 1-bit input: $f: \{0, 1\} \to \{0, 1\}$ | $n$-bit input: $f: \{0, 1\}^n \to \{0, 1\}$ |
| **Input Register Size** | $1$ qubit ($\lvert 0\rangle$) | $n$ qubits ($\lvert 0\rangle^{\otimes n}$) |
| **Total Qubits Needed** | $2$ qubits ($1$ input + $1$ target) | $n + 1$ qubits ($n$ input + $1$ target) |
| **Hadamard Gates Used** | Single $H$ gates ($H$ on input, $H$ on output) | Tensor-product $H^{\otimes n}$ on inputs, $H$ on output |
| **Classical Deterministic Queries** | $2$ queries | $2^{n-1} + 1$ queries (exponential in $n$!) |
| **Quantum Oracle Queries** | **$1$ query** | **$1$ query** |
| **Speedup Type** | Constant factor ($2 \to 1$) | **Exponential speedup** over deterministic classical ($2^{n-1}+1 \to 1$) |
| **Measurement Interpretation** | `0` = Constant, `1` = Balanced | All zeros `00...0` = Constant; any `1` bit = Balanced |

#### 2. Complete Deutsch–Jozsa Algorithm Walkthrough (5 Steps)
**Promise:** Unknown function $f: \{0, 1\}^n \to \{0, 1\}$ is guaranteed to be either **Constant** (same output for all $2^n$ inputs) or **Balanced** (outputs `0` for exactly $2^{n-1}$ inputs and `1` for $2^{n-1}$ inputs).

1. **Initialize ($n+1$ qubits):**
   $$|\psi_0\rangle = |0\rangle^{\otimes n} |1\rangle$$
2. **Apply Hadamard gates to all $n+1$ qubits ($H^{\otimes n} \otimes H$):**
   $$|\psi_1\rangle = \left(\frac{1}{\sqrt{2^n}}\sum_{x \in \{0,1\}^n} |x\rangle\right)\left(\frac{|0\rangle - |1\rangle}{\sqrt{2}}\right)$$
3. **Apply Oracle $U_f$ (Phase Kick-Back):**
   $$|\psi_2\rangle = \left(\frac{1}{\sqrt{2^n}}\sum_{x \in \{0,1\}^n} (-1)^{f(x)}|x\rangle\right)|-\rangle$$
4. **Apply $H^{\otimes n}$ to the first $n$ qubits (using $H^{\otimes n}|x\rangle = \frac{1}{\sqrt{2^n}}\sum_{z} (-1)^{x \cdot z}|z\rangle$):**
   $$|\psi_3\rangle = \left(\frac{1}{2^n}\sum_{z \in \{0,1\}^n} \left[\sum_{x \in \{0,1\}^n} (-1)^{f(x) + x \cdot z}\right] |z\rangle\right)|-\rangle$$
5. **Measure all $n$ input qubits:** Check the probability amplitude of the all-zero state $|z\rangle = |0\rangle^{\otimes n}$ (where $x \cdot z = 0$):
   $$\text{Amplitude}(|0\rangle^{\otimes n}) = \frac{1}{2^n}\sum_{x \in \{0,1\}^n} (-1)^{f(x)}$$
   - **If $f$ is Constant:** Every term has the same sign ($+1$ or $-1$), so amplitude $= \pm\frac{2^n}{2^n} = \pm 1 \implies \text{Prob}(|0\rangle^{\otimes n}) = |\pm 1|^2 = \mathbf{100\%}$. Measuring **all `0`s** guarantees Constant!
   - **If $f$ is Balanced:** Half the terms are $+1$ and half are $-1$, so they cancel completely: amplitude $= 0 \implies \text{Prob}(|0\rangle^{\otimes n}) = \mathbf{0\%}$. You will NEVER measure all `0`s — at least one `1` appears, guaranteeing Balanced!

![Deutsch vs Deutsch-Jozsa Comparison](diagrams/deutsch_vs_jozsa_comparison.png)

*(Note: While deterministic classical computing needs $2^{n-1}+1$ queries, a classical randomized algorithm can guess correctly with high probability in $O(1)$ queries; Simon's Algorithm next provides the true exponential gap even against classical probabilistic algorithms!)*

---

## Subtopic 5: Simon's Algorithm

> **Frequency:** 2/3 papers (Nov 2023, Nov 2025) — **HIGH PRIORITY!**

### Q1. "Explain Simon's Algorithm." *(Nov 2023 — 6 marks)*

#### 💡 Simple Intuition
Imagine a black-box function $f(x)$ that hides a secret password string $s$. The box has a hidden rule: two different inputs $x$ and $y$ give the **exact same output** if and only if they differ by the secret password ($y = x \oplus s$). Classically, you have to blindly try inputs until two outputs collide (like the Birthday Paradox, taking $\approx 2^{n/2}$ tries). **Simon's Algorithm (1994)** finds $s$ in just **$O(n)$ steps** — the first true **exponential speedup** over even probabilistic classical algorithms, and the direct inspiration for Shor's algorithm!

![Simon's Algorithm Circuit](diagrams/simons_algorithm_fixed_1795931642009.jpg)

#### 1. Problem Statement
- **Input:** Black-box oracle $U_f : |x\rangle|b\rangle \to |x\rangle|b \oplus f(x)\rangle$ for $f: \{0, 1\}^n \to \{0, 1\}^n$.
- **Promise:** There exists an unknown $n$-bit hidden string $s \in \{0, 1\}^n$ such that:
  $$f(x) = f(y) \iff y = x \quad \text{or} \quad y = x \oplus s$$
  - If $s = 00\dots 0$, $f$ is **1-to-1** (every input gives a unique output).
  - If $s \neq 00\dots 0$, $f$ is **2-to-1** (every output corresponds to a pair $\{x, x \oplus s\}$).
- **Goal:** Find the hidden string $s$ using as few queries to $f$ as possible.

#### 2. Algorithm Steps (Quantum + Classical Hybrid)
1. **Initialize:** Prepare two $n$-qubit registers in $|0\rangle^{\otimes n}|0\rangle^{\otimes n}$.
2. **Create Superposition:** Apply $H^{\otimes n}$ to the **first register**:
   $$\frac{1}{\sqrt{2^n}}\sum_{x \in \{0,1\}^n} |x\rangle|0\rangle^{\otimes n}$$
3. **Query Oracle $U_f$:** Computes $f(x)$ into the second register, entangling both registers:
   $$\frac{1}{\sqrt{2^n}}\sum_{x \in \{0,1\}^n} |x\rangle|f(x)\rangle$$
4. *(Conceptual/Analysis Step)* Measuring the second register collapses it to some value $f(x_0)$, leaving the first register in an equal superposition of the **two inputs that map to $f(x_0)$**:
   $$\frac{1}{\sqrt{2}}\big(|x_0\rangle + |x_0 \oplus s\rangle\big)$$
5. **Second Hadamard Transform:** Apply $H^{\otimes n}$ to the first register:
   $$H^{\otimes n}\left(\frac{|x_0\rangle + |x_0 \oplus s\rangle}{\sqrt{2}}\right) = \frac{1}{\sqrt{2^{n+1}}}\sum_{y \in \{0,1\}^n} (-1)^{x_0 \cdot y}\big(1 + (-1)^{s \cdot y}\big)|y\rangle$$
   - Look at $(1 + (-1)^{s \cdot y})$:
     - If $y \cdot s \equiv 1 \pmod 2$: $1 + (-1)^1 = \mathbf{0}$ ➔ **Destructive interference! State $|y\rangle$ disappears!**
     - If $y \cdot s \equiv 0 \pmod 2$: $1 + (-1)^0 = \mathbf{2}$ ➔ **Constructive interference! State $|y\rangle$ survives!**
6. **Measure First Register:** Outputs a uniformly random $n$-bit string $y_i$ guaranteed to satisfy the linear equation:
   $$y_i \cdot s = 0 \pmod 2$$
7. **Repeat & Solve Classically:** Repeat steps 1–6 roughly $n-1$ (or $O(n)$) times to collect $n-1$ linearly independent vectors $y_1, y_2, \dots, y_{n-1}$. Solve the linear system $Y s^T = 0 \pmod 2$ via **Gaussian elimination** to uniquely recover $s$!

---

### Q2. "Describe Simon's algorithm with example." *(Nov 2025 — 6 marks)*

> *(For "with example", state the problem/steps briefly using the circuit above AND walk through the complete $n=2, s=11$ worked example illustrated below!)*

![Simon's Algorithm Worked Example](diagrams/simons_algorithm_example.png)

#### Complete Worked Numerical Example ($n = 2$, Secret $s = 11$)

Suppose an unknown 2-bit black-box function $f: \{0,1\}^2 \to \{0,1\}^2$ has the following truth table:

| Input $x$ | Output $f(x)$ | Matching Input $x \oplus 11$ |
|-----------|---------------|-------------------------------|
| `00` | `01` | `00 ⊕ 11 = 11` (also gives `01`) |
| `01` | `10` | `01 ⊕ 11 = 10` (also gives `10`) |
| `10` | `10` | `10 ⊕ 11 = 01` |
| `11` | `01` | `11 ⊕ 11 = 00` |

**Step-by-Step Trace:**
1. **Initialize & Hadamard on Reg 1:**
   $$|\psi_1\rangle = \frac{1}{2}\big(|00\rangle + |01\rangle + |10\rangle + |11\rangle\big)|00\rangle$$
2. **Apply Oracle $U_f$:**
   $$|\psi_2\rangle = \frac{1}{2}\big(|00\rangle|01\rangle + |01\rangle|10\rangle + |10\rangle|10\rangle + |11\rangle|01\rangle\big)$$
   Grouping pairs with the same second-register output:
   $$|\psi_2\rangle = \frac{1}{2}\Big[\big(|00\rangle + |11\rangle\big)|01\rangle + \big(|01\rangle + |10\rangle\big)|10\rangle\Big]$$
3. **Collapse Reg 2 (say measurement gives `01`):**
   Reg 1 collapses to:
   $$|\psi_3\rangle = \frac{1}{\sqrt{2}}\big(|00\rangle + |11\rangle\big)$$
4. **Apply $H^{\otimes 2}$ to Reg 1:**
   - $H^{\otimes 2}|00\rangle = \frac{1}{2}(|00\rangle + |01\rangle + |10\rangle + |11\rangle)$
   - $H^{\otimes 2}|11\rangle = \frac{1}{2}(|00\rangle - |01\rangle - |10\rangle + |11\rangle)$
   Adding them together ($\times \frac{1}{\sqrt{2}}$):
   $$|\psi_4\rangle = \frac{1}{2\sqrt{2}}\Big[(1+1)|00\rangle + (1-1)|01\rangle + (1-1)|10\rangle + (1+1)|11\rangle\Big] = \frac{1}{\sqrt{2}}\big(|00\rangle + |11\rangle\big)$$
   Notice that $|01\rangle$ and $|10\rangle$ **cancelled out**!
5. **Measure & Solve Classically:**
   - Measuring Reg 1 yields either $y = 00$ or $y = 11$ (50% each).
   - Once we get non-zero $y = 11$, we solve $y \cdot s \equiv 0 \pmod 2$:
     $$(1 \cdot s_1) \oplus (1 \cdot s_2) = 0 \implies s_1 \oplus s_2 = 0 \implies s_1 = s_2$$
   - The only non-zero 2-bit string with $s_1 = s_2$ is **$s = 11$**! (Check $s=00$ vs $s=11$ with one final query $f(00)=f(11)=01$ to confirm!).

#### Complexity & Significance
- **Classical Complexity (Randomized):** $\Omega(2^{n/2})$ (or $\Omega(2^{n/3})$ bound) queries.
- **Quantum Complexity (Simon's):** $O(n)$ oracle queries ($n+O(1)$ expected) + $O(n^3)$ classical Gaussian elimination.
- **Significance:** First problem showing an **exponential separation** between quantum and classical bounded-error probabilistic algorithms; directly motivated Peter Shor to replace $\mathbb{Z}_2^n$ XOR-periodicity with modular integer periodicity ($\mathbb{Z}$), creating Shor's Algorithm!

---

## Subtopic 6: Shor's Algorithm

> **Frequency:** 3/3 papers (Nov 2023, Nov 2024, Nov 2025) — **THE MOST IMPORTANT ALGORITHM IN UNIT III!**

### Q1. "Describe Shor's Algorithm with example." *(Nov 2023 — 6 marks)*

#### 💡 Simple Intuition
Multiplying two big primes ($p \times q = N$) takes a laptop milliseconds. Doing the reverse — breaking $N$ back into $p$ and $q$ — takes a classical computer **billions of years**, which is why internet banking (RSA) is safe today. **Peter Shor (1994)** discovered a clever math trick: factoring $N$ is secretly equivalent to finding how fast powers $a^x \bmod N$ **repeat in a cycle (its period $r$)**. Classical computers fail to find $r$ efficiently, but a quantum computer puts all $x$ in superposition and uses the **Quantum Fourier Transform (QFT)** — like a prism isolating a musical note's frequency — to snap directly onto the period $r$ in polynomial time!

![Shor's Algorithm Flowchart](diagrams/shors_algorithm_1795931595498.jpg)

#### 1. Hybrid Step-by-Step Procedure to Factor Composite $N$
*(Assuming $N$ is odd and not a prime power $p^k$, which are trivially checked classically)*:

1. **[Classical] Pick Random Guess $a$:** Choose an integer $1 < a < N$.
2. **[Classical] Check Lucky Factor via GCD:** Compute $d = \gcd(a, N)$ using Euclid's algorithm.
   - If $d > 1$: $d$ is already a non-trivial factor of $N$ — Done!
   - If $d = 1$: $a$ and $N$ are coprime ➔ continue to Step 3.
3. **[QUANTUM SUBROUTINE] Order / Period Finding:**
   Find the **order (period) $r$** — the smallest positive integer $r$ such that:
   $$f(x) = a^x \bmod N \quad \text{repeats every } r \text{ steps, i.e., } a^r \equiv 1 \pmod N$$
   *(Uses Superposition $H^{\otimes n}$ $\to$ Controlled Modular Exponentiation $U_a^x$ $\to$ Inverse QFT $\to$ Measure & Continued Fractions).*
4. **[Classical] Check Validity of Period $r$:**
   - If $r$ is **odd**, OR if $a^{r/2} \equiv -1 \pmod N$, restart from Step 1 with a new random $a$. (Success probability per random $a$ is $\ge 50\%$!).
   - Otherwise, $(a^{r/2} - 1)(a^{r/2} + 1) = a^r - 1 \equiv 0 \pmod N$, meaning $N$ divides the product!
5. **[Classical] Extract Factors:**
   $$p = \gcd(a^{r/2} - 1, N), \qquad q = \gcd(a^{r/2} + 1, N)$$

#### 2. Complete Worked Example: Factoring $N = 15$
Let us factor **$N = 15$** step by step:
1. **Pick $a = 7$** ($1 < 7 < 15$).
2. **Check GCD:** $\gcd(7, 15) = 1$ (coprime, proceed).
3. **Quantum Period Finding for $f(x) = 7^x \bmod 15$:**
   - $x = 0$: $7^0 \bmod 15 = 1$
   - $x = 1$: $7^1 \bmod 15 = 7$
   - $x = 2$: $7^2 = 49 \bmod 15 = 4$
   - $x = 3$: $7^3 = 343 \bmod 15 = 13$
   - $x = 4$: $7^4 \bmod 15 = 1$ ➔ **Sequence repeats every 4 steps! Period $r = 4$!**
4. **Check Conditions:**
   - Is $r = 4$ even? **Yes!** ($r/2 = 2$)
   - Check $a^{r/2} \bmod 15 = 7^2 \bmod 15 = 4 \not\equiv -1 \equiv 14 \pmod{15}$. **Valid!**
5. **Compute Factors via GCD:**
   - $p = \gcd(7^2 - 1, 15) = \gcd(48, 15) = \mathbf{3}$
   - $q = \gcd(7^2 + 1, 15) = \gcd(50, 15) = \mathbf{5}$
   **Result:** $15 = 3 \times 5$!

---

### Q2. "Explain Quantum Part of the Shor's Algorithm." *(Nov 2024 — 9 marks)*

> *(For **9 marks** specifically on the **Quantum Part**, focus deeply on the Quantum Order-Finding Circuit, Modular Exponentiation, Phase Estimation / Eigenstates OR Original State-Evolution + Inverse QFT, and Continued Fractions!)*

![Quantum Part of Shor's Algorithm and RSA Impact](diagrams/shors_quantum_circuit.png)

#### 1. Role of the Quantum Part
Given integers $a$ and $N$ with $\gcd(a, N) = 1$, the quantum subroutine solves the **Order-Finding Problem**: finding the smallest $r > 0$ such that $a^r \equiv 1 \pmod N$. This is the **only part** of Shor's algorithm that requires a quantum computer.

#### 2. Registers & Circuit Architecture
We allocate **two quantum registers**:
- **Register 1 (Work / Control Register):** $n$ qubits initialized to $|0\rangle^{\otimes n}$, where $Q = 2^n \ge N^2$ (so $n \approx 2\lceil\log_2 N\rceil$ qubits, giving high precision to resolve $1/r$).
- **Register 2 (Target Register):** $m = \lceil\log_2 N\rceil$ qubits initialized to $|1\rangle = |00\dots 01\rangle$ (or $|0\rangle^{\otimes m}$ depending on oracle style).

#### 3. Step-by-Step Quantum Execution (5 Stages)

**Step 1: Create Uniform Superposition on Register 1 ($H^{\otimes n}$)**
Apply Hadamard gates to all $n$ qubits of Register 1:
$$|\psi_1\rangle = \left(\frac{1}{\sqrt{2^n}}\sum_{x=0}^{2^n-1} |x\rangle\right)|1\rangle$$

**Step 2: Controlled Modular Exponentiation ($c\text{-}U_a^x$)**
Define the unitary modular-multiplication operator $U_a|y\rangle = |ay \bmod N\rangle$. Applying controlled-$U_a^{2^j}$ for each control qubit $j$ maps $|x\rangle|1\rangle \to |x\rangle|a^x \bmod N\rangle$ (**quantum parallelism** computes $a^x \bmod N$ for all $2^n$ values of $x$ at once!):
$$|\psi_2\rangle = \frac{1}{\sqrt{2^n}}\sum_{x=0}^{2^n-1} |x\rangle|a^x \bmod N\rangle$$
*(Implementation optimization: we classically precompute $a^{2^j} \bmod N$ by repeated squaring so it needs only $O((\log N)^3)$ gates, NOT $2^n$ multiplications!)*

**Step 3: Conceptual Collapse of Register 2 (Periodicity Extraction)**
If Register 2 is measured (or traced out), it yields some $b = a^{x_0} \bmod N$. Only values $x = x_0 + kr$ produce that $b$, leaving Register 1 in a **periodic superposition** spaced by $r$:
$$|\psi_3\rangle = \frac{1}{\sqrt{A}}\sum_{k=0}^{A-1} |x_0 + kr\rangle$$
*(Equivalently, in Quantum Phase Estimation view from Kaye §7.3.3, $|1\rangle = \frac{1}{\sqrt{r}}\sum_{s=0}^{r-1}|u_s\rangle$ is a uniform superposition of eigenstates $|u_s\rangle$ of $U_a$ with eigenvalues $e^{2\pi i s / r}$, and phase kick-back writes $s/r$ into Register 1's phases!)*

**Step 4: Inverse Quantum Fourier Transform ($\mathrm{QFT}^\dagger$) on Register 1**
Apply $\mathrm{QFT}^\dagger$ to Register 1:
$$\mathrm{QFT}^\dagger|x\rangle = \frac{1}{\sqrt{2^n}}\sum_{y=0}^{2^n-1} e^{-2\pi i x y / 2^n}|y\rangle$$
Because of the hidden period $r$ (and phase shift $x_0$ only altering a relative phase, NOT amplitudes), **constructive interference** concentrates nearly all probability at integer multiples of $\frac{2^n}{r}$:
$$y \approx k \cdot \frac{2^n}{r} \implies \frac{y}{2^n} \approx \frac{k}{r} \quad \text{for some random } k \in \{0, 1, \dots, r-1\}$$

**Step 5: Measurement & Classical Continued Fractions**
1. Measure Register 1 to read classical integer $y$.
2. Compute fraction $\frac{y}{2^n}$, which satisfies $\left|\frac{y}{2^n} - \frac{k}{r}\right| \le \frac{1}{2^{n+1}}$.
3. Run the classical **Continued Fractions Algorithm** on $\frac{y}{2^n}$ to recover the exact reduced denominator $r'$ (either $r$ directly, or a divisor of $r$ if $\gcd(k,r)>1$; repeating a constant number of times yields $r$ with high probability $> 0.4$ per run!).

---

### Q3. "Discuss the working of Shor's algorithm with its significance in breaking classical cryptosystems." *(Nov 2025 — 6 marks)*

> *(For this question, combine a crisp overview of Shor's 5-step working + the RSA / Cryptographic Impact details + the visual diagram `shors_quantum_circuit.png` above!)*

#### 1. Working Summary of Shor's Algorithm
1. Choose random $1 < a < N$. Check $\gcd(a, N)$; if $>1$, factor found.
2. Quantum Computer runs **Period Finding** on $f(x) = a^x \bmod N$ using $H^{\otimes n}$, Modular Exponentiation $a^x \bmod N$, and Inverse QFT ($\mathrm{QFT}^\dagger$) to measure $\frac{y}{2^n} \approx \frac{k}{r}$ and extract period $r$ via continued fractions.
3. If $r$ is even and $a^{r/2} \not\equiv -1 \pmod N$, compute $\gcd(a^{r/2} \pm 1, N)$ classically to obtain prime factors $p, q$.

#### 2. Significance in Breaking Classical Cryptosystems

Modern internet security (HTTPS, banking, SSH, VPNs, digital signatures) relies on **Asymmetric (Public-Key) Cryptography**, whose security depends on mathematical "one-way" problems that classical computers cannot invert in feasible time:

| Cryptosystem | Mathematical Hardness Assumption | Classical Best Attack Time (e.g. 2048-bit) | Shor's Quantum Attack Time | Status Under Quantum Attack |
|--------------|----------------------------------|--------------------------------------------|---------------------------|-----------------------------|
| **RSA Encryption / Signatures** | Integer Factorization ($N = p \times q$) | General Number Field Sieve (GNFS): $O(\exp(c(\log N)^{1/3}))$ — **Billions of years** | **$O((\log N)^3)$** (Polynomial — hours on fault-tolerant QC!) | ❌ **COMPLETELY BROKEN** |
| **Diffie–Hellman (DH)** | Discrete Logarithm in $\mathbb{Z}_p^*$ | Sub-exponential (GNFS) | **$O((\log p)^3)$** via Shor's Discrete Log variant | ❌ **COMPLETELY BROKEN** |
| **ECC / ECDSA** (Bitcoin, TLS) | Elliptic Curve Discrete Log (ECDLP) | Exponential $O(\sqrt{p})$ | **$O((\log p)^3)$** via Shor's over elliptic curve groups | ❌ **COMPLETELY BROKEN** |
| **AES-128 / SHA-256** (Symmetric) | Brute-force key / collision search | $O(2^n)$ | $O(2^{n/2})$ via **Grover's** (double key size to AES-256) | ⚠️ Weakened (needs longer keys, NOT broken!) |

#### Key Real-World Consequences
1. **"Harvest Now, Decrypt Later":** Encrypted sensitive data intercepted today can be stored by adversaries and decrypted once large fault-tolerant quantum computers exist.
2. **Urgent Shift to Post-Quantum Cryptography (PQC):** Drives global standardization (NIST PQC standards like ML-KEM / Kyber, ML-DSA / Dilithium) based on lattice, hash, and code problems immune to Shor's Hidden Subgroup framework.
3. **Transition to Quantum Key Distribution (QKD):** Accelerates deployment of physics-based secure communication protocols (BB84 — Unit V).

---

## Subtopic 7: Factoring Integers

> **Frequency:** 3/3 papers (Nov 2023, Nov 2024, Nov 2025) — **100% MUST PREPARE! (Nearly identical wording every year!)**

### Q1. "Explain Factoring Integers, with example." *(Nov 2023 — 6 marks)*
### Q2. "Explain Factoring Integers, with example." *(Nov 2024 — 9 marks)*
### Q3. "Discuss factoring integers with example." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
Every whole number greater than 1 is either a prime (like 7) or built by multiplying prime numbers together (like $56 = 2 \times 2 \times 2 \times 7$). **Integer Factorization** is the task of finding those hidden prime building blocks. Easy for small numbers like $56$ or $15$, **impossibly hard** on classical computers for 600-digit numbers — yet **fast on quantum computers** by reducing factoring to Order-Finding!

![Factoring Integers Classical vs Quantum](diagrams/factoring_integers.png)

#### 1. Formal Definition (Kaye §7.3.2 & Unit 3 Notes)
**Integer Factorization Problem:** Given a positive composite integer $N > 1$, decompose it into its unique prime factors:
$$N = p_1^{e_1} \cdot p_2^{e_2} \cdots p_k^{e_k}$$
where $p_i$ are distinct prime numbers and $e_i \ge 1$ are positive integers (guaranteed unique by the *Fundamental Theorem of Arithmetic*).

#### 2. Classical Methods for Factoring Integers (From SPPU PPT Notes)

##### Method A: Trial Division (Basic Method)
1. **Choose integer $N$** to factor.
2. **Divide by primes** $2, 3, 5, 7, \dots$ up to $\sqrt{N}$.
3. Whenever a prime $p$ divides $N$ cleanly, record $p$ and replace $N \leftarrow N / p$.
4. Repeat until $N = 1$ or the remaining number is prime.
- **Worked Example 1 ($N = 56$):**
  - $56 \div 2 = 28$ (factor `2`)
  - $28 \div 2 = 14$ (factor `2`)
  - $14 \div 2 = 7$ (factor `2`)
  - $7$ is prime (factor `7`)
  - **Prime Factorization:** $56 = 2 \times 2 \times 2 \times 7 = \mathbf{2^3 \cdot 7}$
- **Limitation:** Needs up to $\sqrt{N} = 2^{b/2}$ divisions (where $b = \log_2 N$ is the bit length) — **exponential** in input digits!

##### Method B: Advanced Classical Algorithms
- **Pollard's Rho Algorithm:** Uses Floyd's cycle-finding to find small factors faster in $O(N^{1/4})$.
- **Quadratic Sieve & General Number Field Sieve (GNFS):** Fastest known classical algorithms, running in sub-exponential time $O\big(\exp(c(\log N)^{1/3}(\log\log N)^{2/3})\big)$. Still practically infeasible for 2048-bit RSA integers.

#### 3. Quantum Method: Reduction of Factoring to Order-Finding (Miller's 1975 Reduction + Shor)
As shown in *Kaye §7.3.2*, factoring **any** integer $N$ efficiently reduces classically (in polynomial time) to splitting an odd non-prime-power $N$, which reduces to **Order Finding**:
1. Check if $N$ is even (divide by 2) or a prime power $N = m^k$ (easy classically in $O(\log^3 N)$).
2. Pick a random $1 < a < N$. Compute $\gcd(a, N)$. If $>1$, factor found!
3. Otherwise ($\gcd(a, N) = 1$), find the **order $r$** of $a \bmod N$ (smallest $r > 0$ with $a^r \equiv 1 \pmod N$) using the **Quantum Order-Finding circuit**.
4. If $r$ is **even** and $a^{r/2} \not\equiv -1 \pmod N$, then:
   $$(a^{r/2} - 1)(a^{r/2} + 1) = a^r - 1 \equiv 0 \pmod N$$
   So $\gcd(a^{r/2} - 1, N)$ and $\gcd(a^{r/2} + 1, N)$ yield non-trivial factors of $N$ with probability $\ge \frac{1}{2}$ per trial!

- **Worked Example 2 (Quantum Reduction on $N = 15$, $a = 7$):**
  1. $\gcd(7, 15) = 1$.
  2. Sequence $7^x \bmod 15$: $1, 7, 4, 13, \mathbf{1}, 7, \dots \implies$ **Order $r = 4$**.
  3. $r = 4$ is even, and $7^{4/2} = 49 \equiv 4 \not\equiv -1 \pmod{15}$.
  4. Factors: $\gcd(7^2 - 1, 15) = \gcd(48, 15) = \mathbf{3}$, and $\gcd(7^2 + 1, 15) = \gcd(50, 15) = \mathbf{5}$.
  5. **Result:** $15 = 3 \times 5$.

#### 4. Classical vs Quantum Complexity Summary

| Approach | Algorithm | Time Complexity ($b = \log_2 N$ bits) | RSA-2048 Practicality |
|----------|-----------|---------------------------------------|-----------------------|
| **Classical (Naive)** | Trial Division | $O(\sqrt{N}) = O(2^{b/2})$ (Exponential) | Impossible |
| **Classical (Best)** | General Number Field Sieve (GNFS) | $O(e^{c\,b^{1/3}(\log b)^{2/3}})$ (Sub-exponential) | Billions of years |
| **Quantum** | Shor's Factorization | **$O((\log N)^3) = O(b^3)$** (Polynomial!) | Hours (with fault-tolerant QC) |

---

## Subtopic 8: Grover's Algorithm

> **Frequency:** 3/3 papers (Nov 2023, Nov 2024, Nov 2025) — **100% MUST PREPARE!**

### Q1. "Describe Grover's Algorithm with example." *(Nov 2023 — 6 marks)*

#### 💡 Simple Intuition
Imagine searching for **one specific friend's phone number** in an **unsorted** phonebook with $N = 1,000,000$ entries. Classically, there is no shortcut — you check names one by one, taking **$N/2 = 500,000$** checks on average (and $N = 1,000,000$ worst case). **Grover's Algorithm (Lov Grover, 1996)** turns every name into a probability bar of equal height, uses an **Oracle** to flip ONLY your friend's bar **upside down (negative sign)**, and uses a **Diffusion Mirror** to reflect all bars around their average — shooting your friend's bar tall while shrinking everyone else! Repeating this just $\approx \frac{\pi}{4}\sqrt{N} \approx \mathbf{785}$ times finds the answer!

![Grover's Algorithm Circuit and Amplitude Amplification](diagrams/grovers_algorithm_1795931584115.jpg)

#### 1. Problem Statement
Given an unstructured search space of $N = 2^n$ items and an oracle function $f: \{0,1\}^n \to \{0,1\}$ such that:
$$f(x) = \begin{cases} 1 & \text{if } x = w \text{ (marked target state)} \\ 0 & \text{otherwise} \end{cases}$$
Find the target item $w$ using as few oracle queries as possible.

#### 2. Step-by-Step Procedure
1. **Initialization (Uniform Superposition):**
   Start in $|0\rangle^{\otimes n}$ and apply $H^{\otimes n}$ to put all $N = 2^n$ states into equal superposition:
   $$|s\rangle = H^{\otimes n}|0\rangle^{\otimes n} = \frac{1}{\sqrt{N}}\sum_{x=0}^{N-1} |x\rangle$$
   Every item starts with amplitude $\frac{1}{\sqrt{N}}$ and probability $\frac{1}{N}$.
2. **Grover Iteration $G = U_s U_f$** — Repeat $k \approx \left\lfloor \frac{\pi}{4}\sqrt{N} \right\rfloor$ times:
   - **(a) Apply Oracle $U_f$ (Phase Flip):** Flips the sign of the target state $|w\rangle$ via phase kick-back:
     $$U_f|x\rangle = (-1)^{f(x)}|x\rangle \implies |w\rangle \to -|w\rangle$$
   - **(b) Apply Diffusion Operator $U_s$ (Inversion About the Mean):**
     $$U_s = 2|s\rangle\langle s| - I = H^{\otimes n}\big(2|0\rangle\langle 0| - I\big)H^{\otimes n}$$
     Computes the average amplitude $\mu$ of all states and reflects each amplitude $a_x$ to $2\mu - a_x$. Because target $|w\rangle$ was negative, it jumps high above $\mu$ while non-targets shrink!
3. **Measurement:**
   Measure all $n$ qubits. The target state $|w\rangle$ is obtained with probability $\approx 1 - O(1/N)$ (near 100%)!

#### 3. Concrete Worked Numerical Example ($N = 4$ items, $n = 2$ qubits, Target $w = |11\rangle$)
Let's trace $N = 4$ ($k = \lfloor \frac{\pi}{4}\sqrt{4} \rfloor = \lfloor 1.57 \rfloor = \mathbf{1}$ iteration finds $|11\rangle$ with **100% probability**!):
1. **Initialize ($H^{\otimes 2}$):**
   $$|s\rangle = \frac{1}{2}|00\rangle + \frac{1}{2}|01\rangle + \frac{1}{2}|10\rangle + \frac{1}{2}|11\rangle$$
   Amplitudes $= [+\frac{1}{2},\ +\frac{1}{2},\ +\frac{1}{2},\ +\frac{1}{2}]$.
2. **Oracle $U_f$ marks $|11\rangle$:**
   Amplitudes become $[+\frac{1}{2},\ +\frac{1}{2},\ +\frac{1}{2},\ \mathbf{-\frac{1}{2}}]$.
3. **Diffusion Operator $U_s$ (Inversion about Mean):**
   - Calculate **mean amplitude ($\mu$):**
     $$\mu = \frac{\frac{1}{2} + \frac{1}{2} + \frac{1}{2} + (-\frac{1}{2})}{4} = \frac{1}{4}$$
   - Reflect each amplitude using $a'_x = 2\mu - a_x = \frac{1}{2} - a_x$:
     - Non-targets (`00`, `01`, `10`): $\frac{1}{2} - \frac{1}{2} = \mathbf{0}$
     - Target (`11`): $\frac{1}{2} - (-\frac{1}{2}) = \mathbf{1}$
   - Resulting state: $|\psi\rangle = 0|00\rangle + 0|01\rangle + 0|10\rangle + \mathbf{1|11\rangle}$!
4. **Measurement:** Measures **`11` with 100% probability in ONLY 1 query** (vs up to 3–4 queries classically)!

---

### Q2. "Describe Grover's Algorithm." *(Nov 2024 — 9 marks)*

> *(For a **9-mark** answer, cover BOTH the full algorithm/numeric example above AND the **Geometric Rotation Proof** + **Diffusion Circuit $H-X-\mathrm{MCZ}-X-H$** shown below!)*

![Grover's Geometric Rotation, Diffusion Operator and Scaling](diagrams/grovers_oracle_diffusion_detail.png)

#### 1. Geometric Interpretation (2D Subspace Proof — Kaye §8.1 & N&C §6.1.3)
Split the uniform superposition $|s\rangle$ into two orthogonal vectors: the marked target state $|w\rangle$ and the equal superposition of all $N-1$ bad states $|\psi_{\text{bad}}\rangle = \frac{1}{\sqrt{N-1}}\sum_{x \neq w}|x\rangle$:
$$|s\rangle = \sqrt{\frac{N-1}{N}}|\psi_{\text{bad}}\rangle + \frac{1}{\sqrt{N}}|w\rangle = \cos(\theta)|\psi_{\text{bad}}\rangle + \sin(\theta)|w\rangle$$
where $\sin(\theta) = \frac{1}{\sqrt{N}}$ ($\theta \approx \frac{1}{\sqrt{N}}$ for large $N$).

As illustrated in **Panel 1** above, every Grover iterate $G = U_s U_f$ performs two reflections in this 2D plane:
1. **Oracle $U_f$:** Reflects the vector across the $|\psi_{\text{bad}}\rangle$ axis ($\theta \to -\theta$), flipping the $|w\rangle$ component to $-\sin(\theta)$.
2. **Diffusion $U_s$:** Reflects the vector across the initial state $|s\rangle$ axis ($-\theta \to \theta - (-2\theta) = 3\theta$).
3. **Net Effect:** Two reflections equal a rotation! Each Grover iteration $G$ rotates the state vector by **$2\theta$ closer to the target $|w\rangle$**:
   $$G^k|s\rangle = \cos\big((2k+1)\theta\big)|\psi_{\text{bad}}\rangle + \sin\big((2k+1)\theta\big)|w\rangle$$

#### 2. Optimal Number of Iterations (Avoid "Over-Cooking"!)
We want $\sin\big((2k+1)\theta\big) \approx 1 \implies (2k+1)\theta \approx \frac{\pi}{2}$:
$$k \approx \frac{\pi}{4\theta} - \frac{1}{2} \approx \left\lfloor \frac{\pi}{4}\sqrt{N} \right\rfloor = O(\sqrt{N})$$
*(Important exam point: Applying $G$ **more** than $\frac{\pi}{4}\sqrt{N}$ times rotates the vector **past** $|w\rangle$, decreasing success probability!)*

#### 3. Circuit Implementation of Diffusion Operator (Panel 3 above)
$$U_s = H^{\otimes n}\big(2|0\rangle\langle 0| - I\big)H^{\otimes n} = H^{\otimes n} X^{\otimes n} (\mathrm{MCZ}) X^{\otimes n} H^{\otimes n}$$
1. Apply $H^{\otimes n}$ to all $n$ qubits.
2. Apply $X^{\otimes n}$ to map $|0\dots 0\rangle \leftrightarrow |1\dots 1\rangle$.
3. Apply Multi-Controlled-$Z$ ($\mathrm{MCZ}$) to negate phase of $|1\dots 1\rangle$.
4. Apply $X^{\otimes n}$, then $H^{\otimes n}$.

---

### Q3. "Discuss how Grover's algorithm is used in searching in unsorted databases?" *(Nov 2025 — 6 marks)*

> *(Embeds both Grover visuals and explicitly connects database indexing, oracle construction, step-by-step lookup, quadratic speedup, and limitations/applications!)*

![Grover's Algorithm Circuit & Amplitude Amplification](diagrams/grovers_algorithm_1795931584115.jpg)

#### 1. Why Unsorted Database Search is Hard Classically
Suppose you have an unsorted database of $N$ records (no B-tree, no hash index, no sorted order) and want to locate record $w$ matching a search condition (e.g., phone number $\to$ person's name, or record with key $K$):
- **Classical Linear Search:** Must inspect records one by one:
  - Best case: $1$ check
  - Average case: $N/2$ checks
  - Worst case: $N$ checks $\implies \mathbf{O(N)}$ time.

#### 2. How Grover's Algorithm Searches an Unsorted Database
Instead of checking database indices $0, 1, \dots, N-1$ sequentially, Grover's algorithm maps database indices to $n = \lceil \log_2 N \rceil$ qubits:
1. **Uniform Index Superposition ($H^{\otimes n}$):** Creates a quantum superposition of all $N$ database addresses $|0\rangle, |1\rangle, \dots, |N-1\rangle$ simultaneously.
2. **Quantum Database Oracle ($U_f$):** Checks the search criterion (`record[x] == target`) across all $N$ indices in parallel. For the matching index $w$, it kicks back a $-1$ phase (`|w⟩ → -|w⟩`), leaving non-matching records unchanged.
3. **Amplitude Amplification (Diffusion $U_s$):** Inverts amplitudes about the mean, transferring probability amplitude away from the $N-1$ non-matching records onto matching record $w$.
4. **Repeat $\approx \frac{\pi}{4}\sqrt{N}$ times & Measure:** After $O(\sqrt{N})$ queries, measuring the address register returns target index $w$ with probability $\ge 1 - \frac{1}{N}$.
5. **Classical Verification Step:** Verify `database[w] == target` classically (fast $O(1)$ check); if by rare chance it fails (or there are $M$ solutions, requiring $\frac{\pi}{4}\sqrt{N/M}$ steps), re-run once.

#### 3. Concrete Speedup Comparison (`O(N)` vs `O(√N)`)

| Unsorted Database Size ($N$) | Classical Checks (Avg $N/2$) | Grover Queries ($\approx \frac{\pi}{4}\sqrt{N}$) | Speedup Factor |
|------------------------------|-------------------------------|-----------------------------------------------|----------------|
| $N = 100$ | $50$ | $8$ | $6.25\times$ |
| $N = 10,000$ | $5,000$ | $79$ | $63\times$ |
| $N = 1,000,000$ ($10^6$) | $500,000$ | $785$ | $637\times$ |
| $N = 10^{12}$ (1 Trillion) | $5 \times 10^{11}$ | $\approx 785,398$ | **$636,620\times$** |

#### 4. Practical Applications & Key Caveat
- **Applications:** Unstructured database lookup, SAT / NP-complete brute-force search speedup, finding min/max ($O(\sqrt{N})$), collision finding, and **symmetric cryptography attacks** (halving effective bit-security of AES-128 down to $2^{64}$ tries!).
- **Important Caveat (Textbook / Practical Note):** Grover's gives a **quadratic** speedup (proven optimal by Bennett et al. — no quantum algorithm can beat $\Omega(\sqrt{N})$ for black-box unstructured search!), and loading classical DB records into QRAM remains an engineering bottleneck for raw I/O databases; it shines brightest when the search space is generated *algorithmically* (e.g., cryptographic keys or optimization candidates).

---

## 📊 Unit III Master Comparison Cheat Sheet (Quick Revision)

| Algorithm | Problem Solved | Key Quantum Tools | Classical Complexity | Quantum Complexity | Speedup Type | Papers Asked |
|-----------|---------------|-------------------|---------------------|-------------------|--------------|--------------|
| **Deutsch** | Is 1-bit $f(x)$ Constant or Balanced? | $H$, Phase Kick-Back ($\lvert -\rangle$), Interference | $2$ queries | **$1$ query** | Constant ($2\times$) | 2023, 2024, 2025 |
| **Deutsch–Jozsa** | Is $n$-bit $f(x)$ Constant or Balanced? | $H^{\otimes n}$, Phase Kick-Back, $H^{\otimes n}$ | $2^{n-1} + 1$ (Deterministic) | **$1$ query** | **Exponential** (vs Det.) | 2025 |
| **Simon's** | Find hidden XOR string $s$: $f(x)=f(x\oplus s)$ | $H^{\otimes n}$, Oracle Entanglement, Gaussian Elim. | $\Omega(2^{n/2})$ | **$O(n)$ queries** | **Exponential** (vs Prob.) | 2023, 2025 |
| **Shor's / Factoring** | Factor $N$ via order $r$ of $a^x \bmod N$ | $H^{\otimes n}$, Modular Exp., $\mathrm{QFT}^\dagger$, Cont. Fractions | Sub-exponential (GNFS) | **$O((\log N)^3)$** | **Exponential** (Breaks RSA!) | 2023, 2024, 2025 |
| **Grover's** | Find marked item in $N$ unsorted items | $H^{\otimes n}$, Oracle Phase Flip, Diffusion $U_s$ | $O(N)$ | **$O(\sqrt{N})$** ($\frac{\pi}{4}\sqrt{N}$) | **Quadratic** | 2023, 2024, 2025 |

---

## ✅ Complete Unit III Coverage Check

| # | Subtopic & Question | Paper & Marks | Diagram Included | Covered |
|---|--------------------|--------------|------------------|---------|
| 1 | Probabilistic vs Quantum Algorithms | Gap Topic (Syllabus 1) | `probabilistic_vs_quantum.png` | ✅ |
| 2 | Short note on Phase Kick-Back (+ usage) | Nov 2023 (6m), Nov 2025 (6m) | `phase_kickback.png` | ✅ |
| 3 | Analysis of Deutsch Algorithm in details | Nov 2023 (6m), Nov 2024 (9m) | `deutsch_circuit...jpg` + `deutsch_vs_jozsa...png` | ✅ |
| 4 | Compare Deutsch and Deutsch–Jozsa Algorithm | Nov 2025 (6m) | `deutsch_jozsa...jpg` + `deutsch_vs_jozsa...png` | ✅ |
| 5 | Simon's Algorithm (+ with example) | Nov 2023 (6m), Nov 2025 (6m) | `simons_algorithm_fixed...jpg` + `simons_algorithm_example.png` | ✅ |
| 6a | Shor's Algorithm with example | Nov 2023 (6m) | `shors_algorithm...jpg` | ✅ |
| 6b | Quantum Part of Shor's Algorithm | Nov 2024 (9m) | `shors_quantum_circuit.png` | ✅ |
| 6c | Shor's working + breaking cryptosystems | Nov 2025 (6m) | `shors_quantum_circuit.png` + `shors_algorithm...jpg` | ✅ |
| 7 | Factoring Integers with example | Nov 2023 (6m), 2024 (9m), 2025 (6m) | `factoring_integers.png` | ✅ |
| 8a | Grover's Algorithm (+ with example) | Nov 2023 (6m), Nov 2024 (9m) | `grovers_algorithm...jpg` + `grovers_oracle_diffusion_detail.png` | ✅ |
| 8b | Grover's in searching unsorted databases | Nov 2025 (6m) | `grovers_algorithm...jpg` + `grovers_oracle_diffusion_detail.png` | ✅ |
