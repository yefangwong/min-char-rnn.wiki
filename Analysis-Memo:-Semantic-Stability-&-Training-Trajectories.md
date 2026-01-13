Case Study: "Salmon-Sashimi" (鮭魚生魚片) Stability Analysis

## 1. Beyond Model Complexity

Finding: Semantic instability at specific characters (e.g., "生") was initially attributed to RNN's inherent long-term dependency flaws.

Insight: Instead of rushing to complex architectures like LSTM, the research focused on the Semantic Trajectory. It was discovered that the "meaning" of a hidden state is determined by its context path, not just the vocabulary.

## 2. The "Sliding Window" Logic Bug

Root Cause: A critical discovery revealed a flaw in the sliding window implementation that skipped the final (魚 → 片) pair.

Impact: This created a Semantic Gap where the hidden state at "生" could never converge to a stable target. This is a "Semantic-level error" that often remains hidden behind seemingly normal loss curves.

## 3. Compositional Semantics in SimpleRNN

Result: After correcting the training path, SimpleRNN demonstrated robust Compositional Semantics. It successfully learned to generate:

"Salmon" (鮭魚)

"Sashimi" (生魚片)

The composite "Salmon Sashimi" (鮭魚生魚片)

Conclusion: SimpleRNN possesses sufficient representational power for complex Chinese compounds, provided the training data coverage and sequence alignment are intact.

## 4. IRNN vs. SimpleRNN Stability

Observation: While IRNN (Identity RNN) theoretically mitigates vanishing gradients, it introduced Numerical Instability (gradient explosions) in this specific dataset.

Key Takeaway: Data path integrity and coverage sequence are often more critical bottlenecks than gradient flow alone.


***
Core Philosophy: Semantic collapse is frequently a symptom of broken data trajectories. Ensuring "Semantic Path Integrity" is a prerequisite for any architectural optimization.