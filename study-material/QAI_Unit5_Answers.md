# 🔐 QAI Unit V: Quantum Information Processing — Complete Answers (Subtopic by Subtopic)

> **Subject:** Quantum Artificial Intelligence (417523A) — SPPU B.E. AI & DS (Sem VII)
> **Unit V Syllabus Sequence:**
> *Classical Error Correction:*
> 1. The Error Model Encoding *(Asked in Nov 2023)*
> 2. Error Recovery
> 3. The Classical Three-Bit Code *(Asked in Nov 2023, Nov 2025)*
> 4. Fault Tolerance (+ Case Study: NISQ) *(Asked in Nov 2023, Nov 2025)*
>
> *Quantum Information:*
> 5. Quantum Teleportation *(Asked in Nov 2024, Nov 2025)*
> 6. Quantum Dense Coding *(Asked in ALL 3 papers!)*
> 7. Quantum Key Distribution *(Asked in Nov 2023, Nov 2025)*
> 8. Noise and Error Models in Quantum Systems *(Asked in Nov 2024)*
> 9. Quantum Cryptography and Secure Communication *(Asked in ALL 3 papers!)*
>
> **Easy Decoder Link:** Check [QAI_Unit5_Easy_Exam_Guide.md](QAI_Unit5_Easy_Exam_Guide.md) first if you want a 60-second beginner decoder and quick 30-second pen-and-paper exam sketches!

---

## Subtopic 1: The Error Model Encoding

> **Frequency:** 1/3 papers (Nov 2023 Q5a) + Core Syllabus Topic 1 — **HIGH PRIORITY!**

### Q1. "What are some practical challenges and limitations associated with error model encoding in quantum computing." *(Nov 2023 — 6 marks)*

#### 💡 Simple Intuition
Before sending important data through noisy space, we pack it into an error-resistant code (**Error Model Encoding** — like wrapping a glass mug in bubble wrap). In classical computers, "bubble wrap" is super easy: just **copy** the bit three times (`0 -> 000`) and check copies whenever needed. In quantum computers, physics blocks all three classical tricks: you **cannot copy qubits** (No-Cloning), **looking at qubits ruins their state** (Measurement Collapse), and errors aren't just `0 -> 1` flips — qubits can drift by any **continuous angle**!

![Error Model Encoding and Quantum Practical Challenges](diagrams/u5_error_model_encoding.png)

#### 1. Classical Error Model Encoding Foundation (From `QAI-5.pdf` & Kaye §10.1–10.2)
- **What is Error Model Encoding?** Designing encoding schemes ($k \to k_{\text{enc}}$) tailored to specific error patterns occurring in communication or memory channels so corrupted words can still be uniquely mapped back to the original message.
- **Three Classical Error Models:**
  1. **Bit-Flip Errors:** Individual bits independently invert ($0 \leftrightarrow 1$) with probability $p$.
  2. **Burst Errors:** Contiguous clusters of bits get corrupted together (e.g., wireless interference or physical scratches).
  3. **Dependent Errors:** Probability of an error depends on previous bit errors or spatial neighbors.
- **Mathematical Condition for Error Correction:** Given an error set $\{E_i^C\}$, a code can distinguish and correct errors iff distinct codewords under allowed errors never collide:
  $$E_i^C(k_{\text{enc}}) \neq E_j^C(l_{\text{enc}}) \quad \text{for all messages } k \neq l$$
- **Encoding Process & Techniques:** **Encoding** (redundancy via Repetition, Hamming, Reed–Solomon, Checksums) $\to$ **Transmission** $\to$ **Decoding** $\to$ **Detection & Correction**.

#### 2. Three Fundamental Quantum Hurdles (Theory vs Classical Encoding)
Encoding an arbitrary unknown quantum state $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ into an encoded state $\lvert\psi_{\text{enc}}\rangle = U_{\text{enc}}(\lvert\psi\rangle\lvert 00\dots 0\rangle)$ collides with three laws of quantum mechanics:

1. **No-Cloning Theorem:**
   - Classical codes copy data freely ($0 \to 000$). By the linearity of unitary evolution, no quantum circuit $U$ can duplicate an unknown state:
     $$U(\lvert\psi\rangle\lvert 0\rangle) \neq \lvert\psi\rangle\lvert\psi\rangle$$
   - *Quantum Workaround:* Instead of cloning $\lvert\psi\rangle \to \lvert\psi\rangle^{\otimes 3}$, we **entangle** the data qubit with zeroed ancilla qubits using CNOT gates to create logical states like $\alpha\lvert 000\rangle + \beta\lvert 111\rangle$.
2. **Measurement Destroys Quantum Information (Wavefunction Collapse):**
   - Measuring encoded data directly collapses superpositions $\alpha\lvert 0\rangle + \beta\lvert 1\rangle$ into a classical outcome `0` or `1`, permanently erasing the amplitudes $\alpha, \beta$.
   - *Quantum Workaround:* Perform **Syndrome Measurement** — measure multi-qubit parity observables (like $M_1 = Z_1 Z_2, M_2 = Z_2 Z_3$) onto extra helper ancilla qubits to identify *which* error occurred without ever collapsing $\alpha, \beta$.
3. **Continuous Nature of Quantum Errors:**
   - Classical errors are discrete (`0` or `1` bit flips). A qubit state vector on the Bloch sphere can suffer an infinite continuum of arbitrarily small rotation/phase errors ($E = c_0 I + c_1 X + c_2 Y + c_3 Z$).
   - *Quantum Workaround (**Error Digitization**):* Measuring discrete parity syndromes projects any arbitrary continuous error cleanly onto a discrete Pauli error from $\{I, X, Z, XZ\}$.

#### 3. Practical Hardware & Engineering Limitations *(Directly answers Nov 2023 Q5a!)*
1. **Extreme Physical Qubit Overhead:**
   - Basic bit-flip or phase-flip codes require 3 qubits; the **Steane CSS Code** requires **7 qubits**; the **Shor Code** requires **9 physical qubits** to guard just 1 logical qubit against arbitrary single-qubit errors; practical **Surface Codes** demand **hundreds to thousands of physical qubits per logical qubit**.
2. **Noisy Encoding & Syndrome Circuits:**
   - The `CNOT` and Hadamard gates used to encode states and extract syndromes are themselves noisy and can inject new errors faster than they remove them unless gate error stays below the fault-tolerant threshold.
3. **Real-Time Classical Decoding Latency:**
   - Classical decoders must analyze syndrome bits and apply recovery gates **faster than qubit coherence times ($T_1, T_2$)** — often within nanoseconds to microseconds.
4. **Correlated / Multi-Qubit Burst Errors & Crosstalk:**
   - Most textbook error-model encodings assume independent single-qubit errors; real hardware suffers spatial crosstalk, leakage out of $\{\lvert 0\rangle, \lvert 1\rangle\}$, and correlated burst noise that defeat simple encodings.
5. **Lack of Error-Free Memory & Cryogenic Constraints:**
   - Control wiring heat dissipation, readout inaccuracies (SPAM errors), and limited nearest-neighbor chip connectivity add extra `SWAP` gate overhead when building error-correcting blocks.

---

## Subtopic 2: Error Recovery

> **Syllabus Topic 2** *(Companion to Error Model Encoding & Classical Three-Bit Code — `QAI-5.pdf` pp. 6–32)*

### Expected / Syllabus Question: "Explain Error Recovery techniques in classical systems and how Syndrome-based Error Recovery works in quantum error correction." *(Expected 5–6 marks)*

#### 💡 Simple Intuition
Detecting a typo only tells you *something broke*; **Error Recovery** actually fixes it! Classically, computers either **ask the sender to re-send** (`ARQ`) or use embedded mathematical checksums (**Hamming / Reed–Solomon**) to repair damaged bits immediately. Quantumly, since measuring data ruins superposition, recovery checks **parity syndromes** on ancilla qubits and applies the inverse Pauli gate (`X` or `Z`) cleanly!

![Error Recovery in Classical and Quantum Systems](diagrams/u5_error_recovery.png)

#### 1. Classical Error Recovery Methods (From `QAI-5.pdf` pp. 6–11)
1. **Error Detection Techniques:** Identify corrupted data prior to recovery:
   - *Parity Check:* Adds 1 extra parity bit (even/odd sum of `1`s) to flag single-bit errors.
   - *Checksums & CRC (Cyclic Redundancy Check):* Uses polynomial division remainder to reliably detect multi-bit and burst errors.
2. **Forward Error Correction (FEC):** Adds structured redundancy so the receiver corrects errors locally **without retransmission**:
   - *Repetition Codes, Hamming Codes, BCH Codes, and Reed–Solomon Codes* (widely used in QR codes, CDs/SSDs, deep-space telemetry).
3. **Automatic Repeat reQuest (ARQ):** When an error is detected via CRC or acknowledgment timeout, the receiver discards the packet and requests retransmission (used in TCP/reliable networking).
4. **Interleaving & Hybrid ARQ:**
   - *Interleaving* rearranges bit order across multiple blocks so a burst error affects only 1 bit per codeword (making FEC fixable).
   - *Hybrid Recovery* combines FEC first and triggers ARQ only when errors exceed FEC capacity.

#### 2. Quantum Error Recovery: 4-Step Syndrome Cycle (3-Qubit Bit-Flip Code Example)
Suppose logical qubit $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ is encoded into 3 qubits: $\lvert\psi_L\rangle = \alpha\lvert 000\rangle + \beta\lvert 111\rangle$. To recover from any single bit-flip error $X_i$ without destroying $\alpha, \beta$:

1. **Encode:** $\alpha\lvert 000\rangle + \beta\lvert 111\rangle$.
2. **Parity Syndrome Measurement ($M_1 = Z_1 Z_2, \; M_2 = Z_2 Z_3$):**
   Instead of reading individual qubits, measure two parity checks (`0` = same, `1` = different) into ancilla qubits.
3. **Syndrome Lookup & Recovery Gate Application:**

| Syndrome ($M_1 M_2$) | Physical Meaning (Parity Check) | Corrupted Encoded State | Recovery Gate Applied |
| :---: | :--- | :--- | :--- |
| **`00`** | All three qubits match | $\alpha\lvert 000\rangle + \beta\lvert 111\rangle$ (No error) | **$I$** (Do nothing) |
| **`10`** | Qubit 1 differs from Qubit 2 ($M_1=1, M_2=0$) | $\alpha\lvert 100\rangle + \beta\lvert 011\rangle$ ($X_1$ error) | **$X_1$** (Flip Qubit 1) |
| **`11`** | Qubit 2 differs from BOTH 1 & 3 ($M_1=1, M_2=1$) | $\alpha\lvert 010\rangle + \beta\lvert 101\rangle$ ($X_2$ error) | **$X_2$** (Flip Qubit 2) |
| **`01`** | Qubit 3 differs from Qubit 2 ($M_1=0, M_2=1$) | $\alpha\lvert 001\rangle + \beta\lvert 110\rangle$ ($X_3$ error) | **$X_3$** (Flip Qubit 3) |

4. **General Quantum Recovery (Phase-Flip & Shor 9-Qubit Code):**
   - For **phase-flip ($Z$)** errors, apply Hadamards to encode into $\{\lvert +++\rangle, \lvert ---\rangle\}$, turning $Z$ errors into bit flips in the $\{\lvert +\rangle, \lvert -\rangle\}$ basis.
   - Concatenating both (**Shor's 9-Qubit Code**) corrects **any arbitrary single-qubit error** ($X, Z$, or $Y = iXZ$).

---

## Subtopic 3: The Classical Three-Bit Code

> **Frequency:** 2/3 papers (Nov 2023 Q5c, Nov 2025 Q6c) — **HIGH PRIORITY!**

### Q1. "Discuss the Classical Three-Bit Code." *(Nov 2023 — 5 marks)*
### Q2. "Write a note on classical three bit code." *(Nov 2025 — 5 marks)*

#### 💡 Simple Intuition
If a phone connection is crackly and each word has a 10% chance of getting distorted, what do you naturally do? You repeat yourself **three times**: instead of saying `"0"`, you say `"0, 0, 0"`! Even if static flips one of the three copies (e.g., `"0, 1, 0"`), the listener sees **two 0s and one 1**, takes a **majority vote**, and gets `"0"` right! Error drops from $10\%$ down to just $2.8\%$!

![Classical Three-Bit Repetition Code BSC Channel and Majority Vote](diagrams/u5_three_bit_code.png)

#### 1. Channel Error Model: Binary Symmetric Channel (BSC)
- A noisy classical communication wire or storage device is modeled as a **Binary Symmetric Channel (BSC)**:
  - Each transmitted bit **flips independently** ($0 \to 1$ or $1 \to 0$) with probability **$p$** (also denoted $p_e$).
  - Each bit remains **unchanged** with probability **$1 - p$**.
- Without any encoding, the transmission error probability is simply **$p$**.

#### 2. Encoding & Majority-Vote Decoding Procedure
1. **Encoding (Redundancy Factor $3$):** Map each 1-bit message $k \in \{0, 1\}$ to a 3-bit codeword:
   $$0 \longrightarrow 000, \qquad 1 \longrightarrow 111$$
   *(In reversible logic / quantum notation, two CNOT gates copy control bit $\lvert k\rangle$ onto two zeroed ancillas $\lvert 0\rangle\lvert 0\rangle \to \lvert kkk\rangle$.)*
2. **Transmission:** Send all 3 bits through the noisy BSC (each bit flips independently with probability $p$).
3. **Decoding (Majority Voting Rule):** Count the bits in the received word $y_1 y_2 y_3$ and output whichever symbol appears $\ge 2$ times:
   - Received $\in \{000, 100, 010, 001\} \implies$ Decode **`0`** *(succeeds if 0 or 1 bit flips!)*
   - Received $\in \{111, 011, 101, 110\} \implies$ Decode **`1`** *(succeeds if 0 or 1 bit flips!)*

#### 3. Exhaustive Error Analysis Table (When Codeword `000` Is Sent)

| Received Word | Number of Bit Flips | Occurrence Probability | Majority Vote Output | Recovery Result |
| :---: | :---: | :--- | :---: | :--- |
| **`000`** | $0$ flips | $(1 - p)^3$ | **`0`** | ✅ Correctly Recovered |
| **`100`** | $1$ flip (bit 1) | $p(1 - p)^2$ | **`0`** | ✅ Corrected |
| **`010`** | $1$ flip (bit 2) | $p(1 - p)^2$ | **`0`** | ✅ Corrected |
| **`001`** | $1$ flip (bit 3) | $p(1 - p)^2$ | **`0`** | ✅ Corrected |
| **`110`** | $2$ flips (bits 1, 2) | $p^2(1 - p)$ | **`1`** | ❌ Unrecoverable Fail |
| **`101`** | $2$ flips (bits 1, 3) | $p^2(1 - p)$ | **`1`** | ❌ Unrecoverable Fail |
| **`011`** | $2$ flips (bits 2, 3) | $p^2(1 - p)$ | **`1`** | ❌ Unrecoverable Fail |
| **`111`** | $3$ flips (all bits) | $p^3$ | **`1`** | ❌ Unrecoverable Fail |

#### 4. Mathematical Proof of Reliability Improvement (Kaye §10.1 & `QAI-5.pdf`)
- **Total Unrecoverable Error Probability** (failure occurs iff $2$ or $3$ bits flip simultaneously):
  $$P_{\text{error}} = \binom{3}{2} p^2(1 - p) + p^3 = 3p^2(1 - p) + p^3 = \mathbf{3p^2 - 2p^3}$$
- **When Encoding Helps:**
  $$3p^2 - 2p^3 < p \iff p < 0.5$$
  Notice the error probability drops quadratically from $O(p)$ down to **$O(p^2)$**!
- **Numerical Verification:** Suppose channel flip rate is $p = 0.1$ ($10\%$ unencoded error):
  $$P_{\text{error}} = 3(0.1)^2 - 2(0.1)^3 = 0.03 - 0.002 = \mathbf{0.028} \text{ (only } 2.8\% \text{ — over } 3.5\times \text{ safer!)}$$

#### 5. Advantages & Limitations
- **Advantages:** Simplest conceptual Forward Error Correction code; guarantees full correction of any single-bit error ($t = 1$); minimal encoding/decoding logic.
- **Limitations:** Poor code rate ($R = 1/3$, requiring $3\times$ bandwidth/bits); fails whenever $\ge 2$ bits flip (weak against burst errors); **cannot be directly copied for qubits** due to the No-Cloning Theorem.

---

## Subtopic 4: Fault Tolerance

> **Frequency:** 2/3 papers (Nov 2023 Q6c, Nov 2025 Q5b) — **HIGH PRIORITY!**

### Q1. "Write a short Note on Fault Tolerance." *(Nov 2023 — 5 marks)*
### Q2. "Write a short note on Fault Tolerance." *(Nov 2025 — 5 marks)*

#### 💡 Simple Intuition
Having a spare tire doesn't help if you have to pull onto a busy highway, take off all 4 wheels, and stand unprotected! Similarly, if we decode an encoded qubit just to run a quantum gate and re-encode it afterward, it is completely unprotected during the gate — and one faulty `CNOT` gate can **spread a single tiny error across multiple qubits (Error Propagation)**. **Fault Tolerance** means performing **all logic gates AND all error-checks directly inside the encoded state without ever decoding**, while ensuring single gate faults stay isolated!

![Fault Tolerance Architecture and Threshold Theorem](diagrams/u5_fault_tolerance.png)

#### 1. Definition (Classical & Quantum Context — Kaye §10.2 & `QAI-5.pdf`)
- **Fault Tolerance** is the ability of a computing system to continue functioning correctly and accurately even when individual physical components (qubits, logic gates, memory cells, or measurement devices) experience faults or noise.
- **Fault-Tolerant Quantum Computation (FTQC):** The methodology of performing encoded quantum operations (logical gates, state preparation, and syndrome extraction) **directly on encoded quantum codewords without ever decoding back to raw physical qubits**, preventing errors from propagating catastrophically across code blocks.

#### 2. Four Key Principles of Quantum Fault Tolerance
1. **Preventing Error Propagation (Cascading Errors):**
   - Naive multi-qubit gates like `CNOT` can copy an error from one qubit to another (`X` error on control spreads `X` error to target; `Z` error on target kicks back `Z` error to control!). If two errors land inside the same 3-qubit block, the code can no longer fix them.
2. **Transversal Gates:**
   - A logical gate between two encoded blocks is applied **transversally** (bitwise: qubit $i$ of Block A interacts *only* with qubit $i$ of Block B).
   - Because qubits inside the same code block never interact during the gate, **any single gate fault creates at most 1 error per code block**, which stays within the code's error-correcting capacity! *(Non-transversal universal gates like $T$ are implemented safely via Magic State Distillation.)*
3. **Fault-Tolerant Syndrome Extraction:**
   - Syndrome checks use **verified multi-qubit ancilla states** (e.g., Shor's cat states $\frac{\lvert 000\dots\rangle + \lvert 111\dots\rangle}{\sqrt{2}}$) and repeated syndrome measurements so a noisy ancilla or measurement fault cannot corrupt the logical data.
4. **Quantum Threshold Theorem (Aharonov–Ben-Or / Kitaev / Knill):**
   - If the physical error probability $p$ per elementary gate/step is **below a critical error threshold $p_{\text{th}}$** (~$10^{-2}$ to $10^{-4}$ depending on the code), errors can be suppressed **exponentially** using concatenated codes or surface codes, enabling **arbitrarily long, reliable quantum computations** with only polylogarithmic overhead!

#### 3. General System Redundancy & Strategies (From `QAI-5.pdf` pp. 33–35)
- **Three Redundancy Mechanisms:**
  1. *Hardware Redundancy:* Extra backup physical qubits, gates, or hardware units.
  2. *Software / Time Redundancy:* Repeated syndrome checks, flag qubits, and verification routines.
  3. *Information Redundancy:* Parity/syndrome ECC bits embedded alongside logical data.
- **Lifecycle & Trade-offs:** **Failure Detection** $\to$ **Fault Isolation** (containing faults before spreading) $\to$ **Error Recovery**. Crucial trade-offs include massive **physical-to-logical qubit overhead**, increased runtime complexity, and hardware cost.

#### 4. Case Study Note: The NISQ Era *(From Syllabus/PPT Overview)*
- **NISQ (Noisy Intermediate-Scale Quantum)** devices (50–1000 noisy qubits today) do not yet have enough low-error physical qubits to build full Fault-Tolerant logical qubits. Therefore, current NISQ computing relies on **shallow circuits**, **Error Mitigation** (zero-noise extrapolation), and **hybrid algorithms (VQE/QAOA)** until Fault-Tolerant hardware scales.

---

## Subtopic 5: Quantum Teleportation

> **Frequency:** 2/3 papers (Nov 2024 Q5a, Nov 2025 Q6a) — **HIGH PRIORITY!**

### Q1. "Explain Quantum Teleportation in detail." *(Nov 2024 — 9 marks)*
### Q2. "Discuss the concept of quantum teleportation and its significance in quantum communication." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
Suppose Alice holds an unknown, ultra-fragile qubit $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ and wants Bob (miles away) to have that exact state — **without sending the particle physically** (which might get lost) and **without copying it** (impossible by No-Cloning!). Instead, Alice and Bob share a **Bell pair (quantum twins)** beforehand. Alice jointly measures her unknown qubit + her Bell twin, **destroying her original state**, and sends just **2 normal classical bits** by phone/internet to Bob. Using those 2 bits as instructions (`I, X, Z,` or `ZX`), Bob flips his twin into the **exact original $\lvert\psi\rangle$**!

![Quantum Teleportation Full Circuit and Rules](diagrams/u5_quantum_teleportation.png)

#### 1. Concept & Resource Requirement
- **Quantum Teleportation** (Bennett et al., 1993) transfers an **unknown quantum state** $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ from sender Alice to receiver Bob using:
  - **1 shared maximally entangled Bell pair** ($|\beta_{00}\rangle = \frac{|00\rangle+|11\rangle}{\sqrt{2}}$), and
  - **2 classical bits** sent over a classical communication channel.

#### 2. Complete Mathematical Derivation (4 Stages — Kaye §5.3 & `QAI-5.pdf` p. 36)
Let Alice hold input qubit **$q_0$** in unknown state $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ ($|\alpha|^2 + |\beta|^2 = 1$). An EPR source shares Bell pair $(q_1, q_2)$ in state $\lvert\beta_{00}\rangle = \frac{1}{\sqrt{2}}(\lvert 00\rangle + \lvert 11\rangle)$, with $q_1$ given to Alice and $q_2$ given to Bob:

- **Stage 1 — Initial 3-Qubit Joint State ($\lvert\Psi_0\rangle$):**
  $$\lvert\Psi_0\rangle = \lvert\psi\rangle_{q_0} \otimes \lvert\beta_{00}\rangle_{q_1 q_2} = \frac{1}{\sqrt{2}}\big(\alpha\lvert 000\rangle + \alpha\lvert 011\rangle + \beta\lvert 100\rangle + \beta\lvert 111\rangle\big)$$

- **Stage 2 — Alice Applies `CNOT` ($q_0 \to q_1$):**
  $$\lvert\Psi_1\rangle = \frac{1}{\sqrt{2}}\big(\alpha\lvert 000\rangle + \alpha\lvert 011\rangle + \beta\lvert 110\rangle + \beta\lvert 101\rangle\big)$$

- **Stage 3 — Alice Applies Hadamard ($H$) on $q_0$:**
  Using $H\lvert 0\rangle = \frac{\lvert 0\rangle+\lvert 1\rangle}{\sqrt{2}}$ and $H\lvert 1\rangle = \frac{\lvert 0\rangle-\lvert 1\rangle}{\sqrt{2}}$, we regroup Alice's two qubits $(q_0 q_1)$:
  $$\lvert\Psi_2\rangle = \frac{1}{2}\Big[ \lvert 00\rangle(\alpha\lvert 0\rangle + \beta\lvert 1\rangle) + \lvert 01\rangle(\alpha\lvert 1\rangle + \beta\lvert 0\rangle) + \lvert 10\rangle(\alpha\lvert 0\rangle - \beta\lvert 1\rangle) + \lvert 11\rangle(\alpha\lvert 1\rangle - \beta\lvert 0\rangle) \Big]$$

- **Stage 4 — Alice Measures $(q_0, q_1)$ & Sends Classical Bits $(M_1 M_2)$ to Bob:**
  Alice measures $q_0 \to M_1 \in \{0, 1\}$ and $q_1 \to M_2 \in \{0, 1\}$ (each outcome occurs with equal $1/4$ probability), sends the 2 classical bits $M_1 M_2$ to Bob, and Bob applies $X^{M_2}$ followed by $Z^{M_1}$ (`ZX` order) to recover exact $\lvert\psi\rangle$:

| Alice's Bits ($M_1 M_2$) | Collapsed State at Bob's Qubit $q_2$ | Correction Gate Bob Applies | Resulting Final State at Bob |
| :---: | :--- | :--- | :--- |
| **`00`** | $\alpha\lvert 0\rangle + \beta\lvert 1\rangle$ | **$I$** (Identity — do nothing) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |
| **`01`** | $\alpha\lvert 1\rangle + \beta\lvert 0\rangle = X\lvert\psi\rangle$ | **$X$** (Bit-flip gate) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |
| **`10`** | $\alpha\lvert 0\rangle - \beta\lvert 1\rangle = Z\lvert\psi\rangle$ | **$Z$** (Phase-flip gate) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |
| **`11`** | $\alpha\lvert 1\rangle - \beta\lvert 0\rangle = XZ\lvert\psi\rangle$ | **$ZX$** (Apply $X$, then $Z$) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |

#### 3. Two Crucial Physics Verification Points
1. **No-Cloning Theorem Preserved:** Measurement in Stage 4 completely collapses Alice's qubit $q_0$ into classical bits, erasing $\alpha, \beta$ at Alice's side — the quantum state is *transferred*, never duplicated.
2. **No Faster-Than-Light Communication:** Before receiving Alice's 2 classical bits $M_1 M_2$, Bob's local density matrix is completely maximally mixed ($\frac{1}{2}I$), carrying zero information until the classical bits arrive at $\le c$.

#### 4. Significance in Quantum Communication *(Directly answers Nov 2025 Q6a!)*
1. **Loss-Free Fragile State Transmission:** Allows moving delicate quantum states across noisy channels by sending classical bits rather than exposing fragile data qubits to fiber attenuation.
2. **Quantum Repeaters & The Quantum Internet:** Enables **entanglement swapping** across intermediate repeater stations to distribute entanglement over continental/global distances.
3. **Distributed & Fault-Tolerant Quantum Computing:** Links modular quantum chips via teleportation buses and enables **gate teleportation** (universal fault-tolerant quantum gates).

---

## Subtopic 6: Quantum Dense Coding (Superdense Coding)

> **Frequency:** 3/3 papers (Nov 2023 Q6a, Nov 2024 Q6a, Nov 2025 Q5c) — **100% GUARANTEED MUST-PREPARE!**

### Q1. "Explain in short Quantum Dense Coding." *(Nov 2023 — 6 marks, Nov 2024 — 9 marks)*
### Q2. "Explain quantum dense coding." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
Normally, Holevo's bound proves that **1 standalone qubit can transmit at most 1 classical bit** (`0` or `1`). **Quantum Dense Coding** flips that limit using entanglement: Alice and Bob first share one **Bell pair** (`q0` with Alice, `q1` with Bob). Because both qubits form one entangled whole, Alice can modify **just her 1 qubit** with a single gate (`I`, `X`, `Z`, or `ZX`), transforming the **2-qubit pair** into 4 distinguishable Bell states! She mails **only 1 qubit (`q0`)** to Bob, and Bob decodes **2 full classical bits (`00, 01, 10,` or `11`)**!

![Quantum Dense Coding Complete Circuit and 4-State Table](diagrams/u5_dense_coding.png)

#### 1. Concept & Significance
- **Quantum Dense Coding** (Superdense Coding), discovered by Charles Bennett and Stephen Wiesner (1992), enables a sender (Alice) to transmit **2 classical bits** of information by physically sending **only 1 qubit**, utilizing **1 pre-shared entangled Bell pair (EPR pair)**.
- It is the direct dual/inverse of Quantum Teleportation: Teleportation spends **2 classical bits + entanglement** to send **1 qubit**, whereas Dense Coding spends **1 qubit + entanglement** to send **2 classical bits**.

#### 2. Complete Mathematical Derivation (5 Steps — Kaye §5.2 & `QAI-5.pdf` p. 38)

1. **Step 1 — Shared Entanglement Setup:**
   An EPR source initializes two qubits in $\lvert 00\rangle$, applies $H$ to $q_0$ and $\text{CNOT}(q_0 \to q_1)$ to prepare the Bell state:
   $$\lvert\beta_{00}\rangle = \lvert\Phi^+\rangle = \frac{\lvert 00\rangle + \lvert 11\rangle}{\sqrt{2}}$$
   Qubit $q_0$ goes to Alice and qubit $q_1$ goes to Bob.

2. **Step 2 — Alice Encodes 2 Classical Bits ($ab \in \{00, 01, 10, 11\}$):**
   Alice applies **one single-qubit unitary gate** ($U_{ab} \otimes I$) exclusively to her qubit $q_0$, rotating the joint 2-qubit state into one of the **four orthogonal Bell basis states**:

| Message ($ab$) | Gate Applied by Alice ($q_0$) | Resulting 2-Qubit Orthogonal Bell State | Bob after $\text{CNOT}(q_0 \to q_1)$ | Bob after $H(q_0)$ & Readout |
| :---: | :---: | :--- | :--- | :---: |
| **`00`** | **$I$** (Do nothing) | $\lvert\beta_{00}\rangle = \frac{1}{\sqrt{2}}(\lvert 00\rangle + \lvert 11\rangle)$ | $\frac{\lvert 00\rangle + \lvert 10\rangle}{\sqrt{2}} = \lvert +\rangle\lvert 0\rangle$ | **`00`** |
| **`01`** | **$X$** (Bit flip) | $\lvert\beta_{01}\rangle = \frac{1}{\sqrt{2}}(\lvert 10\rangle + \lvert 01\rangle)$ | $\frac{\lvert 11\rangle + \lvert 01\rangle}{\sqrt{2}} = \lvert +\rangle\lvert 1\rangle$ | **`01`** |
| **`10`** | **$Z$** (Phase flip) | $\lvert\beta_{10}\rangle = \frac{1}{\sqrt{2}}(\lvert 00\rangle - \lvert 11\rangle)$ | $\frac{\lvert 00\rangle - \lvert 10\rangle}{\sqrt{2}} = \lvert -\rangle\lvert 0\rangle$ | **`10`** |
| **`11`** | **$ZX$** (Apply $X$, then $Z$) | $\lvert\beta_{11}\rangle = \frac{1}{\sqrt{2}}(\lvert 01\rangle - \lvert 10\rangle)$ | $\frac{\lvert 01\rangle - \lvert 11\rangle}{\sqrt{2}} = \lvert -\rangle\lvert 1\rangle$ | **`11`** |

3. **Step 3 — Quantum Transmission of 1 Qubit:**
   Alice sends **only her single qubit $q_0$** to Bob across a quantum channel.
4. **Step 4 — Bell-Basis Decoding by Bob:**
   Holding both $q_0$ and $q_1$, Bob applies the inverse Bell circuit: **`CNOT`** (control = $q_0$, target = $q_1$) followed by **Hadamard ($H$)** on $q_0$.
5. **Step 5 — Measurement:**
   Bob measures $(q_0, q_1)$ in the computational basis $\{\lvert 0\rangle, \lvert 1\rangle\}$, recovering Alice's exact 2 classical bits $ab$ with **100% deterministic accuracy**.

#### 3. Why Holevo's Bound Is Not Violated & Exam Comparison Table
- **Holevo's Bound Note:** Although Alice transmits only $q_0$ during Step 3, Bob already received $q_1$ earlier — overall, **2 entangled qubits were exchanged to convey 2 classical bits**, obeying information bounds while simultaneously adding security (an eavesdropper intercepting $q_0$ alone sees a maximally mixed state $\frac{1}{2}I$ and learns zero bits!).

| Feature | Quantum Dense Coding | Quantum Teleportation |
| :--- | :--- | :--- |
| **Objective** | Transmit **2 classical bits** via **1 qubit** | Transmit **1 unknown qubit** via **2 classical bits** |
| **Pre-shared Resource** | 1 Bell pair ($\lvert\beta_{00}\rangle$) | 1 Bell pair ($\lvert\beta_{00}\rangle$) |
| **Active Channel** | Quantum channel (sends $1$ qubit) | Classical channel (sends $2$ classical bits) |
| **Sender / Receiver Ops** | Alice: local gate (`I/X/Z/ZX`); Bob: `CNOT + H + Meas` | Alice: `CNOT + H + Meas`; Bob: fix (`I/X/Z/XZ`) |

---

## Subtopic 7: Quantum Key Distribution (QKD)

> **Frequency:** 2/3 papers (Nov 2023 Q5b, Nov 2025 Q6b) — **HIGH PRIORITY!**

### Q1. "Describe Quantum Key Distribution in short." *(Nov 2023 — 6 marks)*
### Q2. "Describe with appropriate steps quantum key distribution process." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
How can two friends agree on a secret password over a tapped line? In **BB84 QKD**, Alice sends single photons polarized either **straight (`+`)** or **tilted (`×`)**. Bob measures each photon randomly with a `+` or `×` filter. Afterward, on a public phone call, they only share **which filter orientation** (`+` or `×`) they used — **never the bit values**! Whenever their filters match, they share identical secret bits. If a spy (Eve) intercepted photons along the way, she guessed the wrong filter 50% of the time, introducing a telltale **25% error rate**!

![BB84 Quantum Key Distribution Protocol and 25% QBER Derivation](diagrams/u5_qkd_bb84.png)

#### 1. Definition & Core Idea
- **Quantum Key Distribution (QKD)** is a cryptographic protocol allowing two remote parties (Alice and Bob) to establish a **shared random secret cryptographic key** over insecure channels while guaranteeing **mathematically provable eavesdropper detection** via quantum physics.
- The canonical protocol is **BB84** (Charles Bennett & Gilles Brassard, 1984), alongside entanglement-based **E91** (Artur Ekert, 1991).

#### 2. BB84 Photon Encoding (Two Non-Orthogonal Conjugate Bases)
- **Rectilinear Basis (`+`):** Bit `0` $\to \lvert 0\rangle$ ($0^\circ$ Vertical), Bit `1` $\to \lvert 1\rangle$ ($90^\circ$ Horizontal).
- **Diagonal Basis (`×`):** Bit `0` $\to \lvert +\rangle = \frac{\lvert 0\rangle + \lvert 1\rangle}{\sqrt{2}}$ ($45^\circ$), Bit `1` $\to \lvert -\rangle = \frac{\lvert 0\rangle - \lvert 1\rangle}{\sqrt{2}}$ ($135^\circ$).
- Measuring a `+` photon in the `×` basis (or vice versa) destroys its state and produces a purely random `0` or `1` with 50% probability.

#### 3. Step-by-Step BB84 Key Distribution Process (5 Stages)
1. **Stage 1 — Quantum State Preparation & Transmission (Alice):**
   Alice generates a random string of raw bits (`0` or `1`) and for each bit picks a random encoding basis (`+` or `×`). She sends corresponding polarized single photons over the **quantum channel**.
2. **Stage 2 — Random Quantum Measurement (Bob):**
   Not knowing Alice's basis sequence, Bob independently picks `+` or `×` at random for each incoming photon and records his measured bits (`0` or `1`).
   - Matching basis ($\approx 50\%$) $\implies$ Bob reads Alice's exact bit ($100\%$ correlation).
   - Mismatched basis ($\approx 50\%$) $\implies$ Bob obtains an uncorrelated random `0`/`1`.
3. **Stage 3 — Basis Reconciliation / Sifting (Authenticated Public Classical Channel):**
   Alice and Bob publicly announce *only their chosen bases* (`+` or `×`) — **never the bit outcomes**. They discard all positions where bases differed and retain matching positions as the **Sifted Key** (~50% of photons).
4. **Stage 4 — Eavesdropper Detection (QBER Test):**
   Alice and Bob publicly compare a random sample of $k$ bits from their sifted key to calculate the **Quantum Bit Error Rate (QBER)**:
   - **Mathematical Proof of 25% Spy Error (Intercept-Resend Attack):** If eavesdropper Eve intercepts a photon, she guesses `+` or `×` correctly only **50%** of the time. When Eve chooses the wrong basis (**50%** chance), she collapses and re-sends a mismatched state so that Bob (measuring in Alice's true basis) records the wrong bit **50%** of the time $\implies$:
     $$\text{QBER}_{\text{Eve}} = P(\text{Eve wrong basis}) \times P(\text{Bob wrong read}) = \frac{1}{2} \times \frac{1}{2} = \mathbf{25\%}$$
   - Testing $k$ sample bits detects Eve with probability $1 - (0.75)^k$ ($>99.9\%$ for $k=24$). If QBER exceeds a threshold, they **abort**!
5. **Stage 5 — Error Correction & Privacy Amplification:**
   If QBER is acceptably low, classical **Error Correction** resolves minor channel noise and **Privacy Amplification** (universal hashing) shortens the sifted key to strip any partial knowledge Eve may possess, yielding the final **Secret Key**.

#### 4. Worked 6-Photon BB84 Exam Trace

| Photon # | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Alice Random Bit** | `0` | `1` | `1` | `0` | `1` | `0` |
| **Alice Random Basis** | `+` | `×` | `+` | `×` | `×` | `+` |
| **Sent State** | $\lvert 0\rangle$ ($0^\circ$) | $\lvert -\rangle$ ($135^\circ$) | $\lvert 1\rangle$ ($90^\circ$) | $\lvert +\rangle$ ($45^\circ$) | $\lvert -\rangle$ ($135^\circ$) | $\lvert 0\rangle$ ($0^\circ$) |
| **Bob Random Basis** | `+` | `+` | `×` | `×` | `×` | `×` |
| **Bob Outcome** | `0` | `0` (rand) | `1` (rand) | `0` | `1` | `1` (rand) |
| **Bases Match?** | **YES** | NO | NO | **YES** | **YES** | NO |
| **Sifted Secret Key** | **`0`** | — | — | **`0`** | **`1`** | — |

*(Resulting Sifted Secret Key from the 6 transmitted photons = **`001`**.)*

---

## Subtopic 8: Noise and Error Models in Quantum Systems

> **Frequency:** 1/3 papers (Nov 2024 Q6b) — **HIGH PRIORITY!**

### Q1. "Explain Noise and error models in quantum systems." *(Nov 2024 — 8 marks)*

#### 💡 Simple Intuition
No quantum chip exists in total isolation — stray vibrations, heat, magnetic fields, and imperfect laser/microwave pulses constantly nudge qubits like ripples on a pond (**Quantum Noise**). While classical noise can only flip `0` $\leftrightarrow$ `1`, quantum noise can flip the bit (`X`), flip the quantum sign (`Z`), scramble the state completely toward static (**Depolarizing**), or drain its energy (`T1` decay)! Luckily, **Kraus operators** model all these cleanly, and Pauli expansion proves that fixing just `X` and `Z` handles *every* single-qubit noise!

![Noise and Error Models in Quantum Systems](diagrams/u5_noise_error_models.png)

#### 1. Physical Origin & Mathematical Framework (Kaye §10.3 & Nielsen–Chuang Ch. 8)
- **System–Environment Coupling:** When system qubits ($\rho_{\text{sys}}$) interact unintentionally via unitary $U_{SE}$ with an external environment ($\lvert e_0\rangle$), the system entangles with the environment and suffers **decoherence** (loss of quantum phase/purity).
- **Kraus (Operator-Sum) Representation:** The noisy quantum operation $\mathcal{E}(\rho)$ on density matrix $\rho$ is completely described by a set of **Kraus operators $\{E_k\}$**:
  $$\mathcal{E}(\rho) = \sum_{k} E_k \rho E_k^\dagger, \qquad \text{subject to Completeness Condition: } \sum_{k} E_k^\dagger E_k = I$$

#### 2. Coherent vs Incoherent Noise
- **Coherent Noise:** Systematic, unitary calibration imperfections (e.g., applying $R_x(\theta + \delta)$ instead of $R_x(\theta)$) — remains pure and unitary, but errors can interfere constructively and grow quadratically with depth.
- **Incoherent (Stochastic) Noise:** Random coupling with the environment causing mixed states and irreversible loss of coherence, represented by probabilistic Kraus channels below.

#### 3. Five Standard Quantum Error & Noise Models (Channels)
1. **Bit-Flip Channel ($X$ Error):**
   Flips $\lvert 0\rangle \leftrightarrow \lvert 1\rangle$ with probability $p$, leaving the state unchanged with probability $1 - p$:
   $$\mathcal{E}_{\text{BF}}(\rho) = (1 - p)\rho + p X\rho X \qquad (E_0 = \sqrt{1-p}\,I, \;\; E_1 = \sqrt{p}\,X)$$
2. **Phase-Flip Channel ($Z$ Error):**
   Flips the relative phase ($\lvert 1\rangle \to -\lvert 1\rangle$, swapping $\lvert +\rangle \leftrightarrow \lvert -\rangle$) with probability $p$ — a **purely quantum noise channel** with no classical equivalent:
   $$\mathcal{E}_{\text{PF}}(\rho) = (1 - p)\rho + p Z\rho Z \qquad (E_0 = \sqrt{1-p}\,I, \;\; E_1 = \sqrt{p}\,Z)$$
3. **Bit-Phase Flip Channel ($Y / XZ$ Error):**
   Simultaneously applies both bit and phase flip ($Y = iXZ$) with probability $p$:
   $$\mathcal{E}_{\text{BPF}}(\rho) = (1 - p)\rho + p Y\rho Y \qquad (E_0 = \sqrt{1-p}\,I, \;\; E_1 = \sqrt{p}\,Y)$$
4. **Depolarizing Channel:**
   With probability $p$, replaces the qubit state with the completely mixed state $\frac{I}{2}$ (equivalently applying Pauli $X, Y, Z$ errors with probability $p/3$ each). Visually, it **uniformly shrinks the Bloch vector** toward the origin:
   $$\mathcal{E}_{\text{dep}}(\rho) = \left(1 - \frac{3p}{4}\right)\rho + \frac{p}{4}(X\rho X + Y\rho Y + Z\rho Z)$$
5. **Decoherence Channels — Amplitude Damping ($T_1$) & Phase Damping ($T_2$):**
   - **Amplitude Damping ($T_1$ Relaxation):** Models **energy dissipation** where an excited qubit $\lvert 1\rangle$ spontaneously relaxes down to ground state $\lvert 0\rangle$ (e.g., spontaneous photon emission):
     $$E_0 = \begin{pmatrix} 1 & 0 \\ 0 & \sqrt{1-\gamma} \end{pmatrix}, \qquad E_1 = \begin{pmatrix} 0 & \sqrt{\gamma} \\ 0 & 0 \end{pmatrix}$$
   - **Phase Damping / Dephasing ($T_2$ Relaxation):** Models **loss of phase coherence** (shrinking off-diagonal density matrix terms $\rho_{01}, \rho_{10}$) **without energy exchange**, turning superpositions into classical mixtures.

*(Additionally, NISQ hardware suffers **SPAM errors** — State Preparation And Measurement readout bit-flips — and **Crosstalk** between adjacent qubits.)*

#### 4. Pauli Expansion & Error Digitization Theorem
- Any arbitrary continuous single-qubit error operator $E$ can be expanded linearly in the **Pauli operator basis** $\{I, X, Y, Z\}$:
  $$E = c_0 I + c_1 X + c_2 Y + c_3 Z$$
- Measuring discrete syndrome ancillas collapses continuous errors onto discrete $\{I, X, Z, XZ\}$ — meaning a code capable of correcting **Bit-Flips ($X$)** and **Phase-Flips ($Z$)** automatically corrects **every arbitrary single-qubit error**!

---

## Subtopic 9: Quantum Cryptography and Secure Communication

> **Frequency:** 3/3 papers (Nov 2023 Q6b, Nov 2024 Q5b, Nov 2025 Q5a) — **100% GUARANTEED MUST-PREPARE!**

### Q1. "Discuss in detail Quantum cryptography." *(Nov 2023 — 6 marks, Nov 2025 — 6 marks)*
### Q2. "Describe Quantum cryptography and secure communication in detail." *(Nov 2024 — 8 marks)*

#### 💡 Simple Intuition
Classical online encryption (like **RSA** and **ECC**) is safe only because math problems like factoring 600-digit numbers are slow on normal laptops — **until a quantum computer runs Shor's algorithm and breaks RSA completely**! **Quantum Cryptography** guards messages using **immutable laws of physics** instead of math assumptions: if a spy tries to copy a photon key (**No-Cloning**) or peek at it (**Observer Effect**), the photon visibly breaks, triggering an instant alarm before sensitive data is ever encrypted!

![Quantum Cryptography and End-to-End Secure Communication](diagrams/u5_quantum_cryptography.png)

#### 1. Definition & Core Distinction
- **Quantum Cryptography** exploits quantum mechanical properties (superposition, uncertainty, no-cloning, and entanglement) to perform secure key distribution and communication protocols.
- Unlike classical public-key systems whose security relies on *computational hardness assumptions*, quantum cryptography guarantees **unconditional (information-theoretic) security** — mathematically unbreakable even against adversaries holding unlimited computing power or large fault-tolerant quantum computers.

#### 2. Three Quantum Physics Laws Guaranteeing Security
1. **No-Cloning Theorem:** No unitary transformation can clone an arbitrary unknown state ($\nexists\, U : U\lvert\psi\rangle\lvert 0\rangle = \lvert\psi\rangle\lvert\psi\rangle$). Hence, an eavesdropper cannot secretly duplicate a transmitted photon and keep a spare copy.
2. **Heisenberg Uncertainty & Observer Effect (Measurement Disturbance):** Non-orthogonal states ($\{\lvert 0\rangle, \lvert 1\rangle\}$ vs $\{\lvert +\rangle, \lvert -\rangle\}$) cannot be distinguished reliably without disturbing them. Any interception leaves statistical footprints (**QBER spikes**).
3. **Quantum Entanglement & Bell's Theorem (in E91 Protocol):** Measuring entangled photon pairs produces correlated secret keys while checking Bell-inequality (CHSH) violations proves no eavesdropper tampered with the channel.

#### 3. Complete 4-Layer Quantum Secure Communication Workflow
1. **Layer 1 — Quantum Channel (Key Generation via BB84 / E91):** Alice sends randomly polarized or entangled photons over fiber/satellite to establish raw key correlations with Bob.
2. **Layer 2 — Classical Authenticated Channel (Verification & Spy Check):** Alice and Bob compare bases publicly (sifting) and check a random sample of bits for QBER disturbance (~25% if Eve intercepted). Sessions failing the check are aborted immediately!
3. **Layer 3 — Post-Processing (Error Correction + Privacy Amplification):** Removes minor physical channel errors and hashes the key so Eve's partial information shrinks to zero.
4. **Layer 4 — Secure Message Encryption (One-Time Pad / AES):** Alice encrypts her confidential plaintext $M$ using the fresh secret key $K$ via XOR (**One-Time Pad:** $C = M \oplus K$), achieving Shannon's **Perfect Secrecy**, and Bob decrypts $M = C \oplus K$.

#### 4. Classical Cryptography vs Quantum Cryptography

| Feature | Classical Cryptography (RSA / ECC / AES) | Quantum Cryptography (QKD + OTP) |
| :--- | :--- | :--- |
| **Security Foundation** | Mathematical complexity (factoring, discrete logs) | Fundamental laws of quantum physics |
| **Threat from Quantum Computers** | RSA & ECC broken exponentially by **Shor's algorithm** | **Completely immune** to Shor's algorithm & brute force |
| **Eavesdropper Detection** | **Passive / Undetectable** (ciphertext can be copied secretly) | **Active & Instant** via QBER disturbance |
| **Longevity ("Harvest Now, Decrypt Later")** | Stored encrypted data vulnerable once quantum hardware matures | Session keys cannot be retroactively compromised |
| **Hardware Requirement** | Standard computers & public internet | Dedicated optical fibers / satellites + single-photon detectors |

#### 5. Advantages, Real-World Challenges & Applications
- **Advantages:** Unconditional future-proof secrecy, real-time intrusion/eavesdropper alerts, eliminates reliance on vulnerable classical public-key exchange.
- **Challenges & Limitations:**
  1. **Distance / Photon Attenuation:** Single photons get absorbed over long optical fibers (limited to ~100–300 km without trusted nodes or future quantum repeaters).
  2. **High Cost & Infrastructure:** Needs specialized single-photon sources, cryogenic superconducting detectors, and dark fiber or satellite optical links.
  3. **Hardware Side-Channel Vulnerabilities & Auth Dependency:** Real-world detectors can face blinding attacks, and an initial authenticated classical channel is still required to stop Man-in-the-Middle impersonation.
- **Applications:** Inter-bank financial settlements, defense & diplomatic communications, critical power-grid telemetry, government networks, and satellite QKD links (e.g., *Micius*).

---

## 📊 Unit V Master Comparison Cheat Sheet (Quick Revision)

| Topic / Protocol | Core Purpose | Key Mechanism / Gates | Key Formula / Bound | Papers Asked |
| :--- | :--- | :--- | :--- | :--- |
| **Error Model Encoding** | Encode data against channel noise | Classical: Repetition, Hamming, RS; Quantum hurdles | $E_i^C(k_{\text{enc}}) \neq E_j^C(l_{\text{enc}})$ | **Nov 2023** (6m) |
| **Error Recovery** | Detect & repair corrupted states | Classical: CRC, FEC, ARQ; Quantum: Parity Syndromes | $M_1 = Z_1 Z_2, \; M_2 = Z_2 Z_3$ (`00/10/11/01`) | Syllabus Core |
| **Classical 3-Bit Code** | Protect 1 bit against BSC flips | Encode `0->000, 1->111` + **Majority Vote** | $P_{\text{err}} = 3p^2 - 2p^3 < p$ ($p < 0.5$) | **2023, 2025** (5m) |
| **Fault Tolerance** | Compute safely without decoding | **Transversal Gates**, Verified Ancillas, **Threshold Thm.** | Gate error $p < p_{\text{th}}$ | **2023, 2025** (5m) |
| **Quantum Teleportation** | Move unknown $\lvert\psi\rangle$ via 2 cl. bits | Bell pair + `CNOT+H+Meas` + Bob fix ($X^{M_2}, Z^{M_1}$) | $1$ Bell pair + $2$ cl. bits $\to 1$ qubit | **2024, 2025** (6–9m) |
| **Quantum Dense Coding** | Send 2 cl. bits via 1 qubit | Bell pair + Alice local (`I/X/Z/ZX`) + `CNOT+H+Meas` | $1$ qubit + entanglement $\to 2$ cl. bits | **2023, 2024, 2025** (6–9m) |
| **QKD (BB84)** | Generate shared secret key + catch spy | Conjugated `+` & `×` bases, Sifting, QBER check | Eve intercept $\implies \mathbf{25\%}$ QBER | **2023, 2025** (6m) |
| **Quantum Noise Models** | Model open-system qubit errors | Coherent vs Incoherent; **Kraus Operators** | $\mathcal{E}(\rho) = \sum E_k \rho E_k^\dagger, \; \sum E_k^\dagger E_k = I$ | **Nov 2024** (8m) |
| **Quantum Cryptography** | Unbreakable end-to-end security | **No-Cloning + Observer Effect** + QKD + One-Time Pad | Immune to Shor's algorithm | **2023, 2024, 2025** (6–8m) |

---

## ✅ Complete Unit V Coverage Check

| # | Syllabus Subtopic & Exact PYQ | Paper & Marks | Dedicated Diagram Included | Covered |
|---|-------------------------------|---------------|----------------------------|---------|
| 1 | Practical challenges/limitations of error model encoding | Nov 2023 Q5a (6m) | `u5_error_model_encoding.png` | ✅ |
| 2 | Classical & Quantum Error Recovery | Syllabus Topic 2 | `u5_error_recovery.png` | ✅ |
| 3 | Discuss / Note on Classical Three-Bit Code | Nov 2023 Q5c (5m), Nov 2025 Q6c (5m) | `u5_three_bit_code.png` | ✅ |
| 4 | Short Note on Fault Tolerance (+ NISQ Case Study) | Nov 2023 Q6c (5m), Nov 2025 Q5b (5m) | `u5_fault_tolerance.png` | ✅ |
| 5 | Quantum Teleportation (+ significance in communication) | Nov 2024 Q5a (9m), Nov 2025 Q6a (6m) | `u5_quantum_teleportation.png` | ✅ |
| 6 | Explain Quantum Dense Coding | Nov 2023 Q6a (6m), 2024 Q6a (9m), 2025 Q5c (6m) | `u5_dense_coding.png` | ✅ |
| 7 | Quantum Key Distribution (+ appropriate steps) | Nov 2023 Q5b (6m), Nov 2025 Q6b (6m) | `u5_qkd_bb84.png` | ✅ |
| 8 | Noise and error models in quantum systems | Nov 2024 Q6b (8m) | `u5_noise_error_models.png` | ✅ |
| 9 | Quantum cryptography (& secure communication) | Nov 2023 Q6b (6m), 2024 Q5b (8m), 2025 Q5a (6m) | `u5_quantum_cryptography.png` | ✅ |
