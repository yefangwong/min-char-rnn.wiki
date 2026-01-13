# 🍱 SimpleRNN: Semantic Disambiguation & Optimization
Welcome to the min-char-rnn research wiki. This project is a deep-dive into the behavior of Vanilla Recurrent Neural Networks (RNNs) when processing complex Chinese sequences.

# 🎯 Project Mission
This repository implements a Character-level RNN from scratch in Java to investigate how simple neural architectures handle semantic ambiguity and long-range dependencies.

Our benchmark case is the Chinese sequence: 鮭魚生魚片 (Salmon Sashimi).

***

# 🧩 The Core Challenge: Semantic Ambiguity
The primary obstacle in this dataset is the recurring character 「魚」 (Fish). Depending on its position, it leads to entirely different semantic outcomes:
* Context A: 鮭 → 魚 → (Should transition to 生)
* Context B: 生 → 魚 → (Should transition to 片)

If the model fails to differentiate these two "hidden states," it enters a Semantic Collapse, often resulting in infinite loops like 生魚生魚....


***
# 🚀 Technical Breakthroughs
We have documented our journey from "Model Failure" to "4x Optimization" across two key research papers in this Wiki:

1️⃣ [Disambiguation & Convergence Efficiency](https://github.com/yefangwong/min-char-rnn/wiki/Technical-Summary:-Disambiguation-&-Convergence-Optimization)
* Optimization: Combined SEQ_LENGTH = 5 with Identity Matrix Initialization.
* Impact: Reduced training time from 82,000 to 20,000 iterations (a 400% speedup).
* Key Finding: Why theoretical data sufficiency is not enough, and how "Gradient Accessibility" determines learning speed.

2️⃣ [Semantic Stability & Path Analysis](https://github.com/yefangwong/min-char-rnn/wiki/Analysis-Memo:-Semantic-Stability-&-Training-Trajectories)
* Diagnosis: Identified hidden logic flaws in the sliding window training path.
* Impact: Proved that Semantic Path Integrity is more critical than model depth for resolving complex Chinese compounds.

***

# 🛠️ Recommended Configuration
For optimal results on this specific dataset, we recommend the following hyperparameters:
<img width="668" height="198" alt="image" src="https://github.com/user-attachments/assets/7d0429d0-f6a2-4c71-8edb-414893acdf4c" />

