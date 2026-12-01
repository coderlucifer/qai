# 🧱 QAI Unit IV — Prerequisites & Foundations (Quantum Machine Learning)

> **New to Quantum Machine Learning (QML)? Read this guide FIRST!**
> Unit IV blends **Machine Learning** (regression, clustering, SVM, neural networks, boosting) with **Quantum Computing** (state encoding, SWAP tests, parameterized circuits, linear algebra). This guide explains every prerequisite piece from scratch with clean visual diagrams before you dive into [QAI_Unit4_Answers.md](QAI_Unit4_Answers.md).

---

## 📌 Why Unit IV Works Differently from Unit III

- **Unit III** focused on *purely theoretical quantum algorithms* (Deutsch, Shor, Grover) that require massive error-corrected quantum computers.
- **Unit IV** focuses on **Quantum Machine Learning (QML)** — teaching computers to **learn patterns from data** using quantum physics. Many Unit IV models (like **VQC, QNN, QSVM, VQA**) are **hybrid quantum-classical algorithms** designed to run even on today's noisy quantum hardware (**NISQ** devices)!

---

## 1. Classical ML vs Quantum-Enhanced Machine Learning (QEML)

### Classical Machine Learning in 30 Seconds
Classical ML takes numbers as feature vectors (e.g., $x = [\text{Age}, \text{Income}]$), multiplies large matrices using CPUs/GPUs, measures an error (**Loss**), and tweaks weights to predict labels (**Classification**) or continuous numbers (**Regression**).

- **Bottleneck:** Modern datasets have millions of rows ($N$) and thousands of features ($d$). Matrix inversion ($O(N^3)$) and pairwise kernel checks ($O(N^2 d)$) become painfully slow on classical hardware.

### Quantum-Enhanced Machine Learning (QEML)
QEML uses qubits, superposition, and entanglement to speed up those slow linear-algebra subroutines or map data into exponentially huge **Hilbert spaces ($2^n$-dimensional space)** using only $n$ qubits.

![Classical ML vs Quantum-Enhanced ML Paradigms](diagrams/u4_ml_vs_qml.png)

### The 4 Paradigms of QML (Data Type × Algorithm Type)

| Quadrant | Data Type | Device / Algorithm | Meaning & Example |
|----------|-----------|--------------------|-------------------|
| **CC** | Classical | Classical | Standard ML or *quantum-inspired* classical algorithms (Tensor Networks) |
| **CQ** | Classical | **Quantum** | **Quantum-Enhanced ML (Unit IV Focus!)** — classical images/tables solved by QSVM, QNN, HHL, Q-kNN |
| **QC** | Quantum | Classical | Classical AI analyzing outputs from quantum experiments (Quantum State Tomography) |
| **QQ** | Quantum | Quantum | Quantum computer directly learning from quantum states produced by sensors/simulators |

---

## 2. How Classical Data Enters a Quantum Computer (Data Encoding)

A quantum computer does NOT understand CSV files or integers directly. The first step in every QML algorithm is **Data Encoding (State Preparation / Embedding)**: turning a classical vector $x$ into a quantum state $|\psi(x)\rangle$.

![Quantum Data Encoding Methods](diagrams/u4_data_encoding.png)

### The 3 Encoding Methods You Must Know

1. **Basis Encoding:**
   - Converts binary integers directly into computational basis states using Pauli-$X$ gates.
   - *Example:* $x = [1, 0, 1] \implies |101\rangle$.
   - *Cost:* $N$ bits require $N$ qubits (no compression).

2. **Angle Encoding (Rotation Encoding) — *Most Common in NISQ / QNN / VQC*:**
   - Uses continuous features as rotation angles inside $R_y(x_i)$ or $R_x(x_i)$ gates:
     $$|\psi(x)\rangle = \bigotimes_{i=0}^{N-1} R_y(x_i)|0\rangle$$
   - *Example:* $x = [0.5, 1.2] \implies R_y(0.5)|0\rangle \otimes R_y(1.2)|0\rangle$.
   - *Cost:* $N$ features use $N$ qubits, shallow depth = low noise!

3. **Amplitude Encoding — *Used in HHL, Q-kNN & Clustering*:**
   - Stores normalized vector elements $x = [x_0, x_1, \dots, x_{N-1}]$ ($\sum |x_i|^2 = 1$) inside the **amplitudes** of a superposition:
     $$|\psi(x)\rangle = \sum_{i=0}^{N-1} x_i |i\rangle$$
   - *Example:* $x = [0.5, 0.5, 0.5, 0.5]$ fits into just **2 qubits**: $0.5|00\rangle + 0.5|01\rangle + 0.5|10\rangle + 0.5|11\rangle$.
   - *Exponential Compression:* **$N$ features fit into only $\lceil\log_2 N\rceil$ qubits!** (1,024 features = 10 qubits!).

### What is QRAM (Quantum Random Access Memory)?
Just like classical RAM retrieves stored data by memory address, **QRAM** lets a quantum computer load classical vectors into a superposition of memory addresses in $O(\log N)$ time:
$$\sum_j \alpha_j |j\rangle |0\rangle \xrightarrow{\text{QRAM}} \sum_j \alpha_j |j\rangle |x_j\rangle$$
- **Practical Catch ("Data Loading Bottleneck"):** Large-scale hardware QRAM does not exist yet; deep state-preparation circuits can erode theoretical speedups if data loading takes $O(N)$ gates.

---

## 3. Measuring Similarity & Distance: The Quantum SWAP Test

In ML algorithms like **k-Nearest Neighbours (k-NN)**, **K-Means Clustering**, and **SVM Kernels**, the core operation is measuring *"how close are two data points $x$ and $y$?"*

Quantum computers measure closeness using the **SWAP Test**!

![The Quantum SWAP Test Circuit and Distance Estimation](diagrams/u4_swap_test.png)

### How the SWAP Test Works (3 Steps)
Given an **Ancilla qubit** $|0\rangle$ and two data state registers $|\psi\rangle$ and $|\phi\rangle$:
1. Apply **Hadamard ($H$)** to Ancilla ➔ $\frac{|0\rangle+|1\rangle}{\sqrt{2}}|\psi\rangle|\phi\rangle$.
2. Apply **Controlled-SWAP (Fredkin Gate)** controlled by Ancilla: swaps $|\psi\rangle \leftrightarrow |\phi\rangle$ only if Ancilla is $|1\rangle$.
3. Apply second **Hadamard ($H$)** to Ancilla and measure $P(0)$:
   $$P(0) = \frac{1}{2} + \frac{1}{2}|\langle\psi|\phi\rangle|^2 \implies |\langle\psi|\phi\rangle|^2 = 2P(0) - 1$$

### Why This Solves Distance in QML
For any two vectors $x$ and $c$:
$$\|x - c\|^2 = \|x\|^2 + \|c\|^2 - 2\langle x | c \rangle$$
Since quantum mechanics computes the inner product $\langle x | c \rangle$ natively via the SWAP test **without reading out individual coordinates**, quantum algorithms can estimate Euclidean distances in $O(\log d)$ qubits!
- **Overlap = 1 ($P(0) = 1.0$):** Vectors are identical (Distance = 0).
- **Overlap = 0 ($P(0) = 0.5$):** Vectors are completely orthogonal (unrelated).

---

## 4. Rotation Gates, Parameterized Circuits (Ansatz) & Hybrid Loops

In classical deep learning, a network learns by adjusting **weights ($W$)**. In Quantum Neural Networks (**QNN**) and Variational Quantum Algorithms (**VQA**), the weights are **tunable rotation angles $\theta$** inside single-qubit rotation gates!

### 4.1 Single-Qubit Rotation Gates ($R_x, R_y, R_z$)

| Gate | Matrix Definition | Geometric Meaning on Bloch Sphere |
|------|-------------------|-----------------------------------|
| $R_x(\theta)$ | $\begin{pmatrix} \cos(\theta/2) & -i\sin(\theta/2) \\ -i\sin(\theta/2) & \cos(\theta/2) \end{pmatrix}$ | Rotates state around the **X-axis** by angle $\theta$ |
| $R_y(\theta)$ | $\begin{pmatrix} \cos(\theta/2) & -\sin(\theta/2) \\ \sin(\theta/2) & \cos(\theta/2) \end{pmatrix}$ | Rotates state around the **Y-axis** by angle $\theta$ (real amplitudes!) |
| $R_z(\theta)$ | $\begin{pmatrix} e^{-i\theta/2} & 0 \\ 0 & e^{i\theta/2} \end{pmatrix}$ | Rotates **phase** around the **Z-axis** by angle $\theta$ |

![Parameterized Quantum Circuits and Hybrid Optimization Loop](diagrams/u4_pqc_hybrid_loop.png)

### 4.2 How Hybrid Quantum-Classical Training Works
1. **Feature Map $S(x)$:** Encodes input data $x$.
2. **Ansatz / Variational Layer $W(\theta)$:** Parameterized rotations ($R_y(\theta), R_z(\theta)$) + **CNOT entanglers**.
3. **Readout (Expectation Value):** Run the circuit many times ("shots") and average the Pauli-$Z$ measurement to get a smooth continuous output $\langle Z \rangle \in [-1, +1]$.
4. **Classical Cost Function & Optimizer:** Computes error (e.g., MSE or Cross-Entropy) and updates $\theta$ using gradient-free optimizers (**COBYLA, SPSA**) or gradient-based **Adam** via the **Parameter-Shift Rule**:
   $$\frac{\partial f(\theta)}{\partial \theta} = \frac{1}{2}\left[f\left(\theta + \frac{\pi}{2}\right) - f\left(\theta - \frac{\pi}{2}\right)\right]$$

---

## 5. Linear Algebra & Eigenvalue Foundations (For HHL & Regression)

Algorithms like **HHL** and **Quantum PCA** rely on these 3 core linear algebra facts:
1. **Systems of Linear Equations ($A\vec{x} = \vec{b}$):** Solving for unknown vector $\vec{x} = A^{-1}\vec{b}$ powers Linear Regression and Least-Squares SVM.
2. **Spectral Decomposition:** Any Hermitian matrix $A$ can be written in terms of its orthogonal **eigenvectors** $|u_j\rangle$ and **eigenvalues** $\lambda_j$:
   $$A = \sum_j \lambda_j |u_j\rangle\langle u_j| \implies A^{-1} = \sum_j \frac{1}{\lambda_j}|u_j\rangle\langle u_j|$$
   Dividing each eigenvector amplitude by $\lambda_j$ is literally matrix inversion!
3. **Quantum Phase Estimation (QPE):** Uses controlled-$e^{iAt}$ gates + Inverse QFT to extract eigenvalues $\lambda_j$ of a unitary operator onto a register of clock qubits — the exact engine inside HHL!

---

## 6. Essential QML Glossary (Quick Exam Reference)

| Term | Plain-English Meaning |
|------|-----------------------|
| **NISQ** | *Noisy Intermediate-Scale Quantum* — current generation of 50–1000 qubit computers that have noise and lack full error correction. |
| **Quantum Feature Map** | Circuit $U_\Phi(x)$ mapping classical data $x$ into a high-dimensional $2^n$-D quantum state $\lvert\Phi(x)\rangle$. |
| **Quantum Kernel** | Similarity score $K(x_i, x_j) = \lvert\langle\Phi(x_i)\vert\Phi(x_j)\rangle\rvert^2$ computed on a QPU for QSVM. |
| **Ansatz** | A chosen parameterized circuit template $U(\vec{\theta})$ used as a trial solution in QNN/VQA. |
| **Barren Plateau** | Training problem where gradients vanish exponentially ($\nabla L \to 0$) as random quantum circuits grow wider/deeper. |
| **Data Re-uploading** | Feeding input $x$ repeatedly between trainable layers $W(\theta)$ to give a QNN non-linear decision power. |

---

## ✅ Unit IV Readiness Checklist

- [ ] I know the 3 encoding methods (**Basis**, **Angle**, **Amplitude**) and why Amplitude needs only $\log_2 N$ qubits.
- [ ] I understand the **SWAP Test** ($H \to \mathrm{c\text{-}SWAP} \to H \to M$) computes state overlap $|\langle\psi|\phi\rangle|^2$ for distance.
- [ ] I understand how **Rotation Gates ($R_y(\theta)$)** act like trainable weights in a **Parameterized Quantum Circuit (Ansatz)**.
- [ ] I know how the **QPU $\leftrightarrow$ Classical CPU** hybrid feedback loop trains QNNs and VQAs.
- [ ] I understand that **matrix inversion** means dividing eigenvector weights by eigenvalues ($\lambda_j \to 1/\lambda_j$).

👉 **Ready! Now move to [QAI_Unit4_Answers.md](QAI_Unit4_Answers.md) for all Unit IV subtopics and solved PYQs in sequence.**
