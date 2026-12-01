# 🧱 QAI Unit III — Prerequisites & Foundations (Start Here!)

> **Don't know any quantum computing basics? Start right here.**
> This guide teaches every concept you need for **Unit III: Quantum Algorithms** from scratch — using simple analogies, clean generated diagrams, and step-by-step math drawn from *Kaye, Laflamme & Mosca* and *Nielsen & Chuang*.
> **Read this FIRST, then go to [QAI_Unit3_Answers.md](QAI_Unit3_Answers.md).**

---

## 📌 How Unit III Fits Together

Every algorithm in Unit III (**Deutsch, Deutsch–Jozsa, Simon's, Shor's, Grover's**) is built from the exact same 5 building blocks:

1. **Qubits & Bloch Sphere** (the data)
2. **Superposition & Entanglement** (how qubits explore all answers at once)
3. **Quantum Gates & Circuits** (how we manipulate qubits)
4. **Eigenstates, Phase Kick-Back & Interference** (the secret trick that makes correct answers stand out)
5. **Modular Arithmetic** (basic number math needed for Shor's & Factoring)

Once these 5 pieces click visually, every algorithm in Unit III becomes straightforward!

---

## 1. Classical Bit vs Qubit & The Bloch Sphere

### Classical Bit
A **classical bit** is like a standard light switch: it can only be **0 (OFF)** or **1 (ON)** at any moment.
- $n$ classical bits can represent $2^n$ possible combinations, **but a classical computer can only hold ONE combination at a time**.

### Qubit (Quantum Bit)
A **qubit** is the basic unit of quantum information (built from electron spin, photon polarization, or superconducting loops). Unlike a classical bit, a qubit can exist in a linear combination (**superposition**) of **both $|0\rangle$ and $|1\rangle$ simultaneously**:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

Where:
- $|\psi\rangle$ = the quantum state of the qubit
- $\alpha, \beta \in \mathbb{C}$ = complex numbers called **probability amplitudes**
- $|\alpha|^2$ = probability of measuring `0`
- $|\beta|^2$ = probability of measuring `1`
- **Normalization rule:** $|\alpha|^2 + |\beta|^2 = 1$ (total probability must be 100%)

### Visualizing a Qubit: The Bloch Sphere
Just as any point on Earth has a latitude ($\theta$) and longitude ($\phi$), any single-qubit pure state can be drawn as an arrow pointing to a point on a 3D unit sphere called the **Bloch Sphere**:

$$|\psi\rangle = \cos\left(\frac{\theta}{2}\right)|0\rangle + e^{i\phi}\sin\left(\frac{\theta}{2}\right)|1\rangle$$

![Qubit on the Bloch Sphere](diagrams/qubit_bloch_v4_1795931632257.jpg)

**How to read the Bloch Sphere:**
- **North Pole ($+Z$):** $|0\rangle$
- **South Pole ($-Z$):** $|1\rangle$
- **Equator ($+X / -X$):** Equal superpositions $|+\rangle = \frac{|0\rangle+|1\rangle}{\sqrt{2}}$ and $|-\rangle = \frac{|0\rangle-|1\rangle}{\sqrt{2}}$
- **Angle $\theta$ (Polar):** Controls probability of 0 vs 1
- **Angle $\phi$ (Azimuthal):** Controls the **relative phase** ($e^{i\phi}$), which drives quantum interference!

### Key Comparison

| Feature | Classical Bit | Qubit |
|---------|--------------|-------|
| **Possible Values** | Definitely `0` OR `1` | $\alpha\lvert 0\rangle + \beta\lvert 1\rangle$ (both simultaneously) |
| **Data per $n$ units** | 1 state of $n$ bits at a time | $2^n$ states in parallel superposition |
| **Reading / Measurement** | Safe (does not disturb bit) | Collapses superposition to `0` or `1` |
| **Copying** | Can be copied freely | Cannot be copied (**No-Cloning Theorem**) |
| **Operations** | Can be irreversible (`AND`, `OR`) | Always **reversible / unitary** |

---

## 2. Superposition & Quantum Entanglement

![Superposition and Entanglement Explained](diagrams/superposition_entanglement.png)

### 2.1 Superposition ("Spinning Coin")
- While a coin lies on a table, it is clearly Heads (`0`) or Tails (`1`).
- While a coin is **spinning in the air**, it is effectively in a blend of both until caught (**measured**).
- If a qubit is in $|+\rangle = \frac{1}{\sqrt{2}}|0\rangle + \frac{1}{\sqrt{2}}|1\rangle$:
  - Probability of `0` = $\left|\frac{1}{\sqrt{2}}\right|^2 = \frac{1}{2} = 50\%$
  - Probability of `1` = $\left|\frac{1}{\sqrt{2}}\right|^2 = \frac{1}{2} = 50\%$

**Why it matters — Quantum Parallelism:**
With $n$ qubits, applying Hadamard gates creates an **equally weighted superposition of all $2^n$ states** in just $n$ steps:

| Number of Qubits ($n$) | Simultaneous States ($2^n$) |
|------------------------|-----------------------------|
| $n = 1$ | $2$ states ($\lvert 0\rangle, \lvert 1\rangle$) |
| $n = 2$ | $4$ states ($\lvert 00\rangle, \lvert 01\rangle, \lvert 10\rangle, \lvert 11\rangle$) |
| $n = 10$ | $1,024$ states |
| $n = 50$ | Over $10^{15}$ (1 quadrillion) states |

### 2.2 Entanglement ("Quantum Twins")
**Entanglement** links two or more qubits so deeply that they can **no longer be described independently** — measuring one **instantly determines** the state of the other, regardless of distance.

The most famous entangled state is the **Bell State ($|\Phi^+\rangle$)** (created by applying `H` to Qubit A then `CNOT`):

$$|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$$

- If you measure Qubit A and get `0` ➔ Qubit B **must** be `0` (100% certainty)
- If you measure Qubit A and get `1` ➔ Qubit B **must** be `1` (100% certainty)
- **Where used in Unit III:** Inside Oracles ($U_f$), Simon's Algorithm, and Shor's Period Finding (where the input register and output register become entangled!).

---

## 3. Essential Linear Algebra & Dirac (Bra-Ket) Notation

Quantum states are just **vectors**, and quantum gates are just **matrices**.

### 3.1 Bra-Ket Cheat Sheet

| Notation | Name | Mathematical Meaning |
|----------|------|---------------------|
| $\lvert 0\rangle$ | Ket zero | Column vector $\begin{pmatrix} 1 \\ 0 \end{pmatrix}$ |
| $\lvert 1\rangle$ | Ket one | Column vector $\begin{pmatrix} 0 \\ 1 \end{pmatrix}$ |
| $\langle\psi\rvert$ | Bra psi | Row vector (conjugate transpose of $\lvert\psi\rangle$) |
| $\lvert +\rangle$ | Ket plus | $\frac{1}{\sqrt{2}}(\lvert 0\rangle + \lvert 1\rangle) = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}$ |
| $\lvert -\rangle$ | Ket minus | $\frac{1}{\sqrt{2}}(\lvert 0\rangle - \lvert 1\rangle) = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}$ |
| $\langle\psi\vert\phi\rangle$ | Inner product | Dot product (measures overlap/similarity; 0 = orthogonal) |
| $\lvert a\rangle \otimes \lvert b\rangle$ | Tensor product | Combines qubits into multi-qubit state $\lvert ab\rangle$ |

### 3.2 Tensor Product Example (Combining 2 Qubits)
$$|0\rangle \otimes |1\rangle = |01\rangle = \begin{pmatrix} 1 \\ 0 \end{pmatrix} \otimes \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} 1\cdot 0 \\ 1\cdot 1 \\ 0\cdot 0 \\ 0\cdot 1 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \\ 0 \\ 0 \end{pmatrix}$$

And for two qubits both in $|0\rangle$ after `H` gates:
$$|+\rangle \otimes |+\rangle = \frac{|0\rangle+|1\rangle}{\sqrt{2}} \otimes \frac{|0\rangle+|1\rangle}{\sqrt{2}} = \frac{1}{2}\big(|00\rangle + |01\rangle + |10\rangle + |11\rangle\big)$$

### 3.3 Unitary Operators, Eigenstates & Eigenvalues *(CRITICAL for Phase Kick-Back & Shor's!)*
1. **Unitary Matrix ($U$):** Every quantum gate $U$ satisfies:
   $$U^\dagger U = U U^\dagger = I$$
   Where $U^\dagger$ is the conjugate transpose. Because $U^{-1} = U^\dagger$ always exists, **every quantum operation is reversible** and preserves total probability ($\sum |\alpha_i|^2 = 1$).
2. **Eigenstate & Eigenvalue:** A state $|u\rangle$ is an **eigenstate (eigenvector)** of gate $U$ if applying $U$ leaves the direction unchanged and only multiplies it by a complex phase number $\lambda = e^{i\phi}$:
   $$U|u\rangle = \lambda|u\rangle = e^{i\phi}|u\rangle$$
   - **Crucial Example 1:** $|-\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}}$ is an eigenstate of the **NOT ($X$) gate** with eigenvalue **$-1$**:
     $$X|-\rangle = \frac{1}{\sqrt{2}}(X|0\rangle - X|1\rangle) = \frac{1}{\sqrt{2}}(|1\rangle - |0\rangle) = -|-\rangle$$
   - **Crucial Example 2:** $|1\rangle$ is an eigenstate of the **$Z$ gate** with eigenvalue **$-1$** ($Z|1\rangle = -|1\rangle$).

> **Why this matters:** In **Phase Kick-Back**, when we feed an eigenstate like $|-\rangle$ into the target wire of a controlled gate, the target does NOT change — its eigenvalue ($-1$ or $e^{i\phi}$) "kicks back" onto the control qubit!

---

## 4. Essential Quantum Gates

**Quantum gates** are the building blocks of quantum circuits (like `AND`, `OR`, `NOT` in digital logic).

![Essential Quantum Gates](diagrams/quantum_gates_fixed_1795931529389.jpg)

### Quick Breakdown of Each Gate

1. **Hadamard Gate ($H$) — "The Superposition Creator":**
   - $H|0\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}} = |+\rangle$
   - $H|1\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}} = |-\rangle$
   - **Self-inverse ($H^2 = I$):** Applying $H$ twice returns the original state ($H|+\rangle = |0\rangle$, $H|-\rangle = |1\rangle$). This is used at the end of Deutsch, Deutsch–Jozsa, Simon's, and Grover's!
   - **General $n$-qubit Hadamard Transform ($H^{\otimes n}$)** *(Formula you MUST memorize for DJ & Simon's)*:
     $$H^{\otimes n}|0\rangle^{\otimes n} = \frac{1}{\sqrt{2^n}}\sum_{x \in \{0,1\}^n} |x\rangle$$
     $$H^{\otimes n}|x\rangle = \frac{1}{\sqrt{2^n}}\sum_{z \in \{0,1\}^n} (-1)^{x \cdot z}|z\rangle$$
     *(where $x \cdot z = x_1 z_1 \oplus x_2 z_2 \oplus \dots \oplus x_n z_n$ is the bitwise dot product mod 2).*

2. **Pauli-$X$ Gate — "Quantum NOT":**
   - $X|0\rangle = |1\rangle$, $X|1\rangle = |0\rangle$ (bit flip).

3. **Pauli-$Z$ Gate — "Phase Flip":**
   - $Z|0\rangle = |0\rangle$, $Z|1\rangle = -|1\rangle$.
   - Does not flip `0↔1`, only flips the **sign (phase)** of $|1\rangle$. Also notice: $H X H = Z$ and $H Z H = X$!

4. **CNOT (CX) Gate — "Controlled-NOT":**
   - Acts on 2 qubits (**Control** `●` and **Target** `⊕`): $|c, t\rangle \to |c, t \oplus c\rangle$.
   - Flips the target qubit **if and only if** the control qubit is $|1\rangle$. Creates entanglement!

5. **Toffoli Gate (CCNOT) — "Double-Controlled NOT":**
   - Acts on 3 qubits (**2 Controls, 1 Target**): flips target iff BOTH controls are `1`. Universal for classical reversible computation and used inside quantum oracles & Grover's diffusion operator!

6. **Phase Gate ($S$):**
   - Adds a $90^\circ$ ($\pi/2$) phase ($i$) to $|1\rangle$: $S|0\rangle = |0\rangle,\ S|1\rangle = i|1\rangle$.

---

## 5. Quantum Circuits, Measurement, Oracles & Interference

![Quantum Circuits, Oracles and Interference](diagrams/circuit_oracle_interference.png)

### 5.1 Reading a Quantum Circuit (Panel A)
- **Horizontal lines:** Qubits. Time moves strictly **left $\to$ right**.
- **Top lines:** Usually input / control register ($|x\rangle$). **Bottom lines:** Output / target / ancilla register ($|y\rangle$).
- **Boxes (`H`, `X`, `Uf`):** Unitary gates applied sequentially.
- **Meter (`M`):** **Measurement** — collapses $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ to classical `0` (prob $|\alpha|^2$) or `1` (prob $|\beta|^2$). Once collapsed, superposition is gone!

### 5.2 Quantum Oracles — Black-Box Functions (Panel B)
Algorithms like Deutsch, Deutsch–Jozsa, Simon's, and Grover's ask questions about an unknown function $f(x)$. Because quantum gates must be **reversible**, we wrap $f(x)$ inside a unitary **Quantum Oracle ($U_f$)**:

$$U_f : |x\rangle|y\rangle \longrightarrow |x\rangle|y \oplus f(x)\rangle$$

- $|x\rangle$ stays unchanged on the top wire (so we can undo/reverse the circuit!).
- $|y\rangle$ gets XORed with $f(x)$ on the bottom wire. If $|y\rangle = |0\rangle$, the bottom wire outputs $|f(x)\rangle$.
- **Why reversible matters:** Classical functions like $f(x) = \text{const}$ lose input information, so they aren't directly reversible. Keeping $|x\rangle$ makes $U_f$ reversible ($U_f \cdot U_f = I$)!

### 5.3 Quantum Interference (Panel C)
Because amplitudes $\alpha, \beta$ can be **positive, negative, or complex**:
- **Constructive Interference:** Amplitudes with the **same sign** add up (e.g., $\frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}} = \sqrt{2}$), boosting the probability of measuring the **correct answer** toward 100%.
- **Destructive Interference:** Amplitudes with **opposite signs** cancel out (e.g., $+\frac{1}{2} - \frac{1}{2} = 0$), wiping out **wrong answers** to 0% probability!

---

## 6. Modular Arithmetic & Universal Algorithm Blueprint

![Math Prerequisites and 5-Step Quantum Algorithm Template](diagrams/math_and_algorithm_template.png)

### 6.1 Number Theory Terms Needed for Shor's & Factoring Integers

| Term | Meaning | Concrete Example |
|------|---------|------------------|
| **Modulo (`a mod N`)** | Remainder when $a$ is divided by $N$ | $17 \bmod 5 = 2$ (since $17 = 3\times 5 + 2$); $49 \bmod 15 = 4$ |
| **Bitwise XOR (`⊕`)** | Bit-by-bit addition without carry ($0\oplus 0=0,\ 1\oplus 1=0,\ 0\oplus 1=1$) | $101 \oplus 110 = 011$ |
| **Bitwise Dot Product (`x · y mod 2`)** | $(x_1 y_1 + x_2 y_2 + \dots + x_n y_n) \bmod 2$ | $11 \cdot 10 = (1\cdot 1 + 1\cdot 0) \bmod 2 = 1$ |
| **GCD($a, N$)** | Greatest Common Divisor (computed fast via Euclid's Algorithm) | $\gcd(48, 15) = 3$; $\gcd(50, 15) = 5$ |
| **Coprime** | Two numbers with $\gcd(a, N) = 1$ (no shared factor $> 1$) | $7$ and $15$ are coprime ($\gcd(7,15)=1$) |
| **Order / Period ($r$) of $a \bmod N$** | Smallest positive integer $r > 0$ such that $a^r \equiv 1 \pmod N$ | Powers of $7 \bmod 15$: $7^1=7, 7^2=4, 7^3=13, \mathbf{7^4=1} \implies r=4$ |

### 6.2 Complexity & Speedups Quick Reference

| Notation | Name | Speedup Meaning | Unit III Example |
|----------|------|-----------------|------------------|
| $O(1)$ | Constant | 1 query regardless of $N$ | **Deutsch / Deutsch–Jozsa** (vs $2^{n-1}+1$ classical) |
| $O(n)$ | Linear in bits $n$ | Exponentially faster than $O(2^{n/2})$ | **Simon's Algorithm** |
| $O((\log N)^3)$ | Polynomial in digits | Exponentially faster than classical factoring | **Shor's Algorithm** |
| $O(\sqrt{N})$ | Square-root | Quadratically faster than $O(N)$ unsorted search | **Grover's Algorithm** |

---

## ✅ Final Pre-Unit III Readiness Check

Make sure these 6 ideas make sense before opening `QAI_Unit3_Answers.md`:
- [ ] A qubit $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ holds both `0` and `1` simultaneously, visualized on the **Bloch Sphere**.
- [ ] **$H$ gate** puts $|0\rangle \to |+\rangle$ and $|1\rangle \to |-\rangle$, and $H^2 = I$.
- [ ] **Entanglement** (`H` + `CNOT`) creates correlated multi-qubit states like $|\Phi^+\rangle = \frac{|00\rangle+|11\rangle}{\sqrt{2}}$.
- [ ] **Quantum Oracle $U_f$** maps $|x\rangle|y\rangle \to |x\rangle|y \oplus f(x)\rangle$ cleanly and reversibly.
- [ ] **Eigenstate + Phase Kick-Back:** Feeding an eigenstate ($U|u\rangle = e^{i\phi}|u\rangle$) kicks $e^{i\phi}$ back onto the control qubit!
- [ ] **Interference** combines positive & negative amplitudes to cancel wrong answers and amplify the right one before measurement.

👉 **You are now ready! Open [QAI_Unit3_Answers.md](QAI_Unit3_Answers.md) to go through Unit III subtopics and PYQs one by one in sequence.**
