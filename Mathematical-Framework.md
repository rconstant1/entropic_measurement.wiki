= Mathematical Framework
:toc:
:toc-title: Table of Contents

== Introduction
This page details the mathematical foundations of entropic measurement, including the concepts of entropy, divergence, and uncertainty quantification. We provide clear definitions, key equations, and pseudocode for computation.

== 1. Entropy
=== 1.1 Definition
Entropy is a quantitative measure of uncertainty in a probability distribution $P$. For a discrete random variable $X$ with outcomes $x_1, x_2, ..., x_n$ and probability mass function $P(x)$:

[latex]
H(P) = -\sum_{i=1}^n P(x_i) \log P(x_i)
[/latex]

=== 1.2 Example Pseudocode
[source,python]
def entropy(probabilities):
    return -sum(p * math.log(p) for p in probabilities if p > 0)

== 2. Divergence
=== 2.1 Kullback-Leibler (KL) Divergence
KL divergence quantifies how one probability distribution $Q$ diverges from a reference distribution $P$:

[latex]
D_{KL}(P || Q) = \sum_{i=1}^n P(x_i) \log \frac{P(x_i)}{Q(x_i)}
[/latex]

=== 2.2 Example Pseudocode
[source,python]
def kl_divergence(P, Q):
    return sum(p * math.log(p/q) for p, q in zip(P, Q) if p > 0 and q > 0)

== 3. Uncertainty Quantification
=== 3.1 General Principle
Uncertainty quantification assesses the spread or unpredictability within data or models. Entropic measures, such as entropy and divergence, are used to quantify this uncertainty.

=== 3.2 Key Equations
- **Shannon Entropy:** $H(P) = -\sum P(x) \log P(x)$
- **KL Divergence:** $D_{KL}(P || Q) = \sum P(x) \log (P(x)/Q(x))$
- **Jensen-Shannon Divergence:**
[latex]
JS(P, Q) = \frac{1}{2} D_{KL}(P||M) + \frac{1}{2} D_{KL}(Q||M)
[/latex]
where $M = \frac{1}{2}(P+Q)$

== 4. References
- Shannon, C. E. (1948). A Mathematical Theory of Communication.
- Cover, T. M., & Thomas, J. A. (2006). Elements of Information Theory.
