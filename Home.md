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

1️⃣ ([Disambiguation & Convergence Efficiency](https://www.google.com/search?q=https://github.com/yefangwong/min-char-rnn/wiki/RNN-%E8%AA%9E%E7%BE%A9%E6%AD%A7%E7%BE%A9%E8%88%87%E6%94%B6%E6%96%82%E6%95%88%E7%8E%87%E5%84%AA%E5%8C%96))
* Optimization: Combined SEQ_LENGTH = 5 with Identity Matrix Initialization.
* Impact: Reduced training time from 82,000 to 20,000 iterations (a 400% speedup).
* Key Finding: Why theoretical data sufficiency is not enough, and how "Gradient Accessibility" determines learning speed.

2️⃣ ([Semantic Stability & Path Analysis](https://www.google.com/search?q=https://github.com/yefangwong/min-char-rnn/wiki/SimpleRNN-%E5%9C%A8%E4%B8%AD%E6%96%87%E8%A4%87%E5%90%88%E8%A9%9E%E8%AA%9E%E7%BE%A9%E5%88%87%E5%88%86%E4%B8%AD%E7%9A%84%E8%AA%9E%E7%BE%A9%E7%A9%A9%E5%AE%9A%E6%80%A7%E8%88%87%E8%A8%93%E7%B7%B4%E8%B7%AF%E5%BE%91%E5%88%86%E6%9E%90-%EF%BC%88%E4%BB%A5%E3%80%8C%E9%AE%AD%E9%AD%9A%E7%94%9F%E9%AD%9A%E7%89%87%E3%80%8D%E7%82%BA%E4%BE%8B%EF%BC%89))
* Diagnosis: Identified hidden logic flaws in the sliding window training path.
* Impact: Proved that Semantic Path Integrity is more critical than model depth for resolving complex Chinese compounds.

***

# 🛠️ Recommended Configuration
For optimal results on this specific dataset, we recommend the following hyperparameters:
<img width="668" height="198" alt="image" src="https://github.com/user-attachments/assets/7d0429d0-f6a2-4c71-8edb-414893acdf4c" />

