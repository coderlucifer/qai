# 🎯 QAI Unit IV: Zero-Confusion Exam Survival Guide (Quantum Machine Learning)

> **Unit 4 is actually EASIER than Unit 3!** Why? Because **you already know Machine Learning** (Regression, Clustering, k-NN, SVM, Neural Networks, Boosting).
> Quantum ML simply takes those same ML algorithms you already know and swaps in **one or two quantum tricks** (like the **SWAP Test** or **HHL**) to make them faster!
> This guide cuts out all scary math and gives you **plain-English intuition + 30-second diagrams + copy-ready SPPU exam answers** to score **15–18 / 18 marks** cleanly.

---

## 🚦 Step 0: The 60-Second Unit 4 Decoder (Only 5 Ideas!)

Before reading any question, learn just **5 simple words**. Everything in Unit 4 is built from these 5 LEGO blocks:

| Term You See | What It Means in Plain English | Everyday Analogy |
|--------------|--------------------------------|------------------|
| **1. Data Encoding** (`S(x)`) | Loading normal numbers (`[0.6, 0.8]`) into qubits (`Angle` or `Amplitude` encoding) | Converting a photo into JPEG bytes so a computer can open it |
| **2. SWAP Test** | A **quantum distance/similarity meter** checking how close two vectors $\lvert x\rangle$ and $\lvert u\rangle$ are | A laser scanner returning `P(0)=1` if two items match, `0.5` if completely different |
| **3. Ansatz / PQC** (`W(θ)`) | A quantum circuit with **tunable angle knobs `θ`** (just like Neural Network weights!) | Tuning radio dials (`θ₁, θ₂`) until the output matches the true label |
| **4. Hybrid Loop** (`QPU ↔ CPU`) | Quantum chip makes a fast guess $\to$ normal laptop checks the error and adjusts knobs `θ` | Student tries solving a problem $\to$ Teacher gives feedback $\to$ Repeat |
| **5. HHL Algorithm** | A quantum shortcut to solve giant equations **$Ax = b$** in **$O(\log N)$** time | Solving 1 million simultaneous equations in seconds instead of days |

**If you remember just these 5 ideas, Unit 4 makes total sense!**

---

## 📊 Step 1: The Smart 80/20 Exam Plan for Unit 4

Look at the exact trend across **2023, 2024, and 2025 SPPU papers** (`Q3` or `Q4` = **18 marks**):

- 🔴 **Topic 1 — Nearest Neighbour Search (Q-kNN):** Appeared in **ALL 3/3 papers (100%)**! Guaranteed marks!
- 🟡 **Topics 2–7 (Asked 2/3 papers each):** Quantum Linear Algebra (HHL), QSVM, Quantum Neural Networks (QNN), Variational Quantum Algorithms (VQA), Quantum Boosting, Classification.
- 🟢 **Topic 8 (New in 2025):** Regression.
- ⚪ **Topic 9 (Gap Topic — 0/3 papers):** Clustering (in syllabus & college notes `QAI-4.pdf`!).

![Unit 4 One-Page QML Memory Map](diagrams/u4_easy_cheat_sheet_map.png)

---

## ✏️ Step 2: 6 Simple Diagrams You Can Draw in 30 Seconds in the Exam Hall

Never write text-only walls! Sketch the matching 3–4 box diagram below for whichever question appears — it immediately earns extra presentation marks:

![6 Simple Unit 4 Exam Diagrams](diagrams/u4_easy_exam_circuits.png)

---

## 🔥 Topic 1 (ASKED 3/3 PAPERS — GUARANTEED!): Nearest Neighbour Search (Q-kNN)

> **Exam Questions Covered:**
> - *"Explain Nearest Neighbour Search in detail."* (2023 — 6m, 2024 — 9m)
> - *"Elaborate the steps for nearest neighbour search with example."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
Imagine a new patient arrives ($u$), and you want to find the closest matching past patient from a folder of $M$ records.
- **Normal computer:** Measures Euclidean distance to EVERY record one by one ($O(M \cdot d)$).
- **Quantum k-NN:** Loads ALL records at once using **QRAM**, measures similarity using the **SWAP Test**, and uses **Grover's Search** to grab the closest match in **$O(\sqrt{M}\log d)$** time!

![Quantum Nearest Neighbour Search Pipeline](diagrams/u4_nearest_neighbour.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **Quantum Nearest Neighbour Search (Q-kNN)** is a supervised QML algorithm that classifies a query point $u$ by finding the $k$ closest training vectors in a database of $M$ samples using **QRAM**, the **SWAP Test**, and **Grover Minimum Search**.

**2. Draw Diagram:** *(Draw Diagram #1 `SWAP Test`: `|0⟩ → [H] → ● → [H] → [M]`, `|ψ⟩ → ×`, `|φ⟩ → ×`, OR draw the 5-step pipeline boxes above!)*

**3. 6 Simple Steps of Quantum Nearest Neighbour Search:**
1. **Normalize Data:** Scale training vectors $x_1, \dots, x_M$ and query $u$ to unit length ($\|x_j\| = \|u\| = 1$) and convert them into quantum states $|x_j\rangle$ and $|u\rangle$.
2. **Load Data via QRAM:** Use **QRAM** (Quantum RAM) to load all $M$ training vectors into a single superposition simultaneously:
   $$\frac{1}{\sqrt{M}}\sum_{j=1}^M |j\rangle|x_j\rangle|u\rangle$$
3. **Measure Similarity with SWAP Test:** Run the **SWAP Test** between $|x_j\rangle$ and $|u\rangle$. Measuring the ancilla qubit as `0` occurs with probability:
   $$P(0) = \frac{1}{2} + \frac{1}{2}|\langle x_j | u \rangle|^2$$
   *(Higher $P(0)$ means higher similarity! Identical vectors give $P(0) = 1.0$; totally unrelated orthogonal vectors give $P(0) = 0.5$).*
4. **Calculate Euclidean Distance:** Convert inner product $\langle x_j | u \rangle$ into squared distance using:
   $$D^2(x_j, u) = \|x_j\|^2 + \|u\|^2 - 2\|x_j\|\|u\||\langle x_j | u \rangle|$$
5. **Quantum Minimum Search:** Apply **Dürr–Høyer Minimum Search** (a Grover search variant) to find the index $j^*$ with the smallest distance in **$O(\sqrt{M})$** queries instead of classical $O(M)$.
6. **Majority Vote Classification:** Read out the top-$k$ nearest neighbors and assign the most common class label to $u$.

**4. Easy Worked Numerical Example:**
Suppose query point **$u = [0.6, 0.8]$**, and we have 2 training points: **$x_1 = [0.8, 0.6]$ (Class A)** and **$x_2 = [0.0, 1.0]$ (Class B)**.
- **Check $x_1$:** Dot product $= (0.8)(0.6) + (0.6)(0.8) = \mathbf{0.96}$.
  - Distance $D^2(u, x_1) = 1 + 1 - 2(0.96) = 0.08 \implies D_1 = \mathbf{0.283}$.
- **Check $x_2$:** Dot product $= (0.0)(0.6) + (1.0)(0.8) = \mathbf{0.80}$.
  - Distance $D^2(u, x_2) = 1 + 1 - 2(0.80) = 0.40 \implies D_2 = \mathbf{0.632}$.
- **Result:** Since $0.283 < 0.632$, **$x_1$ is closer ➔ Query $u$ belongs to Class A!**

**5. Complexity Advantage:** Reduces classical $O(M \cdot d)$ down to **$O(\sqrt{M} \cdot \log d)$** (quadratic speedup in samples $M$, exponential in dimensions $d$).

---

## ⭐ Topic 2 (ASKED 2/3 PAPERS): Quantum Algorithms for Linear Algebra

> **Exam Questions Covered:**
> - *"Explain Quantum Algorithms for Linear Algebra."* (2024 — 9m)
> - *"Discuss quantum algorithms for linear algebra."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
Every ML model (Regression, PCA, SVM) needs giant matrix calculations like solving $A\vec{x} = \vec{b}$. Since quantum gates are literally matrices acting on qubit vectors, quantum algorithms like **HHL**, **QFT**, and **qPCA** solve giant matrix operations in **$O(\log N)$** time instead of **$O(N^3)$**!

![Quantum Algorithms for Linear Algebra](diagrams/u4_hhl_linear_algebra.png)

### 📝 What to Write Word-for-Word in Exam

**1. Introduction (From `QAI-4.pdf`):**
- Linear algebra is the mathematical language of quantum computing (states = vectors, gates = unitary matrices).
- **Quantum Algorithms for Linear Algebra** use superposition and entanglement to perform vector and matrix computations on huge $N \times N$ matrices exponentially faster than classical computers.

**2. Draw Diagram:** *(Draw Diagram #2 `HHL Algorithm`: `|0⟩`, `Clock`, `|b⟩` passing through `[QPE] → [Ry(1/λ)] → [QPE†] → [Measure]`, giving $|x\rangle = A^{-1}|b\rangle$!)*

**3. 6 Key Quantum Algorithms for Linear Algebra:**
1. **HHL Algorithm (Harrow–Hassidim–Lloyd, 2009):**
   - Solves linear systems $A\vec{x} = \vec{b}$ in **$O(\log N)$** time (vs classical $O(N)$ or $O(N^3)$) when $A$ is sparse.
   - **4 Simple Steps of HHL:**
     1. *Encode $\vec{b}$* into quantum amplitudes $|b\rangle$.
     2. *Apply QPE (Quantum Phase Estimation)* to extract matrix eigenvalues $\lambda_j$.
     3. *Controlled Rotation ($R_y$)* on an ancilla qubit to encode the inverse $1/\lambda_j$.
     4. *Inverse QPE ($\mathrm{QPE}^\dagger$) & Measure* ancilla $|1\rangle$ $\implies$ solution state $|x\rangle = A^{-1}|b\rangle$.
2. **Quantum Fourier Transform (QFT):** Fast basis change used for matrix diagonalization, QPE, and Shor's algorithm ($O(n^2)$ gates).
3. **Quantum Phase Estimation (QPE):** Estimates eigenvalues of unitary matrices; forms the core engine inside HHL.
4. **Quantum Singular Value Transformation (QSVT):** Modern unified algorithm for matrix SVD (Singular Value Decomposition) and polynomial matrix transformations.
5. **Quantum PCA (qPCA):** Finds top principal components (eigenvectors) of huge covariance matrices exponentially faster for dimensionality reduction.
6. **Quantum Matrix Inversion & Exponentiation:** Computes $A^{-1}$ and $e^{iAt}$ for Ridge Regression and physics simulations.

**4. Applications in Machine Learning (`QAI-4.pdf`):**
- Speeding up **Data Preprocessing** (dimensionality reduction with qPCA).
- **Linear & Ridge Regression** via HHL matrix inversion.
- **Quantum SVM** via fast kernel/linear system solving.
- **Spectral Clustering** via fast eigenvalue extraction.

---

## ⭐ Topic 3 (ASKED 2/3 PAPERS): Quantum Support Vector Machines (QSVM)

> **Exam Questions Covered:**
> - *"Explain in details quantum support vector machines."* (2023 — 6m)
> - *"Identify the key differences between classical SVM and Quantum SVM in terms of their advantages?"* (2024 — 9m)

### 🧠 Understand in 20 Seconds
Sometimes you can't draw a straight line between blue dots and red dots in 2D (like a bullseye circle). Classical SVM lifts the data into higher dimensions using a **Kernel** to slice them apart. **Quantum SVM** maps data into an **exponentially huge $2^n$-dimensional Quantum Hilbert Space** using only $n$ qubits — finding hyperplanes classical computers can't compute!

![QSVM vs Classical SVM Comparison](diagrams/u4_qsvm_comparison.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **Quantum Support Vector Machine (QSVM)** is a quantum-enhanced classification algorithm that finds an optimal separating **hyperplane** by using a quantum processor to map data into a $2^n$-dimensional **Quantum Feature Space** (or solve LS-SVM via HHL).

**2. Draw Diagram:** *(Draw Diagram #5 `QSVM Kernel Pipeline`: `Data x → Feature Map |Φ(x)⟩ → Kernel Matrix K(xᵢ,xⱼ) → Classical SVM Solve` + optionally draw the 2D circle becoming linearly separable!)*

**3. 4 Steps of Kernel-Based QSVM:**
1. **Quantum Feature Map ($U_\Phi(x)$):** Encode each classical vector $x$ into a quantum state $|\Phi(x)\rangle = U_\Phi(x)|0\rangle^{\otimes n}$ using rotation & entangling gates.
2. **Quantum Kernel Matrix Estimation:** Measure the similarity (overlap) between every pair of training points on the QPU:
   $$K(x_i, x_j) = |\langle \Phi(x_i) | \Phi(x_j) \rangle|^2$$
3. **Classical Convex Optimization:** Feed the computed kernel matrix $K$ into a classical SVM solver to find optimal support vectors and decision margin.
4. **Classify Test Points:** Compute kernel overlap with support vectors and predict class (`+1` or `-1`).
*(Note: An alternative HHL-based LS-QSVM solves the SVM linear system in $O(\log(Nd))$ time).*

**4. Key Differences & Advantages: Classical SVM vs QSVM *(Copy this table directly for 2024 Q4a!)*:**

| Feature | Classical SVM | Quantum SVM (QSVM) | QSVM Advantage |
|---------|--------------|--------------------|----------------|
| **Feature Space** | Classical kernels (RBF, Poly) — finite dimensions | **Quantum Feature Map** — **$2^n$-D Hilbert Space** | Exponentially richer feature space with few qubits |
| **Kernel Computation** | Analytical math on CPU | State overlap measured on QPU via entanglement | Captures complex patterns **intractable** to compute classically |
| **Time Complexity** | $O(N^2 d)$ to $O(N^3)$ | **$O(\log(Nd))$** (with HHL LS-SVM) | Huge speedup potential on massive datasets |
| **Optimization** | Convex QP (global optimum) | Still convex (when using Quantum Kernel + Classical QP) | **Avoids Barren Plateaus** unlike QNNs |
| **Noise / Hardware** | Noise-free, mature | Sensitive to NISQ gate noise & $O(N^2)$ pair calls | *(Advantage goes to Classical SVM for small clean data)* |

---

## ⭐ Topic 4 (ASKED 2/3 PAPERS): Quantum Neural Networks (QNN)

> **Exam Questions Covered:**
> - *"Explain Quantum Neural Networks."* (2023 — 6m)
> - *"Discuss quantum neural network in detail with small example."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
In a normal Neural Network, neurons multiply inputs by weights and pass them through activation functions. In a **Quantum Neural Network (QNN)**, qubits replace neurons, **tunable gate rotation angles ($\theta$)** act as weights, and **`CNOT` gates** connect qubits across layers!

![Quantum Neural Network Architecture and Example](diagrams/u4_qnn_architecture.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- A **Quantum Neural Network (QNN)** is a Parameterized Quantum Circuit (PQC) trained via a hybrid quantum-classical loop to learn patterns and perform classification, regression, or generative tasks.

**2. Draw Diagram:** *(Draw Diagram #3 `QNN / VQC Circuit`: `|0⟩ → [Encode S(x)] → [W(θ)] → CNOT → [Measure <Z>]`!)*

**3. 4 Layers / Working Components of a QNN:**
1. **Input Encoding Layer ($S(x)$):** Maps classical inputs $x$ into qubit rotations (Angle Encoding $R_y(x_i)$ or Amplitude Encoding).
2. **Variational Hidden Layers ($W(\theta)$):** Applies layers of **trainable rotation gates** ($R_x(\theta), R_y(\theta), R_z(\theta)$ = weights) and **entangling gates** (`CNOT` = neuron links).
3. **Data Re-Uploading (Non-Linearity):** Repeating `Encode S(x) → Trainable W(θ)` blocks introduces non-linearity (since single quantum gates are linear!) so even a few qubits can learn curved boundaries.
4. **Measurement & Training:** Measure expectation value $\langle Z \rangle \in [-1, +1]$. Classical optimizer (**Adam / SGD**) updates angles $\theta$ to minimize MSE / Cross-Entropy loss using the **Parameter-Shift Rule**.

**4. Classical NN vs QNN Quick Comparison:**
- **Parameters:** Real weight matrices ($W, b$) vs Rotation angles ($\theta$).
- **Non-linearity:** ReLU / Sigmoid vs Measurement probabilities & Data Re-uploading.
- **Training:** Backpropagation vs Hybrid Parameter-Shift Rule.

**5. Small Worked Example *(Must write for Nov 2025!)* — 1-Qubit Circle Classifier:**
- **Goal:** Classify 2D points $x = (x_1, x_2)$ as **Inside Circle** ($r < 0.6 \implies y=1$) or **Outside** ($y=0$).
- **Circuit:** Use 1 qubit and repeat 3 layers of: `Data Rot(x₁, x₂, 0)` $\to$ `Trainable Rot(θ₁, θ₂, θ₃)`.
- **Prediction:** Measure $\langle Z \rangle$:
  - If $\langle Z \rangle > 0$ (e.g., $+0.82$ for `[0.2, 0.3]`) $\implies$ **Class 1 (Inside)**.
  - If $\langle Z \rangle \le 0$ (e.g., $-0.75$ for `[0.8, 0.8]`) $\implies$ **Class 0 (Outside)**.

**6. Key Challenge — Barren Plateaus:** In deep random QNNs with many qubits, gradients can shrink exponentially to zero ($\nabla L \to 0$), stalling training.

---

## ⭐ Topic 5 (ASKED 2/3 PAPERS): Variational Quantum Algorithms (VQA)

> **Exam Questions Covered:**
> - *"Write a short note on: Variational Quantum Algorithms."* (2023 — 6m)
> - *"Write a note on variational quantum algorithms."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
Today's real quantum computers (**NISQ**) make mistakes if a circuit is too long. **Variational Quantum Algorithms (VQAs)** solve this by splitting the job: the quantum chip runs a **VERY SHORT tunable circuit**, and a regular classical laptop acts like a coach telling it how to adjust its knob angles $\theta$ until the score is optimal!

![Variational Quantum Algorithms VQE and QAOA](diagrams/u4_vqa_vqe_qaoa.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **Variational Quantum Algorithms (VQAs)** are **hybrid quantum-classical algorithms** designed for near-term **NISQ** computers. They train a **Parameterized Quantum Circuit (Ansatz $U(\theta)$)** inside a feedback loop with a **classical optimizer** to minimize a cost function $C(\theta)$.

**2. Draw Diagram:** *(Draw Diagram #4 `VQA Loop`: Left Box `QPU: Ansatz U(θ), Measure <H>`, Right Box `CPU: Classical Optimizer, Update θ`, with `Cost` arrow right and `New θ` arrow left!)*

**3. 5 Steps of a VQA:**
1. **Define Cost Function:** Express the problem as a Hamiltonian $\hat{H}$ (or ML loss) whose minimum gives the answer.
2. **Choose Ansatz ($U(\theta)$):** Select a short parameterized circuit with adjustable rotation angles $\theta$.
3. **Run on Quantum Hardware (QPU):** Prepare state $|\psi(\theta)\rangle = U(\theta)|0\rangle^{\otimes n}$ and measure cost $C(\theta) = \langle\psi(\theta)|\hat{H}|\psi(\theta)\rangle$.
4. **Classical Optimization (CPU):** Optimizer (**COBYLA, SPSA, or Adam**) reads $C(\theta)$ and computes better angles $\theta_{\text{new}}$.
5. **Iterate Until Convergence:** Repeat Steps 3–4 until $C(\theta)$ converges to a minimum!

**4. Two Most Famous VQAs *(Always mention both!)*:**
- **VQE (Variational Quantum Eigensolver):** Finds the **lowest (ground-state) energy** of molecules for drug discovery, chemistry ($H_2$, $LiH$), and battery materials.
- **QAOA (Quantum Approximate Optimization Algorithm):** Solves **combinatorial graph problems** like Max-Cut, Traveling Salesperson (TSP), scheduling, and financial portfolio optimization.

**5. Advantages:** Short circuits survive NISQ noise, adaptable to hardware errors, and versatile across chemistry, optimization, and ML.

---

## ⭐ Topic 6 (ASKED 2/3 PAPERS): Quantum Boosting

> **Exam Questions Covered:**
> - *"Explain in detail - Quantum Boosting."* (2023 — 6m)
> - *"Explain quantum boosting with example."* (2024 — 9m)

### 🧠 Understand in 20 Seconds
Suppose you have 3 weak student guesses that are only slightly right. **Boosting (AdaBoost)** trains them one after another: whenever Learner #1 gets a question WRONG, AdaBoost puts a bigger spotlight on that hard question so Learner #2 focuses on fixing it! **Quantum Boosting** keeps those sample spotlights inside quantum amplitudes and uses **Amplitude Estimation + Amplification** to get a **quadratic speedup**.

![Quantum Boosting AdaBoost Workflow](diagrams/u4_quantum_boosting.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **Quantum Boosting (Quantum AdaBoost)** is an ensemble QML technique (Arunachalam et al., 2020) that combines multiple **weak classifiers ($h_t$)** sequentially into a single **strong classifier ($H$)**, using quantum amplitude estimation and amplification to speed up sample re-weighting.

**2. Draw Diagram:** *(Draw Diagram #6 `Quantum AdaBoost Loop`: `Equal D₁ Superpos. → Train Weak hₜ → Amp. Est. Error εₜ → Boost Hard Weights`!)*

**3. 5 Steps of Quantum AdaBoost:**
1. **Equal Initial Weights:** Prepare uniform superposition $|\psi_0\rangle = \frac{1}{\sqrt{N}}\sum |i\rangle$ so all $N$ training samples start with equal weight $D_1(i) = 1/N$.
2. **Train Weak Learner ($h_t$):** Train a simple weak model (e.g., a 1-split decision stump) on the current weighted distribution.
3. **Quantum Error Estimation ($\epsilon_t$):** Use **Quantum Amplitude Estimation** to compute the weighted error $\epsilon_t$ and assign voting power:
   $$\alpha_t = \frac{1}{2}\ln\left(\frac{1-\epsilon_t}{\epsilon_t}\right)$$
4. **Update Weights Coherently (Amplitude Amplification):** Increase the quantum probability amplitudes of **misclassified** samples and decrease amplitudes of correctly classified samples.
5. **Final Strong Classifier:** Repeat for $T$ rounds and take the weighted majority vote:
   $$H(x) = \mathrm{sign}\left(\sum_{t=1}^{T} \alpha_t h_t(x)\right)$$

**4. Easy Example (3 Sequential Decision Stumps):**
- **Start:** 4 training points all have equal weight `[0.25, 0.25, 0.25, 0.25]`.
- **Round 1 ($h_1$):** Vertical split gets 3 right and **Point 3 wrong** ($\epsilon_1 = 0.25 \implies \alpha_1 = 0.55$). Point 3's amplitude/weight jumps to **0.50**!
- **Round 2 ($h_2$):** Focuses heavily on Point 3 and draws a horizontal split fixing it ($\alpha_2 = 0.80$).
- **Round 3 ($h_3$):** Cleans up remaining edge case ($\alpha_3 = 0.65$).
- **Combined Ensemble:** $H(x) = \mathrm{sign}(0.55h_1 + 0.80h_2 + 0.65h_3)$ classifies **all 4 points with 100% accuracy**!

**5. Advantage:** Delivers a **quadratic speedup** in VC-dimension / sample complexity over classical AdaBoost.

---

## ⭐ Topic 7 (ASKED 2/3 PAPERS): Classification in QML

> **Exam Questions Covered:**
> - *"Describe classification in quantum machine learning with examples."* (2023 — 6m)
> - *"Describe quantum machine learning classification with appropriate example."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
Classification = predicting a category (`Spam vs Not Spam` or `Benign vs Malignant`). In QML, we encode input numbers into qubits, pass them through tunable gates to separate the categories in quantum space, and read the measurement (`+1` = Class 1, `-1` = Class 0).

![Classification in Quantum Machine Learning](diagrams/u4_qml_classification.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition:**
- **QML Classification** is a supervised learning task where a quantum algorithm assigns a discrete class label ($0$ or $1$) to input data $x$ by encoding features into quantum states and separating classes using quantum circuits.

**2. Draw Diagram:** *(Draw Diagram #3 `VQC Circuit` OR a 4-box flow: `Input x → Feature Map S(x) → Circuit W(θ) → Measure <Z> (Class 0/1)`!)*

**3. 4 Steps of QML Classification (Variational Quantum Classifier — VQC):**
1. **Data Encoding:** Convert classical features $x$ into a quantum state $|\phi(x)\rangle$ using Angle Encoding ($R_y(x)$) or Amplitude Encoding.
2. **Parameterized Quantum Circuit:** Apply trainable rotations $R_y(\theta), R_z(\theta)$ and `CNOT` entangling gates.
3. **Measurement & Prediction:** Measure Pauli-$Z$ expectation value $\langle Z \rangle \in [-1, +1]$: if $\langle Z \rangle > 0 \implies$ **Class 1**, else **Class 0**.
4. **Classical Optimization:** Compute classification loss (Cross-Entropy) and update $\theta$ until accuracy is maximized.

**4. Main QML Classifier Types:** **VQC / QNN** (variational), **QSVM** (quantum kernel method), and **Q-kNN** (SWAP test distance).

**5. Concrete Example (Medical Tumor Diagnosis):**
- Input tumor features: $x = [\text{Size}=0.8,\ \text{Texture}=0.4]$.
- Encode using $R_y(0.8)$ on $q_0$ and $R_y(0.4)$ on $q_1$, run through trained circuit $W(\theta^*)$, and measure $q_0$.
- Over 1,000 shots, `|0⟩` occurs 800 times and `|1⟩` occurs 200 times $\implies \langle Z \rangle = 0.8 - 0.2 = \mathbf{+0.6 > 0} \implies$ **Predicted Class: 1 (Malignant)**. *(Other classic examples: Iris flower species, MNIST digit `0` vs `1`)*.

---

## ⭐ Topic 8 (ASKED 2025 — 6m): Regression

> **Exam Question Covered:**
> - *"Discuss regression with example."* (2025 — 6m)

### 🧠 Understand in 20 Seconds
Classification picks a category; **Regression** predicts a **continuous number** (like Salary, House Price, or Height from Age). You fit the best line $Y = wX + b$ minimizing the error squares! Quantum computing speeds this up using **HHL** on massive datasets or **Variational circuits** for curves.

![Regression in QML](diagrams/u4_quantum_regression.png)

### 📝 What to Write Word-for-Word in Exam

**1. Definition (From `QAI-4.pdf`):**
- **Regression** is a supervised ML statistical technique that models the relationship between a continuous **dependent variable ($Y$)** and one or more **independent variables ($X$)** to predict numerical outcomes.

**2. Draw Diagram:** *(Draw a clean X–Y scatter plot with dots, a straight best-fit line $Y=wX+b$, and vertical dashed residual lines $\varepsilon_i$ + small 3-box `|0⟩ → Ry(x) → Ry(θ) → [M]` circuit!)*

**3. Key Concepts & Equations (`QAI-4.pdf`):**
- **Simple Linear Regression:** $Y = wX + b + \varepsilon$ (where $b$ = intercept, $w$ = slope, $\varepsilon$ = error).
- **Multiple Linear Regression:** $Y = b + w_1 X_1 + w_2 X_2 + \dots + w_n X_n + \varepsilon$.
- **Residuals & Least Squares:** Residual $= y_i - \hat{y}_i$. Training minimizes **MSE** $= \frac{1}{N}\sum(y_i - \hat{y}_i)^2$.
- **Evaluation Metrics:** MSE, MAE, and **$R^2$ (Coefficient of Determination, $0$ to $1$)**.
- **Types:** Linear, Polynomial, Ridge, Lasso, and Logistic Regression.

**4. Quantum Enhancement in Regression:**
- **HHL Linear Regression:** Solves normal equations $(X^T X)w = X^T y$ in **$O(\log N)$** time on sparse datasets instead of classical $O(Nd^2)$.
- **Variational Quantum Regression:** Uses a parameterized circuit $R_y(x) \to W(\theta)$ whose continuous expectation output $\langle Z \rangle$ predicts $\hat{y}$.

**5. Simple Worked Example (Age vs Height — from `QAI-4.pdf`):**
- Given Age ($X$) and Height ($Y$ in cm): $(2, 85),\ (4, 100),\ (6, 115),\ (8, 130)$.
- Slope $w = \frac{100-85}{4-2} = \mathbf{7.5}$ cm/year; Intercept $b = 85 - 7.5(2) = \mathbf{70}$.
- Fitted model: **$Y = 7.5X + 70$**.
- Prediction for Age $X = 10$: $Y = 7.5(10) + 70 = \mathbf{145\text{ cm}}$.

---

## ⭐ Topic 9 (GAP TOPIC — 0/3 PAPERS): Clustering

> **In Syllabus & `QAI-4.pdf` pages 12–15, not yet asked — read once for safety!**

### 🧠 Understand in 15 Seconds
Suppose you have 5,000 unlabeled customers and want to automatically split them into $K = 3$ groups by shopping similarity (**Unsupervised Learning**). **Quantum K-Means** uses **Amplitude Encoding + the SWAP Test** to measure point-to-centroid distances in $O(\log d)$ instead of $O(d)$!

![Clustering and Quantum K-Means](diagrams/u4_quantum_clustering.png)

### 📝 Copy-Ready Exam Points
1. **Definition:** **Clustering** is an **unsupervised** ML technique that groups unlabeled data points into clusters so points inside the same cluster are similar and points in different clusters are dissimilar.
2. **Core Concepts (`QAI-4.pdf`):** **Cluster ID**, **Distance Metrics** (Euclidean, Manhattan, Cosine), **Centroids**, **K-Means**, **Hierarchical (Agglomerative/Divisive)**, **DBSCAN**, and **Validation** (Silhouette score, Davies–Bouldin index).
3. **Quantum K-Means Steps:** (1) Initialize $K$ centroids classically $\to$ (2) Encode point $|x_i\rangle$ and centroids $|\mu_j\rangle$ $\to$ (3) Compute distance via **SWAP Test** ($O(\log d)$) $\to$ (4) Assign closest cluster ID and update centroids classically until convergence.
4. **Applications:** Market segmentation, medical image segmentation, anomaly detection, social network analysis.

---

## ⚡ Last-Night 2-Minute Unit 4 Revision Card

| Topic | Asked | Plain-English Goal | Key Quantum Subroutine | Example / Key Formula |
|-------|-------|-------------------|------------------------|----------------------|
| **Nearest Neighbour** | **3/3** 🔴 | Find $k$ closest points | **QRAM + SWAP Test + Grover Min** | $u=[0.6,0.8]$ nearest $x_1=[0.8,0.6]$ ($D=0.283$) |
| **Linear Algebra** | 2/3 🟡 | Solve $Ax = b$ fast | **HHL, QFT, QPE, QSVT, qPCA** | HHL solves $Ax=b$ in **$O(\log N)$** |
| **QSVM** | 2/3 🟡 | Max-margin hyperplane | Quantum Feature Map + **Kernel** | $K(x_i,x_j) = \lvert\langle\Phi(x_i)\vert\Phi(x_j)\rangle\rvert^2$ ($2^n$-D!) |
| **QNN** | 2/3 🟡 | Quantum neural net | Angle $S(x)$ + **Ansatz $W(\theta)$** + CNOT | 1-Qubit Data Re-uploading Circle Classifier |
| **VQA** | 2/3 🟡 | Best NISQ framework | **Short QPU $\leftrightarrow$ Classical CPU** | **VQE** (chemistry) & **QAOA** (Max-Cut) |
| **Q-Boosting** | 2/3 🟡 | Strong ensemble (AdaBoost) | Amplitude Estimation + Amplification | $H(x) = \mathrm{sign}(\sum \alpha_t h_t(x))$ |
| **Classification** | 2/3 🟡 | Predict class `0` or `1` | Encode $\to W(\theta) \to \langle Z\rangle$ | Tumor Benign vs Malignant ($\langle Z\rangle=+0.6$) |
| **Regression** | 1/3 🟢 | Predict continuous value | HHL $(X^TX)w=X^Ty$ or VQR | Age vs Height: $Y = 7.5X + 70$ |
| **Clustering** | 0/3 ⚪ | Group unlabeled data | **Quantum K-Means + SWAP Test** | Assign $x_i$ to nearest centroid $\mu_j$ |
