# 🎯 QAI Unit III: Zero-Confusion Exam Survival Guide

> **Struggling with `|ψ⟩`, `∑`, and quantum math? Don't panic.**
> You do **NOT** need to be a physics genius to score **15–18 / 18 marks** in Unit 3 of the SPPU exam.
> Look at your college PPT notes (`QAI-3.pdf`) — SPPU examiners grade you on **clear plain-English steps, a neat box diagram, one numerical example, and time complexity** — NOT scary tensor derivations!

---

## 🚦 Step 0: The 60-Second Secret Decoder (Only 5 Symbols!)

Whenever you see these symbols, just read the English word in your head:

| Symbol You See | What It Actually Means in Plain English | Everyday Analogy |
|----------------|----------------------------------------|------------------|
| **$\lvert 0\rangle$ and $\lvert 1\rangle$** | Just qubit **`0`** and qubit **`1`** | A light switch OFF (`0`) or ON (`1`) |
| **Qubit ($\alpha\lvert 0\rangle + \beta\lvert 1\rangle$)** | A bit that can be **both `0` and `1` at once** until you look at it | A coin spinning in the air (both Heads & Tails until you catch it!) |
| **`H` (Hadamard Gate)** | **"Mix Everything!"** Turns `0` into 50/50 superposition | Tossing the coin into the air |
| **`U_f` (Oracle)** | **"Mystery Function Box"** — tests all inputs at once | A sealed black-box calculator |
| **`⊕` (XOR)** | **"Are they different?"** Same = `0`, Different = `1` | `0⊕0=0`, `1⊕1=0`, `0⊕1=1` |

**That's literally ALL the symbols you need to understand Unit 3!**

---

## 📊 Step 1: The Smart 80/20 Exam Plan

In **2023, 2024, and 2025**, **4 topics appeared in EVERY SINGLE PAPER (100% hit rate)**:
1. **Factoring Integers** *(Easiest marks! Pure school math!)*
2. **Shor's Algorithm**
3. **Grover's Algorithm**
4. **Deutsch / Deutsch–Jozsa Algorithm**

> **Exam Hack:** In the exam, `Q1` OR `Q2` covers Unit 3 (18 marks total). Usually **2 or 3 of those 4 topics** are right there in `Q1` OR `Q2`! Master **Topics 1–4** below first, and you already lock down **12–18 marks**.

![Unit 3 One-Page Visual Memory Map](diagrams/u3_easy_cheat_sheet_map.png)

---

## ✏️ Step 2: How to Write ANY 6-Mark or 9-Mark Answer in the Exam Hall

Never write big messy paragraphs or leave answers blank. Use this exact **5-Part SPPU Answer Skeleton** for every question:

1. **Definition / Goal (2 lines):** What problem does it solve, who invented it, and when?
2. **Classical vs Quantum (2 lines):** Why is a normal computer slow, and how fast is the quantum algorithm?
3. **Neat Circuit / Flowchart Diagram:** Draw the simple 3–4 box diagram shown below! *(Examiners love diagrams — gives 2 instant marks!)*
4. **4–5 Numbered Steps (Plain English):** Start $\to$ Superposition (`H`) $\to$ Box (`Uf`) $\to$ Extract Answer $\to$ Measure.
5. **1 Tiny Concrete Example + 2 Applications:** Write numbers (`56 = 2³×7`, `N=15`, `f(0)=f(1)`). Numbers prove to the examiner you truly understand!

![6 Simple Exam Circuit Diagrams](diagrams/u3_easy_exam_circuits.png)

---

## 🔥 Topic 1 (EASIEST & ASKED 3/3 PAPERS): Factoring Integers

> **Exam Questions Covered:**
> - *"Explain Factoring Integers, with example."* (2023 — 6m, 2024 — 9m)
> - *"Discuss factoring integers with example."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
You already know this from school! Breaking `15` into `3 × 5`, or `56` into `2 × 2 × 2 × 7`, is **Factoring Integers**. It's super easy for small numbers, and almost impossible for huge 600-digit numbers on a normal laptop — which is why **RSA encryption** locks bank passwords using giant numbers!

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **Factoring integers** (prime factorization) is the process of breaking down a composite whole number $N > 1$ into smaller prime numbers that multiply back to give $N$ (e.g., $N = p_1 \times p_2 \times \dots$).
- It is a core problem in number theory and forms the security backbone of **RSA public-key cryptography**.

**2. Steps for Classical Factoring (Trial Division Method):**
1. **Pick the integer $N$** to factor (say $N = 56$).
2. **Trial Division:** Divide $N$ repeatedly by the smallest prime numbers ($2, 3, 5, 7, 11, \dots$).
3. Whenever a prime divides $N$ evenly with remainder `0`, write down that prime factor and keep dividing the quotient until you reach `1` or a prime number.
4. **Special Classical Algorithms:** For massive numbers, Trial Division is too slow, so algorithms like **Pollard's Rho** or **Number Field Sieve (NFS)** are used (still sub-exponential and infeasible for 2048-bit RSA keys).

**3. Worked Classical Example ($N = 56$):**
- $56 \div \mathbf{2} = 28$
- $28 \div \mathbf{2} = 14$
- $14 \div \mathbf{2} = \mathbf{7}$ (7 is prime, stop!)
- **Prime Factorization:** $56 = 2 \times 2 \times 2 \times 7 = \mathbf{2^3 \times 7}$

**4. How Quantum Computing Helps (Shor's Approach + Quick Example $N = 15$):**
- Quantum computers use **Shor's Algorithm** to factor huge numbers exponentially faster by finding the repeating remainder period $r$ of $a^x \bmod N$.
- *Mini Example ($N=15$, pick $a=7$):* Remainders of $7^x \bmod 15$ are `1, 7, 4, 13, 1...` $\implies$ period $r = 4$. Then $\gcd(7^{4/2}-1, 15) = \gcd(48, 15) = \mathbf{3}$ and $\gcd(7^{4/2}+1, 15) = \gcd(50, 15) = \mathbf{5}$. So $15 = 3 \times 5$.

**5. Classical vs Quantum Complexity:**
- **Classical (Trial Division):** Exponential $O(\sqrt{N})$ time.
- **Quantum (Shor's):** Polynomial **$O((\log N)^3)$** time (exponential speedup!).

*(Draw the Classical Factor Tree $56 \to 2 \times 28 \to 2 \times 14 \to 2 \times 7$ from [factoring_integers.png](diagrams/factoring_integers.png) for instant visual polish!)*

---

## 🔥 Topic 2 (ASKED 3/3 PAPERS): Shor's Algorithm

> **Exam Questions Covered:**
> - *"Describe Shor's Algorithm with example."* (2023 — 6m)
> - *"Explain Quantum Part of the Shor's Algorithm."* (2024 — 9m)
> - *"Discuss the working of Shor's algorithm with its significance in breaking classical cryptosystems."* (2025 — 6m)

### 🧠 Understand in 30 Seconds
Imagine a lock opens only if you figure out the **repeat cycle** of a song's beat. Shor (1994) realized factoring a number $N$ is secretly just finding the **repeating cycle length ($r$)** of remainders when you divide powers ($a^1, a^2, a^3, \dots$) by $N$!
- **Part 1 (Normal Laptop):** Picks a random number $a < N$.
- **Part 2 (Quantum Computer — "Quantum Part"):** Uses Superposition + **QFT (Quantum Fourier Transform)** to hear the hidden repeat cycle $r$ in ONE shot!
- **Part 3 (Normal Laptop):** Uses high-school GCD with $r$ to pop out the secret prime factors!

> **Memory Trick for the 4 Quantum Steps:** **S – M – Q – M** = **S**uperposition ($H^{\otimes n}$) $\to$ **M**odular Exp ($a^x \bmod N$) $\to$ Inverse **Q**FT ($\mathrm{QFT}^{-1}$) $\to$ **M**easure period $r$.

### 📝 What to Write Word-for-Word in Exam

**1. Introduction:**
- Proposed by **Peter Shor (1994)**, Shor's algorithm finds the prime factors of a composite integer $N$ in **polynomial time $O((\log N)^3)$** — exponentially faster than the best classical algorithms.

**2. Draw Diagram:**
*(Draw Diagram #4 `Shor's Order-Finding Circuit` from the cheat sheet above: Top wire `|0⟩⊗ⁿ → [H⊗ⁿ] → ● → [QFT⁻¹] → [M]`, Bottom wire `|1⟩ → [aˣ mod N]`!)*

**3. Working Steps (Classical + Quantum):**
- **Step 1 (Classical Guess):** Pick a random number $a < N$. Compute $\gcd(a, N)$. If $>1$, you already found a factor! Otherwise continue.
- **Step 2 (Quantum Part — Period Finding):** Find the smallest positive **period $r$** where $a^r \equiv 1 \pmod N$:
  1. **Initialize** two quantum registers: Work register $|0\rangle^{\otimes n}$ and Target register $|1\rangle$.
  2. **Superposition:** Apply Hadamard gates ($H^{\otimes n}$) to the first register to test all values of $x$ at once.
  3. **Modular Exponentiation:** Compute $f(x) = a^x \bmod N$ into the second register simultaneously for all $x$.
  4. **Inverse QFT ($\mathrm{QFT}^{-1}$):** Apply Inverse Quantum Fourier Transform to convert the repeating cycle into sharp probability peaks.
  5. **Measure:** Measure the first register and use **Continued Fractions** classically to extract the period $r$.
- **Step 3 (Classical Check):** Check that $r$ is **even** and $a^{r/2} \not\equiv -1 \pmod N$. (If not, pick a new $a$ and repeat).
- **Step 4 (Compute Factors):** Compute:
  $$p = \gcd\big(a^{r/2} - 1,\ N\big), \qquad q = \gcd\big(a^{r/2} + 1,\ N\big)$$

**4. Worked Example ($N = 15$):**
- **Step 1:** Choose $a = 7$ (since $\gcd(7, 15) = 1$).
- **Step 2:** Compute remainders of $7^x \bmod 15$:
  - $7^0 \bmod 15 = \mathbf{1}$
  - $7^1 \bmod 15 = 7$
  - $7^2 \bmod 15 = 49 \bmod 15 = 4$
  - $7^3 \bmod 15 = 13$
  - $7^4 \bmod 15 = \mathbf{1}$ $\implies$ Sequence repeats every 4 steps, so **Period $r = 4$**!
- **Step 3:** $r = 4$ is even! And $7^{4/2} = 7^2 = 49 \equiv 4 \neq -1 \pmod{15}$. Valid!
- **Step 4:**
  - $p = \gcd(7^2 - 1, 15) = \gcd(48, 15) = \mathbf{3}$
  - $q = \gcd(7^2 + 1, 15) = \gcd(50, 15) = \mathbf{5}$
  - **Answer:** Factors of $15$ are **$3$ and $5$**!

**5. Significance in Breaking Classical Cryptosystems *(Add this for 2025-style questions!)*:**
- Modern banking, HTTPS, and digital signatures rely on **RSA**, **Diffie–Hellman**, and **ECC (Elliptic Curve)** encryption, which assume factoring huge 2048-bit numbers takes **billions of years** classically.
- Shor's algorithm reduces factoring to **$O((\log N)^3)$ polynomial time**, meaning a large fault-tolerant quantum computer **completely breaks RSA, DH, and ECC**.
- This has triggered the global shift toward **Post-Quantum Cryptography (PQC)** and **Quantum Key Distribution (QKD)**.

---

## 🔥 Topic 3 (ASKED 3/3 PAPERS): Grover's Algorithm

> **Exam Questions Covered:**
> - *"Describe Grover's Algorithm with example."* (2023 — 6m)
> - *"Describe Grover's Algorithm."* (2024 — 9m)
> - *"Discuss how Grover's algorithm is used in searching in unsorted databases?"* (2025 — 6m)

### 🧠 Understand in 30 Seconds
Imagine looking for **one phone number** in an **unsorted** list of **1,000,000** entries.
- **Normal computer:** Checks one by one ➔ average **$N/2 = 500,000$** checks.
- **Grover's Algorithm (Lov Grover, 1996):** Needs only **$\sqrt{N} = 1,000$** checks (**Quadratic Speedup**)!
- **How?** Think of 1,000,000 equal tiny bars.
  1. **Oracle (`Uf`):** Tags the right bar by flipping ONLY that bar upside down (negative `-`).
  2. **Diffusion Operator (`Us`):** Takes the average height of all bars and reflects every bar like a mirror across that average — the upside-down bar **rockets sky-high** while all wrong bars shrink toward zero!

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- Proposed by **Lov Grover (1996)**, Grover's algorithm (Quantum Search Algorithm) searches an **unstructured / unsorted database of $N$ items** to find a marked solution using only **$O(\sqrt{N})$** evaluations instead of classical $O(N)$ (achieving a **quadratic speedup**).

**2. Draw Diagram:**
*(Draw Diagram #3 `Grover's Algorithm` from the cheat sheet above: `|0⟩⊗ⁿ → [H⊗ⁿ] → [Oracle Uf] → [Diffusion Us] (loop √N times) → [Measure]`, plus draw 3 little bar charts: Equal heights $\to$ One negative bar $\to$ One giant positive bar!)*

**3. 4 Steps of Grover's Algorithm:**
1. **Initialization (Superposition):** Put all $n$ input qubits ($N = 2^n$ states) into equal superposition using Hadamard gates ($H^{\otimes n}$). Every item now has equal amplitude $1/\sqrt{N}$.
2. **Apply Oracle ($U_f$):** Marks the target item $|w\rangle$ by flipping its phase sign to negative ($|w\rangle \to -|w\rangle$), leaving all other items positive.
3. **Amplitude Amplification (Diffusion Operator $U_s$):** Performs "inversion about the mean" ($2|s\rangle\langle s| - I$). This boosts the negative target amplitude way up and shrinks the non-target amplitudes.
4. **Repeat & Measure:** Repeat Steps 2 and 3 approximately **$\frac{\pi}{4}\sqrt{N}$ times**, then measure the qubits — the marked item is returned with near-100% probability. Verify the result classically.

**4. Easy Example (Unsorted Database & $N=4$ Mini-Trace):**
- **Database Scale Example:** In an unsorted database of **$N = 1,000,000$** records:
  - Classical linear search takes **$500,000$** steps on average ($1,000,000$ worst case).
  - Grover's algorithm finds the record in just **$\frac{\pi}{4}\sqrt{1,000,000} \approx 785$ iterations** ($O(\sqrt{N})$)!
- **4-Item Trace ($N=4$ items: `00, 01, 10, 11`, target = `11`):**
  1. After $H^{\otimes 2}$, all 4 items have amplitude $+\frac{1}{2}$: `[+0.5, +0.5, +0.5, +0.5]`.
  2. Oracle flips target `11` negative: `[+0.5, +0.5, +0.5, -0.5]`.
  3. Mean of amplitudes $= \frac{0.5 + 0.5 + 0.5 - 0.5}{4} = \mathbf{0.25}$.
  4. Reflecting across `0.25` ($2\times\text{mean} - a_i = 0.5 - a_i$):
     - Wrong items become `0.5 - 0.5 = 0`
     - Target `11` becomes `0.5 - (-0.5) = 1.0` (**100% probability in just 1 step!**)

**5. Applications:** Unsorted database search, optimization (min/max finding), solving SAT/NP problems, and symmetric cryptography attacks (AES key search).

---

## 🔥 Topic 4 (ASKED 3/3 PAPERS): Deutsch & Deutsch–Jozsa Algorithm

> **Exam Questions Covered:**
> - *"Discuss analysis of Deutsch algorithm in details."* (2023 — 6m, 2024 — 9m)
> - *"Compare Deutsch algorithm and Deutsch-Jozsa algorithm."* (2025 — 6m)

### 🧠 Understand in 30 Seconds
Someone hands you a closed mystery box `f(x)` that outputs `0` or `1`. It is promised to be one of two types:
- **Constant:** Always gives the SAME answer (`f(0)=0, f(1)=0` OR `f(0)=1, f(1)=1`).
- **Balanced:** Gives `0` for half the inputs and `1` for the other half (`f(0)=0, f(1)=1` OR `f(0)=1, f(1)=0`).

**The Game:** Tell me whether the box is **Constant** or **Balanced** in as few tries as possible!
- **Normal person (1-bit box):** Checks `f(0)`, then checks `f(1)` = **2 queries**.
- **Deutsch (1985):** Mixes `0` and `1` together (`H` gate), asks the box ONCE, lets the answers collide (`H` gate) = **ONLY 1 QUERY!**
- **Deutsch–Jozsa (1992):** Exact same trick on an **$n$-bit box** ($2^n$ inputs)! Classical needs $2^{n-1}+1$ tries; Quantum STILL needs **1 QUERY!**

### 📝 What to Write Word-for-Word in Exam

**Part A: Deutsch Algorithm (1-Bit Case)**
1. **Problem Statement:** Given a 1-bit oracle $f: \{0,1\} \to \{0,1\}$, determine whether $f$ is **Constant** ($f(0)=f(1)$) or **Balanced** ($f(0) \neq f(1)$). Classically requires **2 queries**; Deutsch solves it in **1 query**.
2. **Draw Diagram:** *(Draw Diagram #1 `Deutsch Algorithm` from the cheat sheet above: `|0⟩ → [H] → [Uf] → [H] → [M]` and `|1⟩ → [H] → [Uf]`).*
3. **5 Steps (with clean State Analysis for 9 marks):**
   - **Step 1 (Initialize):** Two qubits: top qubit $|0\rangle$, bottom qubit $|1\rangle$. State: $|\psi_0\rangle = |0\rangle|1\rangle$.
   - **Step 2 (Superposition):** Apply Hadamard ($H$) to both qubits. Top becomes $\frac{|0\rangle+|1\rangle}{\sqrt{2}}$ and bottom becomes $\frac{|0\rangle-|1\rangle}{\sqrt{2}}$.
   - **Step 3 (Oracle & Phase Kick-Back):** Apply $U_f$. The sign $(-1)^{f(x)}$ kicks back onto the top qubit:
     $$\text{Top qubit} = \frac{(-1)^{f(0)}|0\rangle + (-1)^{f(1)}|1\rangle}{\sqrt{2}}$$
     - If $f(0) = f(1)$ (**Constant**): both signs are identical ($\pm \frac{|0\rangle+|1\rangle}{\sqrt{2}}$).
     - If $f(0) \neq f(1)$ (**Balanced**): signs are opposite ($\pm \frac{|0\rangle-|1\rangle}{\sqrt{2}}$).
   - **Step 4 (Final Hadamard):** Apply $H$ to top qubit (`H` converts $|+\rangle \to |0\rangle$ and $|-\rangle \to |1\rangle$).
   - **Step 5 (Measure):** Measure the top qubit:
     - Result **`0`** $\implies f$ is **Constant**
     - Result **`1`** $\implies f$ is **Balanced**

**Part B: Deutsch vs Deutsch–Jozsa Comparison *(Write this table directly for 2025 Q1c!)*:**

| Parameter | Deutsch Algorithm (1985) | Deutsch–Jozsa Algorithm (1992) |
|-----------|-------------------------|-------------------------------|
| **Input Size** | 1-bit input: $f: \{0, 1\} \to \{0, 1\}$ | $n$-bit input: $f: \{0, 1\}^n \to \{0, 1\}$ |
| **Qubits Required** | $2$ qubits ($1$ input + $1$ ancilla) | $n + 1$ qubits ($n$ input + $1$ ancilla) |
| **Gates Used** | Single-qubit $H$ gates | Multi-qubit tensor Hadamard $H^{\otimes n}$ |
| **Classical Queries (Worst)** | $2$ queries | $2^{n-1} + 1$ queries (exponential!) |
| **Quantum Queries** | **$1$ query** | **$1$ query** |
| **Speedup** | Constant factor ($2 \to 1$) | **Exponential speedup** over deterministic classical |
| **Final Measurement** | `0` = Constant, `1` = Balanced | All zeros `00...0` = Constant; any `1` = Balanced |

---

## ⭐ Topic 5 (ASKED 2/3 PAPERS): Phase Kick-Back

> **Exam Questions Covered:**
> - *"Write a short note on: Phase Kick-Back."* (2023 — 6m)
> - *"Write a short note on Phase Kick-Back and its usage."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
Think of a **control** wire and a **target** wire connected by a controlled gate. Normally you expect the control to change the target. **Phase Kick-Back** happens when the target is a special "mirror" state (**eigenstate**) that refuses to change — so instead of the target flipping, a minus sign (`-1` or phase $e^{i\phi}$) bounces backward and flips the **control qubit's sign**!

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **Phase Kick-Back** is a quantum technique where applying a controlled gate on a target qubit prepared in an **eigenstate** keeps the target unchanged and transfers ("kicks back") the eigenvalue phase shift onto the **control qubit(s)**.

**2. Draw Diagram:** *(Draw Diagram #6 `Phase Kick-Back` from the cheat sheet above: Control $\alpha|0\rangle+\beta|1\rangle$ $\to$ `●` $\to$ $\alpha|0\rangle + e^{i\phi}\beta|1\rangle$, Target $|u\rangle \to [U] \to |u\rangle$).*

**3. How It Works (Simple Example with Oracle $U_f$):**
- Prepare target qubit in $|-\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}}$ and control in $|x\rangle$.
- When oracle $U_f$ computes $|y \oplus f(x)\rangle$:
  - If $f(x) = 0$: target stays $\frac{|0\rangle - |1\rangle}{\sqrt{2}} \implies$ phase **`+1`**.
  - If $f(x) = 1$: target becomes $\frac{|1\rangle - |0\rangle}{\sqrt{2}} = -\frac{|0\rangle - |1\rangle}{\sqrt{2}} \implies$ phase **`-1`**.
- Summary formula: $U_f|x\rangle|-\rangle = (-1)^{f(x)}|x\rangle|-\rangle$. The sign $(-1)^{f(x)}$ attaches to the control qubit $|x\rangle$!

**4. Usages of Phase Kick-Back *(Must write for Nov 2025!)*:**
1. **Deutsch & Deutsch–Jozsa Algorithms:** Encodes $(-1)^{f(x)}$ into input superposition to distinguish constant vs balanced in 1 query.
2. **Grover's Search Algorithm:** Oracle flips the sign of the target state $|w\rangle$ via phase kick-back.
3. **Quantum Phase Estimation (QPE) & Shor's Algorithm:** Kicks eigenvalue phases of $U_a$ back onto the counting register to find period $r$.
4. **Quantum Error Correction:** Detects parity/bit-flip syndromes using ancilla control qubits.

---

## ⭐ Topic 6 (ASKED 2/3 PAPERS): Simon's Algorithm

> **Exam Questions Covered:**
> - *"Explain Simon's Algorithm."* (2023 — 6m)
> - *"Describe Simon's algorithm with example."* (2025 — 6m)

### 🧠 Understand in 30 Seconds
Imagine a black-box function $f(x)$ hides a secret $n$-bit password $s$. Every pair of inputs separated by $s$ (meaning $y = x \oplus s$) produces the **exact same output**!
- **Classical computer:** Keeps guessing random inputs until two outputs match (takes $\approx 2^{n/2}$ guesses).
- **Simon's Algorithm (1994):** Runs the quantum circuit ~$n$ times. Each run gives a clue $y_i$ satisfying $y_i \cdot s = 0 \pmod 2$. Solving $n$ easy equations finds the secret $s$ **exponentially faster**!

### 📝 What to Write Word-for-Word in Exam

**1. Problem Statement:**
- Proposed by **Daniel Simon (1994)**. Given a black-box $f: \{0,1\}^n \to \{0,1\}^n$ promised to have a hidden string $s$ such that $f(x) = f(y)$ if and only if $y = x$ or $y = x \oplus s$ (**1-to-1** if $s=0$, **2-to-1** if $s \neq 0$), find $s$.

**2. Draw Diagram:** *(Draw Diagram #5 `Simon's Algorithm` from the cheat sheet above: `|0⟩⊗ⁿ → [H⊗ⁿ] → [Uf] → [H⊗ⁿ] → [M]` and `|0⟩⊗ⁿ → [Uf]`).*

**3. Algorithm Steps (Quantum + Classical):**
1. **Initialize:** Prepare two $n$-qubit registers in $|0\rangle^{\otimes n}|0\rangle^{\otimes n}$.
2. **Superposition:** Apply $H^{\otimes n}$ to the first register to create all $2^n$ inputs at once.
3. **Query Oracle $U_f$:** Store $f(x)$ in the second register. Both registers are now entangled ($\sum |x\rangle|f(x)\rangle$).
4. **Second Hadamard & Measure:** Apply $H^{\otimes n}$ to the first register and measure it. Interference guarantees the measured string $y$ satisfies **$y \cdot s = 0 \pmod 2$**.
5. **Repeat & Solve Classically:** Repeat steps 1–4 around $n$ times to get $n-1$ independent strings $y_1, y_2, \dots$. Solve the linear equations using **Gaussian elimination** to find the hidden string $s$!

**4. Easy Example ($n = 2$, Hidden Secret $s = 11$):**
- Suppose $f(00) = f(11) = 01$ and $f(01) = f(10) = 10$ (notice $00 \oplus 11 = 11$ and $01 \oplus 11 = 10$, so secret $s = 11$).
- Running Simon's circuit measures $y$ values perpendicular to $s$: either $00$ (ignore) or **`y = 11`**.
- From $y \cdot s = 0 \pmod 2$: $(1 \cdot s_1) \oplus (1 \cdot s_2) = 0 \implies s_1 = s_2$.
- The only non-zero 2-bit answer is **$s = 11$**!

**5. Complexity & Significance:**
- Classical takes exponential $\Omega(2^{n/2})$ queries; Simon's takes **$O(n)$** queries (**exponential speedup**).
- Historically crucial because it directly inspired **Shor's Algorithm**.

---

## ⭐ Topic 7 (GAP TOPIC — 0/3 PAPERS): Probabilistic vs Quantum Algorithms

> **Not asked yet — learn this small 5-point table just in case!**

### 🧠 Understand in 15 Seconds
A **Probabilistic algorithm** is like rolling dice (adds positive probabilities $\ge 0$, so nothing ever cancels). A **Quantum algorithm** acts like ocean waves (uses complex amplitudes that can be `+` or `−`, so wrong paths **cancel out** and right paths **boost up**!).

### 📝 Copy-Ready Exam Table

| Feature | Probabilistic Algorithms | Quantum Algorithms |
|---------|------------------------|-------------------|
| **Basic Unit** | Classical bits (`0` or `1`) | Qubits ($\alpha\lvert 0\rangle + \beta\lvert 1\rangle$) |
| **Randomness / Parallelism** | Uses random numbers / sampling | Uses **Superposition & Entanglement** |
| **Combining Paths** | Adds **non-negative probabilities** ($\sum p_i q_j$, no cancellation) | Adds **complex amplitudes** ($\lvert\sum \alpha_i \beta_j\rvert^2$, allows **interference!**) |
| **Speedup** | Often approximate / faster than deterministic brute force | Exponential (**Shor's**) or Quadratic (**Grover's**) speedup |
| **Examples** | Monte Carlo method, Miller–Rabin primality test | Shor's Algorithm, Grover's Algorithm, Deutsch–Jozsa |

---

## ⚡ Last-Night 2-Minute Revision Card (Keep in Pocket!)

| Algorithm | Inventor (Year) | Input / Problem | Key Trick | Example Number | Speedup |
|-----------|----------------|-----------------|-----------|----------------|---------|
| **Factoring** | Classical + Shor | Break $N$ into primes | Trial Division / Period $r$ | $56 = 2^3 \times 7$ | $O(\sqrt{N}) \to O((\log N)^3)$ |
| **Shor's** | Peter Shor (1994) | Find primes of $N$ | Find period $r$ of $a^x \bmod N$ via **QFT** | $N=15, a=7 \implies r=4 \implies 3, 5$ | Exponential (**Breaks RSA!**) |
| **Grover's** | Lov Grover (1996) | Search $N$ unsorted items | Oracle flips `-` $\to$ Diffusion boosts | $10^6 \to \approx 785$ steps | Quadratic $O(N) \to O(\sqrt{N})$ |
| **Deutsch** | David Deutsch (1985) | 1-bit Constant vs Balanced | $H$ + Phase Kick-Back + $H$ | `0` = Const, `1` = Bal | $2 \to 1$ query |
| **Deutsch–Jozsa** | Deutsch & Jozsa (1992) | $n$-bit Constant vs Balanced | Same with $H^{\otimes n}$ | `00..0` = Const, else Bal | $2^{n-1}+1 \to 1$ query |
| **Phase Kick-Back** | Sub-technique | Transfer target sign to control | Target in eigenstate $\lvert -\rangle$ | $U_f\lvert x\rangle\lvert -\rangle = (-1)^{f(x)}\lvert x\rangle\lvert -\rangle$ | Enables Deutsch & Grover |
| **Simon's** | Daniel Simon (1994) | Find hidden XOR string $s$ | Measure $y$ where $y\cdot s=0$, Gauss elim | $s=11$, $f(00)=f(11)$ | $\Omega(2^{n/2}) \to O(n)$ |
