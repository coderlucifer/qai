# 🤖 QAI Unit IV: Quantum Machine Learning — Complete Answers (Subtopic by Subtopic)

> **Subject:** Quantum Artificial Intelligence (417523A) — SPPU B.E. AI & DS (Sem VII)
> **Unit IV Syllabus Sequence:**
> 1. Quantum Algorithms for Linear Algebra
> 2. Regression
> 3. Clustering *(Gap Topic)*
> 4. Nearest Neighbour Search *(Asked in ALL 3 papers!)*
> 5. Classification
> 6. Quantum Boosting
> 7. Quantum Support Vector Machines (QSVM)
> 8. Quantum Neural Networks (QNN)
> 9. Variational Quantum Algorithms (VQA)
>
> **Prerequisite Link:** Check [QAI_Unit4_Prerequisites.md](QAI_Unit4_Prerequisites.md) first for Data Encoding, the SWAP Test, PQC/Ansatz, and Eigenvalue basics!

---

## Subtopic 1: Quantum Algorithms for Linear Algebra

> **Frequency:** 2/3 papers (Nov 2024, Nov 2025) — **HIGH PRIORITY!**

### Q1. "Explain Quantum Algorithms for Linear Algebra." *(Nov 2024 — 9 marks)*
### Q2. "Discuss quantum algorithms for linear algebra." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
Almost ALL of Machine Learning — linear regression, neural networks, PCA, SVMs — boils down to multiplying matrices and solving equations like $A\vec{x} = \vec{b}$. Because quantum mechanics itself IS linear algebra (states are vectors, gates are unitary matrices), quantum computers can solve sparse matrix equations like $A\vec{x} = \vec{b}$ in **$O(\log N)$** time instead of classical **$O(N^3)$** or **$O(N \cdot s)$** time!

![Quantum Algorithms for Linear Algebra and HHL Circuit](diagrams/u4_hhl_linear_algebra.png)

#### 1. Why Linear Algebra is the Backbone of QML (From `QAI-4.pdf` Notes)
- Qubit states are represented as vectors in complex Hilbert space, and quantum gates are unitary matrices.
- Using quantum parallelism and interference, **Quantum Linear Algebra Algorithms** (often called QBLAS — Quantum Basic Linear Algebra Subroutines) manipulate exponentially large $2^n \times 2^n$ matrices using only $n = \log_2 N$ qubits.

#### 2. Key Quantum Algorithms for Linear Algebra

1. **HHL Algorithm (Harrow–Hassidim–Lloyd, 2009) — Solving $A\vec{x} = \vec{b}$:**
   - Finds a quantum state $|x\rangle \propto A^{-1}|b\rangle$ satisfying the linear system $A\vec{x} = \vec{b}$ for a sparse, well-conditioned Hermitian matrix $A$ in **$O(\log(N)\, s^2 \kappa^2 / \epsilon)$** time (exponential speedup over classical conjugate gradient $O(N s \kappa)$ in dimension $N$).
   - **4 Core Steps of HHL:**
     1. **State Preparation:** Encode classical vector $\vec{b}$ into qubit amplitudes $|b\rangle = \sum_j \beta_j |u_j\rangle$ (in eigenbasis of $A$).
     2. **Quantum Phase Estimation (QPE):** Simulate $U = e^{iAt}$ and apply QPE to extract eigenvalues $\lambda_j$ of $A$ onto a "clock" register: $\sum_j \beta_j |\lambda_j\rangle |u_j\rangle$.
     3. **Controlled Rotation ($R_y$ Inversion):** Rotate an ancilla qubit conditioned on $|\lambda_j\rangle$ by angle $2\arcsin(C/\lambda_j)$:
        $$|\lambda_j\rangle|u_j\rangle|0\rangle \longrightarrow |\lambda_j\rangle|u_j\rangle\left(\sqrt{1 - \frac{C^2}{\lambda_j^2}}|0\rangle + \frac{C}{\lambda_j}|1\rangle\right)$$
     4. **Inverse QPE ($\mathrm{QPE}^\dagger$) & Post-Selection:** Uncompute the clock register and measure the ancilla qubit. When ancilla measures **`|1⟩`**, the solution register collapses to:
        $$|x\rangle \propto \sum_j \frac{\beta_j}{\lambda_j}|u_j\rangle = A^{-1}|b\rangle$$
   - *(Crucial Catch: HHL outputs quantum state $|x\rangle$ — NOT classical vector entries! Reading all $N$ entries would destroy the exponential speedup, so we extract scalar properties $\langle x|M|x\rangle$ directly.)*

2. **Quantum Fourier Transform (QFT):**
   - Quantum analogue of the Discrete Fourier Transform (DFT). Maps amplitudes into the frequency basis in **$O(n^2)$** gates instead of classical FFT's $O(N \log N) = O(n 2^n)$ operations. Used for **matrix diagonalization** and inside **QPE & Shor's algorithm**.

3. **Quantum Phase Estimation (QPE):**
   - Given unitary $U$ and eigenstate $|u\rangle$ ($U|u\rangle = e^{2\pi i \phi}|u\rangle$), QPE estimates the eigenvalue phase $\phi$. Crucial for **matrix eigenvalues**, **HHL**, and **quantum chemistry**.

4. **Quantum Singular Value Transformation (QSVT):**
   - Modern unifying framework that applies arbitrary polynomial functions $P(\Sigma)$ directly to the **singular values** of a non-square block-encoded matrix $A = U\Sigma V^\dagger$. Subsumes HHL, Grover search, and Hamiltonian simulation!

5. **Quantum Principal Component Analysis (qPCA):**
   - Computes top eigenvectors and eigenvalues of a huge density matrix $\rho$ exponentially faster ($O(\log N)$ vs $O(N^2)$) for **dimensionality reduction** and **data preprocessing**.

6. **Quantum Matrix Inversion & Exponentiation:**
   - Efficiently simulates $e^{-iAt}$ and approximates $A^{-1}$ for **Ridge Regression**, **Least-Squares QSVM**, and differential equation solvers.

#### 3. Applications in Quantum-Enhanced Machine Learning (`QAI-4.pdf`)
- **Data Preprocessing:** Feature selection, normalization, and dimensionality reduction (qPCA).
- **Solving Linear Equations:** Accelerating Linear Regression, Ridge Regression, and LS-SVM via HHL.
- **Spectral Clustering & Community Detection:** Fast eigenvector finding on large graph Laplacians.
- **Kernel Methods:** Fast inner product / kernel matrix computation in $2^n$-D Hilbert spaces.

---

## Subtopic 2: Regression

> **Frequency:** 1/3 papers (Nov 2025 — new!) — **RISING PRIORITY!**

### Q1. "Discuss regression with example." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
While Classification predicts a discrete category (`Yes/No`, `Cat/Dog`), **Regression** predicts a **continuous numerical value** (like predicting house price, student marks, or a person's height from their age). Quantum computing enhances regression either by using **HHL** to solve the huge matrix equation $(X^T X)w = X^T y$ exponentially faster, or using **Variational Quantum Circuits** to fit non-linear curves!

![Regression in Quantum Machine Learning](diagrams/u4_quantum_regression.png)

#### 1. Core Definition & Key Concepts (From `QAI-4.pdf` Notes)
**Regression** is a supervised machine learning and statistical modeling technique used to determine the relationship between one **dependent variable ($Y$)** (target) and one or more **independent variables ($X$)** (features/predictors), allowing us to predict continuous values.

- **Simple Linear Regression:** $Y = wX + b + \varepsilon$ *(straight line relationship)*
- **Multiple Linear Regression:** $Y = b + w_1 X_1 + w_2 X_2 + \dots + w_d X_d + \varepsilon$
- **Residuals ($\varepsilon_i$):** Difference between actual value $y_i$ and predicted value $\hat{y}_i$: $\varepsilon_i = y_i - \hat{y}_i$.
- **Least Squares Loss (MSE):** Goal of training is to find weights $w$ minimizing Mean Squared Error:
  $$\text{MSE} = \frac{1}{N}\sum_{i=1}^{N} (y_i - \hat{y}_i)^2$$
- **Evaluation Metrics:** MSE, MAE (Mean Absolute Error), and **$R^2$ (Coefficient of Determination)** ranging $0 \to 1$ ($1 =$ perfect fit).
- **Common Types:** Linear, Polynomial, Ridge ($L_2$ regularization), Lasso ($L_1$ regularization), and Logistic Regression (for binary classification).

#### 2. Quantum Regression Approaches (QML Context)

##### Approach A: Quantum Linear Regression (HHL-Based)
In matrix form, optimal least-squares weights satisfy the **Normal Equations**:
$$(X^T X)\vec{w} = X^T \vec{y}$$
1. Encode dataset matrix $X$ and target vector $|y\rangle$ into quantum states.
2. Apply **HHL Algorithm** to invert $(X^T X)$ and prepare the optimal weight state $|w\rangle \propto (X^T X)^{-1} X^T |y\rangle$.
3. Predict $\hat{y}^*$ for a new test point $x^*$ by estimating the inner product $\langle x^* | w \rangle$ via the **SWAP Test**!
- **Advantage:** Time complexity scales logarithmically **$O(\log N)$** in dataset size $N$ (for sparse, low-rank matrices) compared to classical $O(N d^2)$.

##### Approach B: Variational Quantum Regression (NISQ-Friendly)
1. Encode input feature $x$ via angle rotation $R_y(x)$.
2. Pass through parameterized ansatz gates $R_y(\theta), R_z(\theta)$ (with **data re-uploading** for non-linear curves!).
3. Measure expectation value $\langle Z \rangle \in [-1, 1]$ (scaled to target range) as predicted output $\hat{y}$.
4. Classical optimizer minimizes $\text{MSE}(y_{\text{true}}, \hat{y})$ to tune parameters $\theta$.

#### 3. Concrete Worked Example (Age vs Height / Exam Score Prediction)
Suppose we predict **Height $Y$ (cm)** from **Age $X$ (years)** (`QAI-4.pdf` example):
- Data pairs: $(2, 85),\ (4, 100),\ (6, 115),\ (8, 130)$
- Fitting linear model $Y = wX + b$:
  - Slope $w = \frac{\Delta Y}{\Delta X} = \frac{100 - 85}{4 - 2} = \mathbf{7.5}$ cm/year
  - Intercept $b = 85 - 7.5(2) = \mathbf{70}$ cm
  - **Regression Equation:** $\hat{Y} = 7.5X + 70$
- **Prediction:** For Age $X = 10$, predicted Height $= 7.5(10) + 70 = \mathbf{145\text{ cm}}$.

---

## Subtopic 3: Clustering

> *(Syllabus Topic 3 & `QAI-4.pdf` Pages 12–15 — **Gap Topic**: Not yet asked in 2023–2025, prepare for surprise!)*

### Expected / Gap Question: "Explain Clustering in machine learning and describe how Quantum K-Means performs clustering." *(Expected 6–8 marks)*

#### 💡 Simple Intuition
Suppose you walk into a library with 10,000 unlabeled books and want to organize them into **K topic shelves** automatically based on similarity. **Clustering** groups similar data points together **without any labels** (**Unsupervised Learning**). **Quantum K-Means** accelerates the slowest step — measuring distances between thousands of points and centroids in huge dimensions — using **Amplitude Encoding + the SWAP Test**!

![Clustering and Quantum K-Means Workflow](diagrams/u4_quantum_clustering.png)

#### 1. Core Concepts of Clustering (`QAI-4.pdf` Slides 12–15)
- **Clustering:** Unsupervised ML technique that partitions **unlabeled data** into groups (**clusters**) such that **intra-cluster similarity is maximized** and **inter-cluster similarity is minimized**.
- **Cluster ID:** Each point gets a cluster number (ID), summarizing high-dimensional features into one label.
- **Distance Metrics:** Euclidean distance, Manhattan distance, Cosine similarity.
- **Major Classical Algorithms:**
  - **K-Means:** Partitions data into $K$ clusters around **centroids** (cluster means), minimizing within-cluster sum of squares.
  - **Hierarchical (Agglomerative / Divisive):** Builds tree structures (dendrograms); doesn't need $K$ in advance.
  - **DBSCAN:** Density-based clustering finding arbitrary-shaped clusters and detecting noise/outliers.
- **Validation Metrics:** Silhouette Score, Davies–Bouldin Index (internal); Adjusted Rand Index (external).

#### 2. Quantum K-Means Clustering (Hybrid Workflow)
1. **Initialize:** Randomly select $K$ cluster centroids $\mu_1, \dots, \mu_K$.
2. **State Preparation:** Encode normalized data point $x_i$ and centroids $\mu_j$ into $\log_2 d$ qubit states $|x_i\rangle$ and $|\mu_j\rangle$.
3. **Quantum Distance via SWAP Test:** Run the SWAP Test between $|x_i\rangle$ and $|\mu_j\rangle$ to measure state overlap $|\langle x_i | \mu_j \rangle|^2 = 2P(0) - 1$, giving squared Euclidean distance:
   $$D^2(x_i, \mu_j) = \|x_i\|^2 + \|\mu_j\|^2 - 2\|x_i\|\|\mu_j\||\langle x_i | \mu_j \rangle|$$
4. **Assignment & Centroid Update (Classical):** Assign each $x_i$ to its nearest centroid $\mu_j$, recompute cluster centroids $\mu_j = \frac{1}{|C_j|}\sum_{x \in C_j} x$, and repeat until centroids converge.

- **Quantum Advantage:** Distance computation in $d$-dimensional space drops from classical **$O(d)$** to **$O(\log d)$** (plus quadratic speedup across centroids via Grover/Dürr–Høyer minimum search!).
- **Applications:** Market/customer segmentation, medical image segmentation, anomaly detection, social network community discovery.

---

## Subtopic 4: Nearest Neighbour Search

> **Frequency:** 3/3 papers (Nov 2023, Nov 2024, Nov 2025) — **100% MUST PREPARE! Asked EVERY SINGLE YEAR!**

### Q1. "Explain Nearest Neighbour Search in detail." *(Nov 2023 — 6 marks)*
### Q2. "Explain Nearest Neighbour Search in detail." *(Nov 2024 — 9 marks)*
### Q3. "Elaborate the steps for nearest neighbour search with example." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
Imagine a new patient walks into a clinic ($u$), and you want to diagnose them by finding the **$k$ most similar past patients** stored in a database of $M$ records.
- **Classically:** You compute the Euclidean distance from $u$ to EVERY single stored patient $x_1, \dots, x_M$ one by one ($O(M \cdot d)$ time).
- **Quantum Nearest Neighbour Search (Q-kNN):** Loads all $M$ stored vectors into superposition using **QRAM**, computes distances simultaneously via the **SWAP Test**, and uses **Grover's Minimum Search** to pinpoint the closest neighbor in **$O(\sqrt{M} \log d)$** time!

![Quantum Nearest Neighbour Search Pipeline and Worked Example](diagrams/u4_nearest_neighbour.png)

*(Also reference the detailed **Quantum SWAP Test Circuit** diagram below for 9-mark answers!)*

![The Quantum SWAP Test Circuit](diagrams/u4_swap_test.png)

#### 1. Key Quantum Subroutines Used in Q-kNN
1. **Amplitude Encoding & Normalization:** Encodes $d$-dimensional vectors using only $\log_2 d$ qubits.
2. **QRAM (Quantum Random Access Memory):** Loads all $M$ training records in superposition $\frac{1}{\sqrt{M}}\sum_{j=1}^M |j\rangle|x_j\rangle$.
3. **SWAP Test Circuit:** Estimates squared inner product $|\langle x_j | u \rangle|^2 = 2P(0) - 1$ directly from ancilla measurement $P(0)$.
4. **Dürr–Høyer Quantum Minimum Search (Grover variant):** Finds the index $j^*$ minimizing distance $D(x_j, u)$ across $M$ items in $O(\sqrt{M})$ steps instead of classical $O(M)$ scans.

#### 2. Step-by-Step Quantum Nearest Neighbour Algorithm (6 Steps)

- **Step 1 — Data Normalization & Encoding:**
  Normalize classical training vectors $\{x_1, \dots, x_M\}$ and query vector $u$ to unit length ($\|x_j\| = \|u\| = 1$), and encode them as quantum states $|x_j\rangle = \sum_i x_{j,i}|i\rangle$ and $|u\rangle = \sum_i u_i|i\rangle$.

- **Step 2 — Load Training Set in Superposition via QRAM:**
  Use an index register and QRAM to prepare the joint superposition:
  $$|\Psi\rangle = \frac{1}{\sqrt{M}}\sum_{j=1}^{M} |j\rangle |x_j\rangle |u\rangle$$

- **Step 3 — Similarity Estimation via the SWAP Test:**
  Attach an ancilla qubit $|0\rangle$, apply `H` $\to$ `Controlled-SWAP` between $|x_j\rangle$ and $|u\rangle$ $\to$ `H`. Measuring ancilla $|0\rangle$ occurs with probability:
  $$P(0) = \frac{1}{2} + \frac{1}{2}|\langle x_j | u \rangle|^2 \implies |\langle x_j | u \rangle|^2 = 2P(0) - 1$$

- **Step 4 — Map Overlap to Euclidean Distance:**
  Using the identity $\|x_j - u\|^2 = \|x_j\|^2 + \|u\|^2 - 2\langle x_j | u \rangle$:
  $$D^2(x_j, u) = \|x_j\|^2 + \|u\|^2 - 2\|x_j\|\|u\||\langle x_j | u \rangle|$$
  High overlap $P(0) \to 1$ means **small distance** (close neighbor)!

- **Step 5 — Quantum Minimum Search (Find Nearest Neighbor / Top-$k$):**
  Apply Amplitude Estimation + **Dürr–Høyer Quantum Minimum Search** (built on Grover's algorithm) to locate index $j^*$ with the **minimum distance** $D(x_j, u)$ in **$O(\sqrt{M})$** queries (repeat $k$ times excluding found indices for $k$-NN).

- **Step 6 — Classification / Output:**
  Measure index $j^*$ (or top-$k$ indices) and assign query $u$ the **majority class label** among its $k$ nearest neighbors!

#### 3. Complete Worked Numerical Example *(Essential for Nov 2025 & 9-mark answers!)*
Suppose we want to classify query point **$u = [0.6, 0.8]$** against two training records:
- **$x_1 = [0.8, 0.6]$** (Label: **Class A**)
- **$x_2 = [0.0, 1.0]$** (Label: **Class B**)

1. **Encode Normalized States** (note $0.6^2 + 0.8^2 = 0.36 + 0.64 = 1$, already unit vectors!):
   - $|u\rangle = 0.6|0\rangle + 0.8|1\rangle$
   - $|x_1\rangle = 0.8|0\rangle + 0.6|1\rangle$
   - $|x_2\rangle = 0.0|0\rangle + 1.0|1\rangle$

2. **SWAP Test for $x_1$ (Class A):**
   - Inner product: $\langle x_1 | u \rangle = (0.8)(0.6) + (0.6)(0.8) = 0.48 + 0.48 = \mathbf{0.96}$
   - Squared overlap: $|\langle x_1 | u \rangle|^2 = 0.96^2 = 0.9216$
   - Ancilla $P(0) = \frac{1}{2} + \frac{1}{2}(0.9216) = \mathbf{0.9608}$
   - Distance squared: $D^2(u, x_1) = 1 + 1 - 2(0.96) = 0.08 \implies \mathbf{D_1 = \sqrt{0.08} \approx 0.283}$

3. **SWAP Test for $x_2$ (Class B):**
   - Inner product: $\langle x_2 | u \rangle = (0.0)(0.6) + (1.0)(0.8) = \mathbf{0.80}$
   - Squared overlap: $|\langle x_2 | u \rangle|^2 = 0.80^2 = 0.64$
   - Ancilla $P(0) = \frac{1}{2} + \frac{1}{2}(0.64) = \mathbf{0.820}$
   - Distance squared: $D^2(u, x_2) = 1 + 1 - 2(0.80) = 0.40 \implies \mathbf{D_2 = \sqrt{0.40} \approx 0.632}$

4. **Decision:** Since $D_1 = 0.283 < D_2 = 0.632$, **$x_1$ is the Nearest Neighbour ➔ Query $u$ is classified as Class A!**

#### 4. Complexity & Trade-offs

| Metric | Classical k-NN | Quantum k-NN |
|--------|---------------|--------------|
| **Distance Computation** | $O(d)$ per point | **$O(\log d)$** via Amplitude Encoding + SWAP Test |
| **Database Search ($M$ points)** | $O(M)$ linear scan | **$O(\sqrt{M})$** via Grover / Dürr–Høyer Search |
| **Total Query Complexity** | $O(M \cdot d)$ | **$O(\sqrt{M} \cdot \log d)$** (Exponential in $d$, Quadratic in $M$) |
| **Main Challenge** | Slow for huge $M$ and high dimensions $d$ | Requires QRAM hardware + shot overhead to estimate $P(0)$ |

---

## Subtopic 5: Classification

> **Frequency:** 2/3 papers (Nov 2023, Nov 2025) — **HIGH PRIORITY!**

### Q1. "Describe classification in quantum machine learning with examples." *(Nov 2023 — 6 marks)*
### Q2. "Describe quantum machine learning classification with appropriate example." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
**Classification** means sorting data into predefined labels — like deciding whether an email is *Spam vs Not Spam* or a tumor is *Benign vs Malignant*. In Quantum ML, instead of drawing a boundary only in 2D/3D space, we encode data into qubits, process them through quantum gates (**Hilbert space separation**), and measure a qubit: `+1` means Class A, `−1` means Class B!

![Classification in Quantum Machine Learning](diagrams/u4_qml_classification.png)

#### 1. What is QML Classification?
**QML Classification** is a supervised machine learning task where a quantum circuit learns a mapping $f(x; \theta) \to y \in \{0, 1, \dots, C-1\}$ from labeled training pairs $\{(x_i, y_i)\}$, leveraging superposition and entanglement to learn complex, non-linear decision boundaries.

#### 2. General 4-Step QML Classification Workflow (Variational Quantum Classifier — VQC)
1. **Data Encoding / Feature Map $S(x)$:** Map classical feature vector $x$ into a quantum state $|\phi(x)\rangle = U_\Phi(x)|0\rangle^{\otimes n}$ (using Angle or Amplitude encoding).
2. **Parameterized Ansatz $W(\theta)$:** Apply layers of trainable single-qubit rotation gates ($R_y(\theta), R_z(\theta)$) and entangling `CNOT` gates to transform states in $2^n$-D Hilbert space.
3. **Measurement & Label Decoding:** Measure Pauli-$Z$ expectation $\langle Z \rangle \in [-1, +1]$:
   - $\langle Z \rangle > 0 \implies$ predict **Class 1**
   - $\langle Z \rangle \le 0 \implies$ predict **Class 0**
4. **Loss Computation & Classical Update:** Compare predictions vs true labels using Cross-Entropy or MSE loss; a classical optimizer (Adam / COBYLA) updates angles $\theta$ iteratively.

#### 3. Major QML Classification Algorithms
1. **Variational Quantum Classifier (VQC / QNN):** Trains circuit rotation weights $\theta$ directly via gradient descent (NISQ-friendly).
2. **Quantum Support Vector Machine (QSVM):** Computes similarity kernel $K(x_i, x_j) = |\langle\phi(x_i)|\phi(x_j)\rangle|^2$ on QPU and finds max-margin hyperplane classically.
3. **Quantum $k$-Nearest Neighbours (Q-kNN):** Classifies by majority vote of nearest neighbors using SWAP Test + Grover Min-Search.

#### 4. Concrete Example: Medical Diagnosis (Benign vs Malignant Tumor)
Suppose we classify a tumor using 2 normalized features: $x = [\text{Tumor Size } x_0, \text{Texture } x_1] = [0.8, 0.4]$, where `y = 0` (Benign) and `y = 1` (Malignant):
1. **Encode Features:** Apply $R_y(0.8)$ on $q_0$ and $R_y(0.4)$ on $q_1$: $|\phi(x)\rangle = R_y(0.8)|0\rangle \otimes R_y(0.4)|0\rangle$.
2. **Apply Trained Ansatz:** Pass $|\phi(x)\rangle$ through learned rotations $R_y(\theta_1), R_y(\theta_2)$ + `CNOT` gate (with parameters $\theta^*$ already trained on historical patients).
3. **Measure $q_0$:** Suppose over 1,000 shots, `|0⟩` appears 800 times ($+1$) and `|1⟩` appears 200 times ($-1$). Expectation value $\langle Z_0 \rangle = 0.8 - 0.2 = \mathbf{+0.60 > 0}$.
4. **Prediction:** Since $\langle Z_0 \rangle > 0$, classify the tumor as **Class 1 (Malignant)**! *(Another classic example: Iris flower species classification or MNIST `0` vs `1` digit classification).*

---

## Subtopic 6: Quantum Boosting

> **Frequency:** 2/3 papers (Nov 2023, Nov 2024) — **HIGH PRIORITY!**

### Q1. "Explain in detail - Quantum Boosting." *(Nov 2023 — 6 marks)*
### Q2. "Explain quantum boosting with example." *(Nov 2024 — 9 marks)*

#### 💡 Simple Intuition
One simple rule (like "if it rains, bring an umbrella") is a **Weak Learner** — only slightly better than random guessing. **Boosting (AdaBoost)** combines dozens of weak learners sequentially into one super-accurate **Strong Classifier** by forcing each new learner to focus harder on the training samples the previous learners **got wrong**! **Quantum Boosting** stores sample weights as quantum **amplitudes** and uses **Amplitude Estimation + Amplification** to evaluate learners and boost hard samples quadratically faster!

![Quantum Boosting AdaBoost Workflow](diagrams/u4_quantum_boosting.png)

#### 1. Classical AdaBoost Foundation (Review)
Given $N$ labeled samples $\{(x_i, y_i)\}$ with $y_i \in \{-1, +1\}$:
- Start with uniform sample weights $D_1(i) = \frac{1}{N}$.
- Over $t = 1, \dots, T$ rounds:
  1. Train weak classifier $h_t$ using weights $D_t$.
  2. Compute weighted error $\epsilon_t = \sum_{h_t(x_i) \neq y_i} D_t(i)$.
  3. Compute classifier weight (voting power): $\alpha_t = \frac{1}{2}\ln\left(\frac{1-\epsilon_t}{\epsilon_t}\right)$.
  4. **Increase weights** of misclassified samples and **decrease** correctly classified weights:
     $$D_{t+1}(i) = \frac{D_t(i) \exp\big(-\alpha_t y_i h_t(x_i)\big)}{Z_t}$$
- **Final Strong Classifier:** $H(x) = \mathrm{sign}\left(\sum_{t=1}^{T} \alpha_t h_t(x)\right)$.

#### 2. How Quantum Boosting Works (Arunachalam & Maity, 2020)
Quantum Boosting accelerates AdaBoost by holding the sample probability distribution $D_t$ inside a **quantum superposition** $|\psi_t\rangle = \sum_{i=1}^N \sqrt{D_t(i)}|i\rangle|x_i\rangle|y_i\rangle$:

1. **Uniform Quantum Weight Initialization:**
   Apply $H^{\otimes n}$ (or QRAM) to prepare equal superposition of all $N$ training indices with amplitudes $\frac{1}{\sqrt{N}}$.
2. **Train Weak Learner ($h_t$):**
   Draw quantum/classical samples according to distribution $|\psi_t\rangle$ to produce a weak hypothesis $h_t$.
3. **Quantum Error Estimation ($\epsilon_t$) via Amplitude Estimation:**
   Instead of iterating classically over all $N$ samples to compute error $\epsilon_t$, run a quantum oracle marking misclassified indices (`h_t(x_i) != y_i`) and apply **Quantum Amplitude Estimation** to estimate $\epsilon_t$ quadratically faster!
4. **Coherent Weight Update via Amplitude Amplification:**
   Update sample weights using controlled rotations + **Amplitude Amplification** (boosting amplitudes of misclassified states while attenuating easy states) to prepare the next round's state $|\psi_{t+1}\rangle$ without scanning the entire dataset $N$ classically.
5. **Combine into Strong Classifier:**
   After $T$ rounds, output the weighted majority vote $H(x) = \mathrm{sign}\left(\sum_{t=1}^T \alpha_t h_t(x)\right)$.

#### 3. Concrete Worked Example (Sequential Weak Decision Stumps)
Imagine classifying 4 points into `+` vs `−`:
- **Initial Weights:** $D_1 = [0.25, 0.25, 0.25, 0.25]$ (all equal).
- **Round 1 ($h_1$):** A simple vertical split gets 3 points right and **Point 3 wrong**.
  - Error $\epsilon_1 = 0.25$.
  - Classifier weight: $\alpha_1 = \frac{1}{2}\ln\left(\frac{0.75}{0.25}\right) = \frac{1}{2}\ln(3) \approx \mathbf{0.55}$.
  - **Weight Update:** Point 3's quantum amplitude / weight is amplified to **0.50**, while easy points drop to **~0.167** each!
- **Round 2 ($h_2$):** Because Point 3 now carries 50% of total weight, weak learner $h_2$ draws Point 3 much more often and draws a horizontal split that gets Point 3 right (say $\epsilon_2 = 0.167 \implies \alpha_2 \approx \mathbf{0.80}$).
- **Round 3 ($h_3$):** Focuses on any tiny remaining edge error ($\alpha_3 \approx 0.65$).
- **Final Prediction:** $H(x) = \mathrm{sign}(0.55\,h_1(x) + 0.80\,h_2(x) + 0.65\,h_3(x))$ achieves **100% accuracy** even though each single stump failed alone!

#### 4. Speedup & Applications
- **Speedup:** Achieves a **quadratic speedup** over classical AdaBoost with respect to the **VC-dimension** ($d_{\text{VC}}$) and weak-learner bias $\gamma$ (from $O(d_{\text{VC}} / \gamma^2)$ down to $\tilde{O}(\sqrt{d_{\text{VC}}} / \gamma)$ in quantum boosting frameworks!).
- **Applications:** Fraud detection, medical diagnosis ensembles, high-dimensional tabular classification, NISQ hybrid ensemble optimizers.

---

## Subtopic 7: Quantum Support Vector Machines (QSVM)

> **Frequency:** 2/3 papers (Nov 2023, Nov 2024) — **HIGH PRIORITY!**

### Q1. "Explain in details quantum support vector machines." *(Nov 2023 — 6 marks)*
### Q2. "Identify the key differences between classical SVM and Quantum SVM in terms of their advantages?" *(Nov 2024 — 9 marks)*

#### 💡 Simple Intuition
Suppose blue points form an outer ring around inner red triangles in 2D — **no straight line can separate them!** A classical **SVM** uses a *Kernel Trick* (like RBF) to lift points into higher dimensions until a flat plane CAN slice between them. A **Quantum SVM (QSVM)** goes much further: it encodes points into quantum states inside an **exponentially huge $2^n$-dimensional Quantum Hilbert Space**, revealing complex separating hyperplanes impossible for classical kernels to compute efficiently!

![Quantum Support Vector Machine and Classical Comparison](diagrams/u4_qsvm_comparison.png)

#### 1. How Quantum Support Vector Machines (QSVM) Work
There are **two main formulations** of QSVM in Quantum ML:

##### Formulation 1: Quantum Kernel Estimation (NISQ / Feature-Map QSVM — Havlíček et al., 2019)
1. **Quantum Feature Map $U_\Phi(x)$:** Encodes classical input vector $x \in \mathbb{R}^d$ into an $n$-qubit quantum state inside a $2^n$-dimensional Hilbert space:
   $$|\Phi(x)\rangle = U_\Phi(x)|0\rangle^{\otimes n}$$
   *(Uses entangling gates like $ZZ$-feature maps so features interact non-linearly!)*
2. **Quantum Kernel Matrix Estimation ($K$):** Evaluates the similarity between every pair of data points $(x_i, x_j)$ on the QPU by measuring state overlap (either via SWAP Test or applying $U_\Phi^\dagger(x_j)U_\Phi(x_i)|0\rangle^{\otimes n}$ and measuring probability of $|0\dots 0\rangle$):
   $$K(x_i, x_j) = |\langle \Phi(x_i) | \Phi(x_j) \rangle|^2$$
3. **Classical Convex Optimization:** Pass the quantum-computed kernel matrix $K$ to a classical SVM quadratic programming solver to find support vectors $\alpha_i$ maximizing the margin.
4. **Prediction for New Point $x^*$:**
   $$y^* = \mathrm{sign}\left(\sum_{i \in \text{SV}} \alpha_i y_i K(x_i, x^*) + b\right)$$

##### Formulation 2: HHL-Based Least-Squares QSVM (Rebentrost et al., 2014)
- Formulates the least-squares SVM optimization as a single linear equation system:
  $$\begin{pmatrix} 0 & \vec{1}^T \\ \vec{1} & K + \gamma^{-1}I \end{pmatrix} \begin{pmatrix} b \\ \vec{\alpha} \end{pmatrix} = \begin{pmatrix} 0 \\ \vec{y} \end{pmatrix}$$
- Solves it via **HHL + QPCA** in **$O(\log(Nd))$** time — an exponential speedup in both training samples $N$ and feature dimension $d$ (assuming QRAM & sparse/low-rank conditions)!

#### 2. Key Differences: Classical SVM vs Quantum SVM *(Directly answers Nov 2024 9-mark question!)*

| Dimension | Classical SVM | Quantum SVM (QSVM) | Advantage Comparison |
|-----------|---------------|--------------------|----------------------|
| **Feature Space Dimension** | Explicit or implicit via standard kernels (Linear, Poly, RBF) | Implicitly maps data into **$2^n$-dimensional Quantum Hilbert Space** | **QSVM advantage:** Exponentially richer space using only $n$ qubits |
| **Kernel Computation** | Computed analytically on CPU ($K(x,y) = e^{-\gamma\lVert x-y\rVert^2}$) | Estimated via quantum state overlap ($\lvert\langle\Phi(x_i)\vert\Phi(x_j)\rangle\rvert^2$) | **QSVM advantage:** Can generate entangled kernels **classically intractable** to compute |
| **Training Time Complexity** | $O(N^2 d)$ to $O(N^3)$ (slow for massive $N$ or $d$) | **$O(\log(Nd))$** (HHL LS-SVM) or $O(N^2)$ shots for QKE | **QSVM advantage** in high-$d$ / HHL regime; Classical faster for small clean datasets |
| **Expressive Power on Complex Data** | Can underfit complex structured / discrete-log patterns | Provable **quantum advantage** on classically hard correlations | **QSVM** finds hidden patterns standard RBF kernels miss |
| **Optimization Convexity** | Strictly convex (global optimum guaranteed) | Also convex when using Quantum Kernel + Classical QP! | **Both** avoid Barren Plateaus (unlike QNNs!) |
| **Hardware & Noise** | Deterministic, noise-free on standard laptops | Subject to **NISQ noise**, shot noise, & data-loading bottleneck | **Classical SVM** wins on small-to-medium clean tabular problems today |

#### 3. Summary of QSVM Advantages
1. **Access to Classically Intractable Feature Spaces:** Entangling feature maps (e.g., `ZZFeatureMap`) capture high-order feature correlations unachievable by classical kernels.
2. **Exponential Speedup Potential (LS-QSVM):** Reduces $O(N^3)$ training to $O(\log(Nd))$ via HHL under QRAM assumptions.
3. **Avoids Barren Plateaus:** Unlike QNNs, QSVM training remains a convex optimization problem guaranteed to reach the global optimum for the chosen quantum kernel.
4. **Natural Support for Quantum Data:** Can classify quantum states directly without first measuring them classically.

---

## Subtopic 8: Quantum Neural Networks (QNN)

> **Frequency:** 2/3 papers (Nov 2023, Nov 2025) — **HIGH PRIORITY!**

### Q1. "Explain Quantum Neural Networks." *(Nov 2023 — 6 marks)*
### Q2. "Discuss quantum neural network in detail with small example." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
In a **Classical Neural Network**, numbers flow through neurons that multiply inputs by trainable weights ($Wx + b$) and apply non-linear activation functions (like ReLU). A **Quantum Neural Network (QNN)** replaces classical neurons with **qubits**, weights with **trainable gate rotation angles ($\theta$)**, and layer connections with **CNOT entangling gates**!

![Quantum Neural Networks Architecture and Example](diagrams/u4_qnn_architecture.png)

#### 1. Architecture of a Quantum Neural Network
A standard QNN (also realized as a **Parameterized Quantum Circuit / PQC**) consists of **4 core stages**:

1. **Input Layer (Data Encoding / Feature Map $S(x)$):**
   Converts classical input vector $x$ into a quantum state $|\phi(x)\rangle = S(x)|0\rangle^{\otimes n}$ (typically using **Angle Encoding** $R_y(x_i)$ or Amplitude Encoding).
2. **Hidden Quantum Layers (Variational Ansatz $W(\theta)$):**
   Stacked $L$ layers combining:
   - **Trainable Single-Qubit Rotations** $R_x(\theta_i), R_y(\theta_i), R_z(\theta_i)$ (analogous to neural network weights!).
   - **Entangling Gates** (`CNOT` or `CZ` ladder) linking qubits together (analogous to weighted connections across neurons!).
3. **Data Re-Uploading (For Non-Linearity):**
   Because quantum gates are strictly linear unitary operations, repeating `Encode S(x) → Trainable W(θ)` layers allows a QNN to construct complex Fourier series — acting as a **Universal Function Approximator** even on 1–4 qubits!
4. **Output / Readout Layer & Hybrid Training:**
   Measure Pauli-$Z$ expectation value $\langle Z \rangle \in [-1, +1]$ as network output $\hat{y}$. A classical optimizer (**Adam / SGD**) updates angles $\theta$ via the **Parameter-Shift Rule**:
   $$\frac{\partial L}{\partial \theta} = \frac{1}{2}\left[L\left(\theta + \frac{\pi}{2}\right) - L\left(\theta - \frac{\pi}{2}\right)\right]$$

#### 2. Classical Neural Network vs Quantum Neural Network

| Feature | Classical Neural Network (CNN/MLP) | Quantum Neural Network (QNN) |
|---------|-----------------------------------|-----------------------------|
| **Basic Unit** | Neuron (scalar value) | Qubit (complex state vector) |
| **Parameters (Weights)** | Real weight matrices $W$ & biases $b$ | Gate rotation angles $\theta \in [0, 2\pi)$ |
| **Inter-Layer Mixing** | Matrix multiplication $W \cdot x$ | Entangling gates (`CNOT`, `CZ`) + unitaries |
| **Non-Linearity Source** | Explicit functions (ReLU, Sigmoid, Tanh) | Quantum measurement probabilities & **Data Re-uploading** |
| **Feature Space** | Fixed layer width $h$ | Exponential $2^n$-D Hilbert space |
| **Gradient Method** | Backpropagation (Chain rule) | **Parameter-Shift Rule** (finite circuit shifts) |

#### 3. Small Worked Example: 1-Qubit Non-Linear Circle Classifier *(Answers Nov 2025!)*
Suppose we want to classify 2D points $x = (x_1, x_2)$ as **Inside a Circle ($r < 0.6 \implies y = 1$)** or **Outside ($y = 0$)** — a non-linear boundary!
1. **Circuit Setup ($1$ Qubit, $L = 3$ Data Re-Uploading Layers):**
   In each layer $l \in \{1, 2, 3\}$, apply two gates sequentially on qubit $|0\rangle$:
   $$U(x, \theta) = \prod_{l=1}^{3} \mathrm{Rot}(\theta_{l,1}, \theta_{l,2}, \theta_{l,3})\,\mathrm{Rot}(x_1, x_2, 0)$$
2. **Forward Pass (Example Point $x = [0.2, 0.3]$):**
   - Point distance $r = \sqrt{0.2^2 + 0.3^2} = 0.36 < 0.6$ (True label: Inside = `1`).
   - Initial random weights $\theta$ yield $\langle Z \rangle = -0.15 \implies$ wrong prediction!
3. **Training via Classical Optimizer:**
   - Loss $= (1 - \hat{y})^2$. Compute gradients via parameter-shift rule and update the 9 parameters $\theta_{1..3}$.
4. **After ~50 Epochs:**
   - For $x = [0.2, 0.3]$, the circuit outputs $\langle Z \rangle = \mathbf{+0.82 > 0} \implies$ **Inside (Class 1)**.
   - For $x = [0.8, 0.8]$, it outputs $\langle Z \rangle = \mathbf{-0.75 < 0} \implies$ **Outside (Class 0)**.
   - Even a **single qubit** successfully learns a curved circular boundary!

#### 4. Advantages & Key Challenge
- **Advantages:** High expressivity with fewer parameters, native handling of quantum states, NISQ compatibility.
- **Challenge — Barren Plateaus:** For deep/random QNNs with many qubits, the cost landscape becomes exponentially flat ($\text{Var}(\partial_\theta L) \propto 2^{-n}$), stalling gradient-based training. Mitigated via shallow hardware-efficient ansatzes and layerwise training.

---

## Subtopic 9: Variational Quantum Algorithms (VQA)

> **Frequency:** 2/3 papers (Nov 2023, Nov 2025) — **HIGH PRIORITY!**

### Q1. "Write a short note on: Variational Quantum Algorithms." *(Nov 2023 — 6 marks)*
### Q2. "Write a note on variational quantum algorithms." *(Nov 2025 — 6 marks)*

#### 💡 Simple Intuition
True fault-tolerant quantum computers (needed for Shor's algorithm) need millions of qubits. Today's **NISQ** quantum computers only have 50–1,000 noisy qubits that break if circuits get too deep. **Variational Quantum Algorithms (VQAs)** solve this by **teamwork**: the quantum computer only runs a **short, tunable circuit ($U(\theta)$)** to evaluate a guess, while a **classical laptop optimizer** tweaks the knob angles $\theta$ step by step until the answer is optimal — exactly like tuning radio knobs until static disappears!

![Variational Quantum Algorithms Architecture VQE and QAOA](diagrams/u4_vqa_vqe_qaoa.png)

*(Also see the detailed Parameterized Circuit & Gradient Loop diagram in [QAI_Unit4_Prerequisites.md](QAI_Unit4_Prerequisites.md) §4!)*

#### 1. Definition
**Variational Quantum Algorithms (VQAs)** are a class of **hybrid quantum-classical algorithms** that train a **Parameterized Quantum Circuit (Ansatz $U(\vec{\theta})$)** inside an iterative feedback loop with a **classical optimizer** to minimize a problem-specific **cost function $C(\vec{\theta})$**. VQAs are the **leading strategy for near-term NISQ devices**.

#### 2. Step-by-Step Working of Any VQA (5 Stages)
1. **Cost Function / Hamiltonian Mapping:**
   Encode the problem into an observable Hamiltonian $\hat{H}$ whose minimum eigenvalue (or ground state) corresponds to the optimal solution:
   $$C(\vec{\theta}) = \langle \psi(\vec{\theta}) | \hat{H} | \psi(\vec{\theta}) \rangle$$
2. **Ansatz Selection ($U(\vec{\theta})$):**
   Choose a short-depth parameterized circuit template made of rotation gates ($R_x, R_y, R_z$) and entangling gates (`CNOT`) controlled by parameter vector $\vec{\theta} = (\theta_1, \dots, \theta_k)$.
3. **Quantum Evaluation (QPU):**
   Prepare trial state $|\psi(\vec{\theta})\rangle = U(\vec{\theta})|0\rangle^{\otimes n}$, run measurements over multiple shots, and compute expectation energy $C(\vec{\theta})$.
4. **Classical Optimization (CPU):**
   Send scalar $C(\vec{\theta})$ to a classical optimizer:
   - **Gradient-free (Noise-robust):** COBYLA, Nelder–Mead, SPSA
   - **Gradient-based:** Gradient Descent, Adam (using Parameter-Shift Rule)
   Optimizer proposes updated parameters $\vec{\theta}_{\text{new}}$.
5. **Iterate Until Convergence:**
   Repeat Steps 3–4 until $C(\vec{\theta})$ stops decreasing; output $\vec{\theta}^*$ and final quantum state $|\psi(\vec{\theta}^*)\rangle$.

#### 3. Two Most Famous VQAs (Must Mention in Exam!)

| Algorithm | Full Name | Core Purpose | Ansatz Structure | Key Applications |
|-----------|-----------|--------------|------------------|------------------|
| **VQE** | **Variational Quantum Eigensolver** | Find **ground-state (minimum) energy** $E_0 \le \langle\psi(\theta)\vert\hat{H}\vert\psi(\theta)\rangle$ of a molecule | UCCSD or Hardware-Efficient Ansatz | Quantum Chemistry ($H_2$, $LiH$), Drug Discovery, Catalysts, Battery Materials |
| **QAOA** | **Quantum Approximate Optimization Algorithm** | Solve **NP-hard combinatorial optimization** problems | Alternating $p$ layers of Cost unitary $e^{-i\gamma H_C}$ & Mixer $e^{-i\beta H_M}$ | Graph **Max-Cut**, Traveling Salesperson (TSP), Vehicle Routing, Finance Portfolio Optimization |

*(Note: **VQC / QNN** for classification & regression are also specialized VQAs where $\hat{H}$ is replaced by ML loss like MSE / Cross-Entropy!)*

#### 4. Advantages & Limitations of VQAs

| Advantages (Why VQAs Dominate NISQ) | Limitations / Challenges |
|--------------------------------------|--------------------------|
| **Short Circuit Depth:** Resilient to gate errors and decoherence | **Barren Plateaus:** Gradients vanish exponentially in large random ansatzes |
| **Noise Adaptability:** Classical optimizer absorbs systematic calibration drifts | **Shot Noise & Runtime:** Requires thousands of measurements per optimizer step |
| **Flexibility:** One hybrid pattern solves Chemistry (VQE), Optimization (QAOA), and AI (QNN) | **No Guaranteed Exponential Speedup:** Heuristic performance on general NP-hard tasks |

---

## 📊 Unit IV Master Comparison Cheat Sheet (Quick Revision)

| Algorithm | Problem Solved | Key Quantum Mechanism | Classical vs Quantum Complexity | Papers Asked |
|-----------|---------------|----------------------|---------------------------------|--------------|
| **HHL (Linear Alg.)** | Solve linear system $A\vec{x} = \vec{b}$ | QPE ($e^{iAt}$) + $1/\lambda$ Rotation + $\mathrm{QPE}^\dagger$ | $O(N s \kappa) \to \mathbf{O(\log N\, s^2\kappa^2)}$ | 2024, 2025 |
| **Regression** | Predict continuous value $y$ | HHL on $(X^T X)w=X^T y$ OR Variational Circuit | $O(N d^2) \to O(\log N)$ (HHL sparse) | 2025 |
| **Clustering** | Group unlabeled data into $K$ clusters | Amplitude Encoding + **SWAP Test** distance | $O(d) \to O(\log d)$ distance calc | Gap Topic |
| **Nearest Neighbour** | Find closest training point ($k$-NN) | **QRAM** + **SWAP Test** + **Grover Min-Search** | $O(M d) \to \mathbf{O(\sqrt{M}\log d)}$ | **2023, 2024, 2025** |
| **Classification (VQC)** | Predict discrete class label | Feature Map $S(x)$ + Ansatz $W(\theta)$ + $\langle Z\rangle$ | Poly/Kernel-dependent | 2023, 2025 |
| **Quantum Boosting** | Ensemble weak learners (AdaBoost) | Amplitude Estimation ($\epsilon_t$) + Amplitude Amp. | Quad. speedup in VC-dim $\sqrt{d_{\text{VC}}}$ | 2023, 2024 |
| **QSVM** | Max-margin hyperplane classification | $2^n$-D Kernel $K=\lvert\langle\Phi(x_i)\vert\Phi(x_j)\rangle\rvert^2$ or HHL | $O(N^3) \to O(\log Nd)$ (HHL) | 2023, 2024 |
| **QNN** | Deep / non-linear learning | Angle Encoding + $R_y(\theta)$/CNOT + Re-uploading | Heuristic / Expressivity advantage | 2023, 2025 |
| **VQA (VQE / QAOA)** | Ground energy / Combinatorial Opt. | Trial Ansatz $U(\theta)$ $\leftrightarrow$ Classical CPU Optimizer | NISQ heuristic ($E_0$ / Max-Cut) | 2023, 2025 |

---

## ✅ Complete Unit IV Coverage Check

| # | Subtopic & Question | Paper & Marks | Diagram Included | Covered |
|---|--------------------|--------------|------------------|---------|
| 1 | Quantum Algorithms for Linear Algebra | Nov 2024 (9m), Nov 2025 (6m) | `u4_hhl_linear_algebra.png` | ✅ |
| 2 | Regression with example | Nov 2025 (6m) | `u4_quantum_regression.png` | ✅ |
| 3 | Clustering & Quantum K-Means | Gap Topic (Syllabus + PPT) | `u4_quantum_clustering.png` | ✅ |
| 4 | Nearest Neighbour Search (detailed + example) | **Nov 2023 (6m), 2024 (9m), 2025 (6m)** | `u4_nearest_neighbour.png` + `u4_swap_test.png` | ✅ |
| 5 | Classification in QML with example | Nov 2023 (6m), Nov 2025 (6m) | `u4_qml_classification.png` | ✅ |
| 6 | Quantum Boosting (+ with example) | Nov 2023 (6m), Nov 2024 (9m) | `u4_quantum_boosting.png` | ✅ |
| 7 | Quantum SVM + Classical vs Quantum advantages | Nov 2023 (6m), Nov 2024 (9m) | `u4_qsvm_comparison.png` | ✅ |
| 8 | Quantum Neural Networks (+ small example) | Nov 2023 (6m), Nov 2025 (6m) | `u4_qnn_architecture.png` | ✅ |
| 9 | Variational Quantum Algorithms (short note) | Nov 2023 (6m), Nov 2025 (6m) | `u4_vqa_vqe_qaoa.png` + `u4_pqc_hybrid_loop.png` | ✅ |
