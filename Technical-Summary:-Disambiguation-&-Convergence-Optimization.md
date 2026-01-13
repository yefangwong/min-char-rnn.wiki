### 

**Core Insights from the "Salmon-Sashimi" Experiment (Jan 2026)**

#### **1. Information Accessibility vs. Theoretical Sufficiency**

* **The "Fish" Ambiguity:** While a `SEQ_LENGTH` of **4** is theoretically sufficient to distinguish "Salmon" (鮭魚) from "Sashimi" (生魚片), it results in **Gradient Attenuation**.
* **Discovery:** Without structural optimization, the model requires over **82,000 iterations** to resolve this ambiguity. This highlights that theoretical data sufficiency does not guarantee optimization efficiency.

#### **2. Efficiency Leap: Identity Matrix & Context Expansion**

* **Optimization:** Combining **Identity Matrix Initialization** () with an expanded context window (`SEQ_LENGTH = 5`).
* **Performance:** Training iterations were slashed from 82k to **20,000**—achieving a **4x speedup**.
* **Mechanism:** Identity initialization provides a "Semantic Highway" that prevents state distortion, while the extra character window strengthens the gradient signal, making long-range dependencies more **learnable**.

#### **3. Stability via Gradient Clipping**

* **Observation:** Successful convergence was observed even with a high `Smooth Loss` (~2.8) and frequent gradient explosions.
* **Conclusion:** **Gradient Clipping** acts as the crucial stabilizer in IRNN-style architectures. In character-level generation, **Argmax Decision Accuracy** (functional correctness) can be achieved well before full probability distribution convergence (low loss).

---

**Engineering Verdict:** Optimal RNN performance is a balance of **receptive field width** and **structural memory stability**, rather than mere iteration count.
