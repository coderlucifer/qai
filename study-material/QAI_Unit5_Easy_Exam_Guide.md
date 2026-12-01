# Quantum AI — Unit V: Zero-Confusion Easy Exam Guide

> [!TIP]
> **If Unit V looks long or tricky, breathe easy:** Unit V (**Quantum Information & Error Correction**) is actually the **highest-scoring, most predictable 17-mark unit** in the entire SPPU paper! Across **Nov 2023, Nov 2024, and Nov 2025**, **every single one of the 7 subtopics has been asked at least twice**, and **2 topics appeared in 3 out of 3 papers (100% repeat rate)**! You do NOT need heavy tensor algebra here — just clear stories, clean diagrams, and simple step-by-step protocols.

---

## Step 0: 60-Second Decoder (Learn These 6 Words First!)

Before reading any answer, lock in these 6 tiny ideas in plain English:

1. **Bell Pair ($|\Phi^+\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$):** Two **"magic twin" qubits**. Even if Alice holds one in Pune and Bob takes the other to Mumbai, whatever happens to one affects the pair's joint state. Both **Dense Coding** and **Teleportation** start with Alice and Bob sharing one Bell pair.
2. **No-Cloning Theorem:** A fundamental law of quantum physics — **you CANNOT photocopy an unknown qubit** ($|\psi\rangle \to |\psi\rangle|\psi\rangle$ is impossible). Good news for security (spies cannot copy keys!), bad news for errors (we cannot copy qubits like classical `0 -> 000`).
3. **Observer Effect (Measurement Collapse):** Looking at (measuring) a quantum state **disturbs and collapses it**. If a hacker peeks at a quantum key photon, she leaves behind detectable errors!
4. **Syndrome Measurement (Check Without Looking):** Measuring a data qubit directly kills its superposition. Instead, we check **parity between neighbors** (`Z1Z2`, `Z2Z3`) using helper **ancilla qubits** — like checking if two locked boxes hold the *same* or *different* numbers without opening either box!
5. **Bit-Flip ($X$) vs Phase-Flip ($Z$):**
   - **Bit-flip ($X$):** Flips $|0\rangle \leftrightarrow |1\rangle$ (like classical `0` turning into `1`).
   - **Phase-flip ($Z$):** Leaves $|0\rangle$ alone, flips $|1\rangle \to -|1\rangle$ (no classical equivalent!).
6. **Rectilinear ($+$) vs Diagonal ($\times$) Bases:** Two ways to polarize/measure a photon in **QKD (BB84)**: horizontal/vertical ($+$) OR tilted $45^\circ / 135^\circ$ ($\times$). Using the **wrong** basis gives a random 50/50 guess!

---

## Step 1: Smart 80/20 Exam Plan + One-Page Visual Memory Map

In Unit V (**Question 5 or Question 6 = 17 Marks**), these **7 topics cover 100% of all questions asked in 2023, 2024, and 2025**:

| Priority | Exact PYQ Topic | Papers Asked | Exam Marks | Must-Remember Hook |
| :--- | :--- | :--- | :--- | :--- |
| **#1 (100% Must)** | **Quantum Dense Coding** | **3/3** (2023, 2024, 2025) | 6–9 Marks | 1 qubit + Bell pair sends **2 classical bits** (`I, X, Z, ZX`) |
| **#2 (100% Must)** | **Quantum Cryptography & Secure Comm.** | **3/3** (2023, 2024, 2025) | 6–8 Marks | Security from **No-Cloning + Observer Effect**, immune to Shor's |
| **#3 (Very High)** | **Quantum Teleportation** | **2/3** (2024, 2025) | 6–9 Marks | 2 classical bits + Bell pair moves **1 unknown qubit** (`I, X, Z, XZ`) |
| **#4 (Very High)** | **Quantum Key Distribution (BB84)** | **2/3** (2023, 2025) | 6 Marks | `+` and $\times$ bases, sifting matching bases, **25% Eve error** |
| **#5 (Very High)** | **Classical Three-Bit Code (+ Recovery)** | **2/3** (2023, 2025) | 5 Marks | `0 -> 000, 1 -> 111`, majority vote, error drops from $p$ to $3p^2 - 2p^3$ |
| **#6 (Very High)** | **Fault Tolerance (+ NISQ)** | **2/3** (2023, 2025) | 5 Marks | Compute & check errors **WITHOUT decoding**, transversal gates |
| **#7 (Very High)** | **Error Encoding Challenges & Quantum Noise** | **2/3** (2023, 2024) | 6–8 Marks | 3 hurdles + digitization `{I, X, Z, XZ}` + Bit/Phase/Depolarizing/Damping |

![Unit V Zero-Confusion One-Page Memory Map](diagrams/u5_easy_cheat_sheet_map.png)

---

## Step 2: 6 Easy 30-Second Pen-and-Paper Exam Diagrams

In SPPU exams, **a neat circuit or block diagram guarantees half the marks instantly**, even if your wording is simple. Practice sketching these 6 tiny diagrams in 30 seconds each:

![6 Easy 30-Second Pen-and-Paper Exam Diagrams for Unit V](diagrams/u5_easy_exam_circuits.png)

---

## Topic 1: Quantum Dense Coding (Superdense Coding) — `[ASKED IN 3/3 PAPERS!]`

> **SPPU PYQs Covered:**
> - *"Explain in short Quantum Dense Coding."* — **Nov 2023 Q6a [6M]**, **Nov 2024 Q6a [9M]**
> - *"Explain quantum dense coding."* — **Nov 2025 Q5c [6M]**

### Understand in 20 Seconds (The Locked Two-Coin Trick)
Normally, **1 qubit can carry only 1 classical bit** of information when measured. **Quantum Dense Coding** lets Alice send **2 classical bits** (`00`, `01`, `10`, or `11`) to Bob while **physically sending only 1 qubit**! How? Beforehand, Alice and Bob already shared an **entangled Bell pair** (`q0` with Alice, `q1` with Bob). By poking only her qubit `q0` with 1 local gate (`I, X, Z,` or `ZX`), Alice flips the **entire 2-qubit joint state** into one of the **4 orthogonal Bell states**, sends `q0` over, and Bob decodes both bits!

![Quantum Dense Coding Complete Circuit and 4-State Table](diagrams/u5_dense_coding.png)

### What to Write Word-for-Word in the Exam

#### 1. Definition & Principle
- **Quantum Dense Coding** (Superdense Coding), introduced by Charles Bennett and Stephen Wiesner (1992), is a quantum communication protocol that allows a sender (Alice) to transmit **two classical bits of information** to a receiver (Bob) by transmitting **only one qubit**, provided they share a pre-existing **entangled Bell pair (EPR pair)**.
- It relies on **quantum entanglement** and the fact that local operations on one qubit of an entangled pair can map it into any of the **four orthogonal Bell states** ($|\beta_{00}\rangle, |\beta_{01}\rangle, |\beta_{10}\rangle, |\beta_{11}\rangle$).

#### 2. Protocol Steps
1. **Step 1 — Shared Entanglement Setup (EPR Pair):**
   An entangled Bell pair is prepared in the state $|\Phi^+\rangle = |\beta_{00}\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$ (using a Hadamard gate `H` followed by `CNOT` on $|00\rangle$). Alice takes the first qubit ($q_0$) and Bob takes the second qubit ($q_1$).
2. **Step 2 — Encoding by Alice (2 Classical Bits $\to$ 1 Local Gate):**
   Suppose Alice wants to send a 2-bit message $ab \in \{00, 01, 10, 11\}$. She applies **one single-qubit gate** to **her qubit ($q_0$) only**:

| Classical Bits ($ab$) | Gate Alice Applies on $q_0$ | Resulting Shared Bell State |
| :--- | :--- | :--- |
| **`00`** | **$I$** (Identity — do nothing) | $\lvert\beta_{00}\rangle = \frac{1}{\sqrt{2}}(\lvert 00\rangle + \lvert 11\rangle)$ |
| **`01`** | **$X$** (Bit-flip / Pauli-X) | $\lvert\beta_{01}\rangle = \frac{1}{\sqrt{2}}(\lvert 10\rangle + \lvert 01\rangle)$ |
| **`10`** | **$Z$** (Phase-flip / Pauli-Z) | $\lvert\beta_{10}\rangle = \frac{1}{\sqrt{2}}(\lvert 00\rangle - \lvert 11\rangle)$ |
| **`11`** | **$ZX$** (or $iY$: apply $X$, then $Z$) | $\lvert\beta_{11}\rangle = \frac{1}{\sqrt{2}}(\lvert 01\rangle - \lvert 10\rangle)$ *(up to sign)* |

3. **Step 3 — Transmission of 1 Qubit:**
   Alice sends **only her single qubit ($q_0$)** to Bob over a quantum communication channel.
4. **Step 4 — Bell-Basis Decoding by Bob:**
   Bob now holds **both** qubits ($q_0$ and $q_1$) and applies the **reverse Bell circuit**:
   - Apply a **CNOT** gate (control = $q_0$, target = $q_1$).
   - Apply a **Hadamard ($H$)** gate on $q_0$.
5. **Step 5 — Measurement:**
   Bob measures both qubits in the computational basis (`{|0⟩, |1⟩}`). Since the 4 Bell states map cleanly back to $|00\rangle, |01\rangle, |10\rangle, |11\rangle$ (up to global sign), Bob recovers Alice's **exact 2 classical bits** with 100% certainty!

> [!NOTE]
> **Worked Verification (Full Marks for 9M Questions):** Let us trace `01` ($X$) and `10` ($Z$):
> - If Alice encodes **`01`** ($X$): State becomes $|\beta_{01}\rangle = \frac{|10\rangle+|01\rangle}{\sqrt{2}}$. Bob's $\text{CNOT}(q_0 \to q_1)$ produces $\frac{|11\rangle+|01\rangle}{\sqrt{2}} = |+\rangle|1\rangle$, and $H$ on $q_0$ yields **`|01⟩`**!
> - If Alice encodes **`10`** ($Z$): State becomes $|\beta_{10}\rangle = \frac{|00\rangle-|11\rangle}{\sqrt{2}}$. Bob's $\text{CNOT}(q_0 \to q_1)$ produces $\frac{|00\rangle-|10\rangle}{\sqrt{2}} = |-\rangle|0\rangle$, and $H$ on $q_0$ yields **`|10⟩`**!

#### 3. Bonus Comparison for 9-Mark Questions (Dense Coding vs Teleportation + Significance)
- **Why Holevo's Bound is NOT violated:** One isolated qubit carries at most 1 bit, *however*, Alice and Bob shared a 2-qubit entangled system overall (1 qubit sent earlier + 1 sent now = 2 qubits carrying 2 bits).
- **Applications:** High-capacity quantum channels, quantum networks, and secure classical messaging (an eavesdropper intercepting only Alice's 1 qubit without Bob's entangled partner learns zero information!).

| Feature | Quantum Dense Coding | Quantum Teleportation |
| :--- | :--- | :--- |
| **Goal** | Send **2 classical bits** using **1 qubit** | Send **1 unknown qubit** using **2 classical bits** |
| **Shared Resource** | 1 entangled Bell pair ($\lvert\Phi^+\rangle$) | 1 entangled Bell pair ($\lvert\Phi^+\rangle$) |
| **Channel Used** | Quantum channel (sends 1 qubit) | Classical channel (sends 2 bits) |
| **Operations** | Alice: 1 local gate (`I/X/Z/ZX`); Bob: Bell meas. | Alice: Bell meas.; Bob: Pauli fix (`I/X/Z/XZ`) |

---

## Topic 2: Quantum Cryptography & Secure Communication — `[ASKED IN 3/3 PAPERS!]`

> **SPPU PYQs Covered:**
> - *"Discuss in detail Quantum cryptography."* — **Nov 2023 Q6b [6M]**, **Nov 2025 Q5a [6M]**
> - *"Describe Quantum cryptography and secure communication in detail."* — **Nov 2024 Q5b [8M]**

### Understand in 20 Seconds (The Fragile Soap-Bubble Envelope)
Normal digital security (RSA, HTTPS) uses **hard math puzzles** like factoring huge numbers — safe *until* a powerful computer runs Shor's algorithm and cracks it! **Quantum Cryptography** guards secrets using **unbreakable laws of physics**, not math. Think of writing your secret key inside a **fragile soap bubble**: if a hacker tries to grab and photocopy it (**No-Cloning Theorem**) or peek inside it (**Observer Effect**), the bubble bursts or changes color, and Alice & Bob immediately catch the spy!

![QKD BB84 and Quantum Cryptography Laws and Comparison](diagrams/u5_qkd_bb84_crypto.png)

### What to Write Word-for-Word in the Exam

#### 1. Definition
- **Quantum Cryptography** is the science of using **quantum mechanical principles** (superposition, entanglement, uncertainty, and measurement collapse) to perform cryptographic tasks securely — most famously **Quantum Key Distribution (QKD)**.
- Unlike classical cryptography (which relies on *computational hardness* such as integer factorization in RSA or discrete logs in ECC), quantum cryptography achieves **unconditional (information-theoretic) security**, meaning even an attacker with unlimited computing power or a large quantum computer cannot break it.

#### 2. Fundamental Physics Principles Behind Quantum Security
1. **No-Cloning Theorem:** An eavesdropper (Eve) **cannot make an identical copy** of an unknown quantum state $|\psi\rangle$ transmitted across a channel ($U(|\psi\rangle|0\rangle) \neq |\psi\rangle|\psi\rangle$). Thus, Eve cannot silently intercept, copy, and forward a photon untouched.
2. **Heisenberg Uncertainty / Observer Effect (Measurement Disturbance):** Non-orthogonal quantum states (such as rectilinear $|0\rangle, |1\rangle$ and diagonal $|+\rangle, |-\rangle$) **cannot be distinguished without disturbing the state**. Any eavesdropping attempt alters the photon's state and creates detectable errors (**Quantum Bit Error Rate / QBER**).
3. **Quantum Entanglement (in E91 Protocol):** Measuring entangled pairs creates correlated random bits between Alice and Bob; eavesdropping breaks Bell-inequality correlations immediately.

#### 3. How Secure Communication Works in Practice (4 Layers)
1. **Quantum Channel (Key Establishment):** Alice and Bob use a QKD protocol (e.g., **BB84** or **E91**) over optical fiber or free space to generate a shared random secret bitstring while checking for wiretaps.
2. **Classical Authenticated Channel (Verification):** Alice and Bob compare bases and a random subset of bits to check QBER. If QBER is low enough, they apply **Error Correction** and **Privacy Amplification** (hashing) to shrink any partial knowledge Eve might hold to zero.
3. **One-Time Pad (OTP) Encryption:** Using the freshly generated secret quantum key $K$, Alice encrypts her message $M$ via bitwise XOR ($C = M \oplus K$), giving mathematically unbreakable **Perfect Secrecy** (Shannon's theorem).
4. **Decryption:** Bob computes $M = C \oplus K$ safely.

#### 4. Classical Cryptography vs Quantum Cryptography

| Parameter | Classical Cryptography (RSA / AES / ECC) | Quantum Cryptography (QKD + OTP) |
| :--- | :--- | :--- |
| **Security Basis** | Mathematical complexity (factoring, logs) | Fundamental laws of quantum physics |
| **Quantum Computer Threat** | Asymmetric RSA/ECC broken by **Shor's algorithm** | **Immune** to Shor's algorithm & brute force |
| **Eavesdropper Detection** | **Impossible** (encrypted data can be copied silently) | **Automatic & instant** via QBER disturbance |
| **Forward Secrecy** | Past captured traffic can be decrypted later | Compromised sessions abort before sending data |
| **Infrastructure Needed** | Standard software & internet | Dedicated optical fiber/satellite + single-photon detectors |

#### 5. Advantages, Challenges/Limitations & Real-World Applications
- **Advantages:** Information-theoretic (future-proof) security, instant intrusion detection, automated fresh key generation.
- **Challenges & Limitations:**
  1. **Distance Limit / Attenuation:** Single photons get absorbed over long optical fibers (~100–300 km without trusted nodes or quantum repeaters).
  2. **High Cost & Hardware Imperfections:** Requires expensive single-photon sources, superconducting detectors, and precise optical alignment (side-channel detector attacks must be mitigated).
  3. **Lower Key Rate:** Slower key-generation speed than classical links and requires an initially authenticated classical channel to prevent Man-in-the-Middle impersonation.
- **Applications:** Inter-bank financial transfers, military & government diplomatic links, secure power-grid/IoT backbones, and satellite-to-ground QKD (e.g., Micius satellite).

---

## Topic 3: Quantum Teleportation — `[ASKED IN 2/3 PAPERS]`

> **SPPU PYQs Covered:**
> - *"Explain Quantum Teleportation in detail."* — **Nov 2024 Q5a [9M]**
> - *"Discuss the concept of quantum teleportation and its significance in quantum communication."* — **Nov 2025 Q6a [6M]**

### Understand in 20 Seconds (Destroy-and-Rebuild Quantum Fax)
Sci-fi teleportation scans you, **destroys** the original copy here, sends a tiny blueprint message, and **rebuilds the exact same you** over there. **Quantum Teleportation** does that for a qubit $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$! Alice does **not** even know $\alpha$ and $\beta$, and she **never physically sends the qubit particle**. Instead, using a shared **Bell pair**, Alice jointly measures her unknown qubit + her Bell half, phones Bob **2 ordinary classical bits**, and Bob tweaks his Bell half into the **exact original $|\psi\rangle$**!

![Quantum Teleportation Full Circuit, Correction Table, and Physics Rules](diagrams/u5_quantum_teleportation.png)

### What to Write Word-for-Word in the Exam

#### 1. Concept & Purpose
- **Quantum Teleportation** (Bennett et al., 1993) is a protocol that transfers an **arbitrary unknown quantum state** $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ from a sender (**Alice**) to a distant receiver (**Bob**) **without physically transmitting the quantum particle**.
- It uses **1 shared entangled Bell pair** and **2 classical bits** sent over a normal communication channel (phone/internet).
- Crucially, Alice's original state $|\psi\rangle$ is **destroyed during measurement**, so the **No-Cloning Theorem is preserved**.

#### 2. Step-by-Step Protocol (with Simple State Expansion)
Suppose Alice wants to teleport unknown qubit **$q_0$** in state $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ (where $|\alpha|^2 + |\beta|^2 = 1$):

1. **Step 1 — Share an Entangled Bell Pair:**
   An EPR source prepares qubits $(q_1, q_2)$ in $|\beta_{00}\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$ (`H` on $q_1$, then `CNOT` $q_1 \to q_2$). Alice holds $(q_0, q_1)$ and Bob holds $(q_2)$.
   - Initial 3-qubit state:
     $$|\Psi_0\rangle = |\psi\rangle \otimes |\beta_{00}\rangle = (\alpha|0\rangle + \beta|1\rangle) \otimes \frac{|00\rangle + |11\rangle}{\sqrt{2}}$$
2. **Step 2 — Alice Applies CNOT and Hadamard:**
   - Alice applies **`CNOT`** with $q_0$ as control and $q_1$ as target.
   - Alice applies **Hadamard ($H$)** on $q_0$.
   - Algebraically, expanding the 3 qubits separates cleanly into 4 equally likely branches for $(q_0 q_1)$ paired with Bob's $q_2$:
     $$|\Psi_2\rangle = \frac{1}{2}\Big[ |00\rangle(\alpha|0\rangle + \beta|1\rangle) + |01\rangle(\alpha|1\rangle + \beta|0\rangle) + |10\rangle(\alpha|0\rangle - \beta|1\rangle) + |11\rangle(\alpha|1\rangle - \beta|0\rangle) \Big]$$
3. **Step 3 — Bell Measurement & Classical Transmission:**
   Alice measures her two qubits ($q_0, q_1$) in the computational basis, obtaining **2 classical bits** $M_1 M_2 \in \{00, 01, 10, 11\}$, and sends them to Bob over a classical channel.
4. **Step 4 — Conditional Pauli Correction by Bob:**
   Depending on the 2 bits $(M_1, M_2)$ received from Alice, Bob applies one simple gate to his qubit $q_2$ ($X^{M_2}$ first, then $Z^{M_1}$):

| Alice's Bits ($M_1 M_2$) | Bob's Pre-Fix Qubit ($q_2$) | Gate Bob Applies | Final State at Bob |
| :--- | :--- | :--- | :--- |
| **`00`** | $\alpha\lvert 0\rangle + \beta\lvert 1\rangle$ | **$I$** (Do nothing) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |
| **`01`** | $\alpha\lvert 1\rangle + \beta\lvert 0\rangle$ | **$X$** (Bit flip) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |
| **`10`** | $\alpha\lvert 0\rangle - \beta\lvert 1\rangle$ | **$Z$** (Phase flip) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |
| **`11`** | $\alpha\lvert 1\rangle - \beta\lvert 0\rangle$ | **$ZX$** (Apply $X$, then $Z$) | $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$ |

#### 3. Two Fundamental Physics Guarantees (Great for 9M Questions!)
- **Obeys No-Cloning Theorem:** Alice never knows $\alpha, \beta$, and measuring $(q_0, q_1)$ destroys $|\psi\rangle$ at Alice's side — the state is *moved*, never duplicated.
- **No Faster-Than-Light Communication:** Although entanglement collapses instantaneously, Bob's qubit appears completely random until Alice's **2 classical bits ($M_1, M_2$)** arrive at $\le$ the speed of light.

#### 4. Significance in Quantum Communication *(Must include for Nov 2025 Q6a!)*
1. **Fragile State Transfer Without Photon Loss:** Directly sending a delicate qubit over noisy optical fiber risks absorption/decoherence; teleportation transmits fragile quantum states cleanly using pre-distributed entanglement and robust classical bits.
2. **Backbone of Quantum Repeaters & Quantum Internet:** Enables **entanglement swapping** across intermediate nodes so quantum networks can span global distances.
3. **Distributed & Fault-Tolerant Quantum Computing:** Allows modular quantum processors to transfer qubits between separate chips (**quantum buses**) and perform **gate teleportation** for fault-tolerant quantum gates.

---

## Topic 4: Quantum Key Distribution (BB84 Protocol) — `[ASKED IN 2/3 PAPERS]`

> **SPPU PYQs Covered:**
> - *"Describe Quantum Key Distribution in short."* — **Nov 2023 Q5b [6M]**
> - *"Describe with appropriate steps quantum key distribution process."* — **Nov 2025 Q6b [6M]**

### Understand in 20 Seconds (Matching Sunglasses Filter Test)
Alice and Bob want to invent a **secret password** over a public wire without meeting. Alice shoots single photons polarized either **straight (`+`: vertical/horizontal)** or **tilted (`×`: $45^\circ / 135^\circ$)**. Bob holds his own photon filter randomly at `+` or `×`. Later, on a public phone call, they only say **which filters they used** (NOT the bits!). Whenever both picked the **same filter**, their bits match 100%! If Eve intercepted photons in between, Eve guesses the wrong filter half the time, creating a **~25% error rate** that exposes her immediately!

*(Refer to the full visual workflow in [Topic 2's BB84 & Cryptography Diagram](diagrams/u5_qkd_bb84_crypto.png) above.)*

### What to Write Word-for-Word in the Exam

#### 1. What is QKD?
- **Quantum Key Distribution (QKD)** is a secure method for two distant parties (Alice and Bob) to establish a **shared random secret cryptographic key** using quantum states (usually single photons), with guaranteed **eavesdropper detection** from quantum mechanics.
- The most famous protocol is **BB84**, proposed by Charles Bennett and Gilles Brassard in **1984**.

#### 2. Photon Encoding in BB84 (Two Conjugate Bases)
Alice encodes bits `0` and `1` randomly in one of two non-orthogonal polarization bases:
- **Rectilinear Basis (`+`):** `0` $\to |0\rangle$ ($0^\circ$ Vertical), `1` $\to |1\rangle$ ($90^\circ$ Horizontal).
- **Diagonal Basis (`×`):** `0` $\to |+\rangle = \frac{|0\rangle+|1\rangle}{\sqrt{2}}$ ($45^\circ$), `1` $\to |-\rangle = \frac{|0\rangle-|1\rangle}{\sqrt{2}}$ ($135^\circ$).

#### 3. Step-by-Step BB84 QKD Process (5 Clear Steps)
1. **Step 1 — Quantum Transmission (Alice):**
   Alice generates a random sequence of bits (`0` or `1`) and for each bit picks a random basis (`+` or `×`). She prepares single photons in those states and sends them to Bob over a **quantum channel** (optical fiber/free space).
2. **Step 2 — Random Measurement (Bob):**
   Bob does not know Alice's bases yet, so for each arriving photon he independently picks a random measurement basis (`+` or `×`) and records his measurement outcome (`0` or `1`).
   - If Bob guesses the **same basis** as Alice $\to$ he reads the **exact bit** (100% correlation).
   - If Bob picks the **opposite basis** $\to$ he gets a **completely random 50/50 outcome**.
3. **Step 3 — Basis Reconciliation / Sifting (Public Classical Channel):**
   Alice and Bob announce **only their chosen bases** (`+` or `×`) over an authenticated public classical channel — **never the bit values!** They **discard** all positions where bases differed and **keep** the matching positions (~50% of photons) as the **Sifted Key**.
4. **Step 4 — Eavesdropper Detection (Error Rate / QBER Check):**
   Alice and Bob publicly compare a small random sample of bits from their sifted key.
   - **No spy (ideal channel):** Sample bits match with **0% error**.
   - **Spy Eve present (Intercept-Resend attack):** Eve must guess Alice's basis (`+` or `×`). Half the time (50%) Eve picks the wrong basis, disturbing the photon so that when Bob measures in Alice's correct basis, Bob gets the wrong bit 50% of the time $\to$ **$50\% \times 50\% = 25\%$ total Quantum Bit Error Rate (QBER)**! If error rate exceeds a safe threshold, they **abort** and discard the key.
5. **Step 5 — Classical Post-Processing (Error Correction & Privacy Amplification):**
   If QBER is acceptable, they run classical **Error Correction** to fix minor channel noise and **Privacy Amplification** (universal hashing) to compress the key and eliminate any trace of Eve's partial information, yielding the final **Secret Key** (used for AES or One-Time Pad).

#### 4. Copy-Ready Worked BB84 Example Table for Exams

| Photon # | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Alice's Random Bit** | `0` | `1` | `1` | `0` | `1` | `0` |
| **Alice's Random Basis** | `+` | `×` | `+` | `×` | `×` | `+` |
| **Photon Polarized As** | $0^\circ$ | $135^\circ$ | $90^\circ$ | $45^\circ$ | $135^\circ$ | $0^\circ$ |
| **Bob's Random Basis** | `+` | `+` | `×` | `×` | `×` | `×` |
| **Bob's Measured Bit** | `0` | `0` (rand) | `1` (rand) | `0` | `1` | `1` (rand) |
| **Bases Match? (Public)** | **YES** | NO | NO | **YES** | **YES** | NO |
| **Final Sifted Key** | **`0`** | — | — | **`0`** | **`1`** | — |

*(Resulting Sifted Secret Key from 6 photons = **`001`**.)*

---

## Topic 5: Classical Three-Bit Code & Error Recovery — `[ASKED IN 2/3 PAPERS]`

> **SPPU PYQs & Syllabus Covered:**
> - *"Discuss the Classical Three-Bit Code."* — **Nov 2023 Q5c [5M]**
> - *"Write a note on classical three bit code."* — **Nov 2025 Q6c [5M]**
> - *Syllabus Classical Error Correction subtopics:* Error Model Encoding, Error Recovery, The Classical Three-Bit Code.

### Understand in 20 Seconds (Shout Your Number 3 Times!)
Imagine your friend is on a noisy train line and might mishear 1 digit with 10% chance (`p = 0.1`). Instead of shouting **`0`** once, you shout **`000`**! Even if static flips 1 bit (`000 -> 010`), your friend takes a **majority vote** (two `0`s beat one `1`) and still recovers **`0`**! The only way the message breaks is if **2 or all 3** bits flip at once — which drops the error chance from `10%` down to just `2.8%`!

![Classical Three-Bit Repetition Code BSC Channel and Majority Vote Table](diagrams/u5_three_bit_code.png)

### What to Write Word-for-Word in the Exam

#### 1. Error Model: Binary Symmetric Channel (BSC)
- In classical digital systems, noise over a wire or memory is commonly modeled as a **Binary Symmetric Channel (BSC)**: each transmitted bit flips independently ($0 \to 1$ or $1 \to 0$) with **bit-flip probability $p$** (also written $p_e$), and remains intact with probability **$1 - p$**.
- **Unencoded error probability:** Without error correction, the chance of receiving a wrong bit is simply **$p$**.

#### 2. Encoding & Decoding (Classical Three-Bit Repetition Code)
- **Encoding Rule (Redundancy = 3):** Replace each logical data bit $k \in \{0, 1\}$ with a 3-bit codeword:
  $$0 \longrightarrow 000, \qquad 1 \longrightarrow 111$$
  *(In reversible circuit form, this is done with two CNOT gates copying $k$ onto two `0` ancilla bits.)*
- **Error Recovery / Decoding Rule (Majority Voting):** Count the `0`s and `1`s in the received 3-bit word and output whichever bit appears **at least twice**:
  - `{000, 100, 010, 001}` $\longrightarrow$ Decodes to **`0`** *(corrects 0 or any 1 bit-flip!)*
  - `{111, 011, 101, 110}` $\longrightarrow$ Decodes to **`1`** *(corrects 0 or any 1 bit-flip!)*

#### 3. Mathematical Reliability Analysis (Proof of Improvement)
Suppose codeword `000` is transmitted across a BSC with independent flip probability $p$:
- **Success cases (0 flips or 1 flip):**
  $$P_{\text{success}} = (1 - p)^3 + 3p(1 - p)^2$$
- **Failure cases (2 flips or 3 flips — majority vote chooses wrong bit `1`):**
  $$P_{\text{error}} = 3p^2(1 - p) + p^3 = 3p^2 - 2p^3$$
- **Condition for improvement:** Encoding lowers error whenever $3p^2 - 2p^3 < p$, which holds for all **$p < 0.5$** (and in Big-O notation drops error from $O(p)$ to **$O(p^2)$**).
- **Numerical Example:** If $p = 0.1$ (10% error unencoded), encoded error becomes:
  $$P_{\text{error}} = 3(0.1)^2 - 2(0.1)^3 = 0.03 - 0.002 = 0.028 \text{ (2.8\% — over 3.5}\times\text{ safer!)}$$

#### 4. Classical Error Recovery Techniques & Limitations *(Syllabus Point)*
- **Other Classical Recovery Methods (from SPPU notes):**
  - **Error Detection:** Parity bits, Checksums, Cyclic Redundancy Check (**CRC**).
  - **Forward Error Correction (FEC):** Repetition codes, **Hamming codes**, **BCH**, and **Reed-Solomon** codes (add structured redundant bits to correct errors without retransmission).
  - **ARQ & Hybrid Recovery:** Automatic Repeat reQuest (re-send corrupted packets) and **Interleaving** (spreads burst errors across multiple codewords).
- **Limitations of the 3-Bit Code:** Adds **3× bandwidth/storage overhead**, **cannot correct 2 or more simultaneous errors** (burst errors), and **cannot be directly copied onto qubits** due to the **No-Cloning Theorem** (though *entangling* qubits gives the quantum 3-qubit bit-flip code).

---

## Topic 6: Fault Tolerance (+ Case Study: NISQ) — `[ASKED IN 2/3 PAPERS]`

> **SPPU PYQs Covered:**
> - *"Write a short Note on Fault Tolerance."* — **Nov 2023 Q6c [5M]**, **Nov 2025 Q5b [5M]**
> - *Syllabus & PPT Case Study:* Fault Tolerance + NISQ (Noisy Intermediate-Scale Quantum).

### Understand in 20 Seconds (Fix the Airplane Engine Mid-Flight — Never Land!)
Suppose you encoded data to protect it from noise, and now you want to run a `CNOT` gate on it. If you **decode** the data first, run the gate, and **re-encode** it afterwards, the data is **completely naked** during the gate — and worse, a single faulty `CNOT` gate can **spread 1 tiny error into multiple qubits (Error Propagation)**! **Fault Tolerance** means doing every computation and every error-check **directly inside the protected encoded state without ever decoding**, so errors never snow-ball out of control!

![Fault Tolerance, Encoding Challenges, and Quantum Noise Models](diagrams/u5_fault_tolerance_and_noise.png)

### What to Write Word-for-Word in the Exam

#### 1. Definition of Fault Tolerance
- **Fault Tolerance** is the property that enables a classical or quantum system to **continue operating accurately and reliably even when individual components (qubits, logic gates, wires, or measurements) fail or suffer errors**.
- In Quantum Computing, **Fault-Tolerant Quantum Computation (FTQC)** means performing encoded logical gates, state preparation, and syndrome error correction **directly on encoded codewords without ever decoding back to raw unprotected qubits**.

#### 2. Key Mechanisms & Principles of Fault Tolerance
1. **Preventing Error Propagation (Cascading Failures):** Uncontrolled multi-qubit gates (like `CNOT`) can spread an error from 1 qubit to 2 or more qubits within the same error-correcting block, breaking recovery.
2. **Transversal Gates:** Applying a logical gate bitwise across separate qubits of code blocks (e.g., applying gate $U$ independently to qubit $i$ of Block A and qubit $i$ of Block B) guarantees that a single fault inside one gate affects **at most 1 qubit per code block**, keeping errors correctable.
3. **Fault-Tolerant Syndrome Extraction:** Measuring error syndromes using **verified ancilla qubits** (such as Shor-style cat states) so measurement faults cannot corrupt the underlying data block.
4. **Quantum Threshold Theorem:** If the physical error probability per gate/operation $p$ is kept **below a critical threshold $p_{\text{th}}$** (typically ~$10^{-2}$ to $10^{-4}$ depending on the code), errors can be suppressed exponentially through concatenated or surface codes, allowing **arbitrarily long, reliable quantum computations**.

#### 3. General Fault-Tolerant Design Strategies *(From SPPU Notes)*
- **Redundancy Types:**
  - **Hardware Redundancy:** Extra backup physical qubits, gates, or modules (e.g., logical qubits built from many physical qubits).
  - **Software / Time Redundancy:** Repeating syndrome measurements and verification checks.
  - **Information Redundancy:** Error-correcting parity/syndrome bits embedded in the code.
- **Fault Handling Lifecycle:** **Failure Detection** (continuous monitoring/parity checks) $\to$ **Fault Isolation** (containing a bad gate/module before spread) $\to$ **Error Recovery** (applying Pauli fixes or switching to backups).
- **Trade-offs:** High qubit/circuit overhead, increased latency, and cost-versus-reliability engineering complexity.

#### 4. Short Case Study Note: NISQ Era *(From Syllabus/PPT Overview)*
- Today's quantum computers (50–1000 noisy qubits, e.g., IBM, Google devices) are in the **NISQ (Noisy Intermediate-Scale Quantum)** era: **too noisy and too small** to implement full Fault-Tolerant Error Correction yet (which needs thousands of physical qubits per logical qubit).
- Therefore, NISQ relies on **shallow circuits**, **Error Mitigation** (zero-noise extrapolation), and **hybrid quantum-classical algorithms** (**VQE, QAOA**) until full Fault-Tolerant hardware matures.

---

## Topic 7: Error Model Encoding Challenges & Quantum Noise Models — `[ASKED IN 2/3 PAPERS]`

> **SPPU PYQs Covered:**
> - *"What are some practical challenges and limitations associated with error model encoding in quantum computing."* — **Nov 2023 Q5a [6M]**
> - *"Explain Noise and error models in quantum systems."* — **Nov 2024 Q6b [8M]**

*(Refer to the visual summary in [Topic 6 & 7's Fault Tolerance, Challenges & Noise Diagram](diagrams/u5_fault_tolerance_and_noise.png) above.)*

### Part A: Practical Challenges & Limitations of Error Model Encoding *(Nov 2023 Q5a — 6 Marks)*

#### 1. Three Fundamental Quantum Hurdles (vs Classical Coding)
1. **No-Cloning Theorem:** Unlike classical bits (`0 -> 000`), an unknown quantum state $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ **cannot be cloned** ($|\psi\rangle|\psi\rangle|\psi\rangle$ is illegal).
   - *Workaround:* Use **entanglement** instead of cloning via CNOT onto $|00\rangle$ ancillas: $\alpha|0\rangle + \beta|1\rangle \to \alpha|000\rangle + \beta|111\rangle$.
2. **Measurement Destroys Superposition:** Reading a qubit directly collapses $\alpha|0\rangle + \beta|1\rangle$ to `0` or `1`, wiping out quantum amplitudes $\alpha, \beta$.
   - *Workaround:* Measure **error syndromes** ($M_1 = Z_1Z_2$, $M_2 = Z_2Z_3$) onto extra ancilla qubits so we detect *which* qubit flipped (`00 -> I, 10 -> X1, 11 -> X2, 01 -> X3`) without collapsing the logical data!
3. **Continuous Nature of Quantum Errors:** Classical errors are discrete flips (`0` or `1`). A qubit sits on a continuous Bloch sphere, so noise can rotate it by an arbitrarily tiny angle $\epsilon$!
   - *Workaround (**Error Digitization**):* Measuring discrete parity syndromes projects/collapses continuous errors into a discrete combination of **Pauli operators $\{I, X, Z, XZ\}$**.

#### 2. Practical Engineering Limitations on Real Hardware
- **Massive Qubit Overhead:** A basic bit-flip or phase-flip code needs 3 qubits, the **Shor Code** needs **9 physical qubits** for 1 logical qubit, **Steane Code** needs **7 qubits**, and realistic **Surface Codes** need **hundreds to thousands of physical qubits per logical qubit**.
- **Imperfect Encoding/Decoding Circuits:** The encoding and syndrome-check gates themselves are noisy and can introduce new errors while trying to fix old ones.
- **Fast Real-Time Decoding Bottleneck & Correlated Noise:** Classical decoders must compute corrections faster than qubit coherence times ($T_1, T_2$, often microseconds!), and real hardware suffers **burst/correlated crosstalk** that breaks independent-error assumptions.

---

### Part B: Noise & Error Models in Quantum Systems *(Nov 2024 Q6b — 8 Marks)*

#### 1. What is Quantum Noise?
- Because a quantum system cannot be completely isolated from its surrounding environment (stray magnetic/electric fields, thermal photons, imperfect laser/microwave pulses), the system unintentionally **entangles with the environment**, causing **decoherence** and computational errors.
- Mathematically, open quantum noise evolution on density matrix $\rho$ is modeled using **Kraus (Operator-Sum) Operators** $\{E_k\}$:
  $$\mathcal{E}(\rho) = \sum_k E_k \rho E_k^\dagger, \qquad \text{where } \sum_k E_k^\dagger E_k = I$$

#### 2. Coherent vs Incoherent Noise
- **Coherent Noise:** Systematic, unitary over-rotations or calibration drifts (e.g., applying $R_x(\theta + \delta)$ instead of $R_x(\theta)$) — deterministic errors that can accumulate quadratically across deep circuits.
- **Incoherent (Stochastic) Noise:** Random interaction/entanglement with the environment causing loss of quantum purity (modeled as probabilistic Kraus channels below).

#### 3. Five Standard Quantum Error & Noise Models
1. **Bit-Flip Channel ($X$ Error):** Flips $|0\rangle \leftrightarrow |1\rangle$ with probability $p$, and leaves the state unchanged ($I$) with probability $1 - p$.
   - Kraus operators: $E_0 = \sqrt{1-p}\,I, \quad E_1 = \sqrt{p}\,X$.
2. **Phase-Flip Channel ($Z$ Error):** Leaves $|0\rangle \to |0\rangle$ and flips the phase of $|1\rangle \to -|1\rangle$ (maps $|+\rangle \leftrightarrow |-\rangle$) with probability $p$. *Purely quantum — has no classical equivalent!*
   - Kraus operators: $E_0 = \sqrt{1-p}\,I, \quad E_1 = \sqrt{p}\,Z$.
3. **Bit-Phase Flip Channel ($Y / XZ$ Error):** Simultaneously flips **both** bit and phase with probability $p$ (Kraus operator $\sqrt{p}\,Y = i\sqrt{p}\,XZ$). Any single-qubit error can be expanded as a linear combination of $\{I, X, Z, Y\}$.
4. **Depolarizing Channel:** With probability $p$, the qubit state is completely scrambled into the maximally mixed state $I/2$ (or equivalently hit equally by $X, Y, Z$ errors with probability $p/3$ each). On the Bloch sphere, it **uniformly shrinks the Bloch vector** toward the center.
5. **Decoherence Channels — Amplitude Damping ($T_1$) & Phase Damping ($T_2$):**
   - **Amplitude Damping ($T_1$ Relaxation):** Models spontaneous **energy dissipation** where an excited state $|1\rangle$ decays down to the ground state $|0\rangle$ (e.g., photon emission).
   - **Phase Damping / Dephasing ($T_2$ Relaxation):** Models loss of relative quantum phase coherence between $|0\rangle$ and $|1\rangle$ **without** energy exchange, turning pure superpositions into classical mixtures.

*(Note: Measurement errors / readout bit-flips and SPAM [State Preparation and Measurement] errors are also modeled in real NISQ backends.)*

---

## Last-Night 2-Minute Unit V Pocket Card

| Question Appears in Exam | Think of This Story | Must-Write Keywords | Must-Draw Diagram |
| :--- | :--- | :--- | :--- |
| **Quantum Dense Coding** `[3/3]` | Send 2 classical bits inside **1 qubit** via twin Bell pair | Bell pair $\lvert\Phi^+\rangle$, `00->I, 01->X, 10->Z, 11->ZX`, Bob applies `CNOT + H + Measure` | `H + CNOT` $\to$ Alice Gate $\to$ `CNOT + H` + Meters |
| **Quantum Cryptography** `[3/3]` | Soap-bubble secret protected by **laws of physics** | **No-Cloning**, **Observer Effect**, QKD + OTP, Immune to Shor's, Fiber photon-loss challenge | Classical vs Quantum table + 2 Laws |
| **Quantum Teleportation** `[2/3]` | Destroy-and-rebuild unknown $\lvert\psi\rangle$ via **2 cl. bits** | Bell pair, Alice `CNOT+H+Meas`, 2 cl. bits $(M_1, M_2)$, Bob fixes $X^{M_2}, Z^{M_1}$, Repeaters | 3-wire Teleportation Circuit |
| **QKD (BB84)** `[2/3]` | Matching `+` and $\times$ sunglasses filter test | `+` ($0^\circ, 90^\circ$) & $\times$ ($45^\circ, 135^\circ$), Sifting bases, **25% Eve QBER**, Privacy Amp. | 4- or 6-column BB84 Sifting Table |
| **Classical 3-Bit Code** `[2/3]` | Shout 3 times & take majority vote | BSC prob $p$, `0->000, 1->111`, fixes $\le 1$ flip, $P_{\text{err}} = 3p^2 - 2p^3 < p$ ($p < 0.5$) | BSC Channel + `Encode -> Noise -> Vote` |
| **Fault Tolerance** `[2/3]` | Compute & check errors **WITHOUT decoding** | Avoid error propagation, **Transversal Gates**, Ancilla Syndrome, **Threshold Theorem**, NISQ | `Encoded -> Transversal Gate -> Syndrome Fix` |
| **Encoding Challenges & Noise** `[2/3]` | 3 QEC hurdles + 5 quantum noise channels | No-Cloning, Collapse (Syndrome), Continuous (Digitization `{I,X,Z,XZ}`), Bit/Phase/Depolarizing/$T_1,T_2$ | 4 Pauli Error Boxes + 3 Hurdles |
