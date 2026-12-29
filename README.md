# The Price of Repeated Labels in Active Learning at VC Dimensions One and Two

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/active-learning-repeated-labels.html) | [DOI](https://doi.org/10.5281/zenodo.25747311)

When do repeated observations of the same input reduce the label budget in noisy active learning?

For a family of VC dimension two with uniform inputs and independent label flips of probability one quarter, the optimal label budget depends on the multiplicities in the unlabeled pool. At excess error ε, for support size m of order ε^(−s) with fixed 1 < s < 5/2, a pool of m draws reduces the passive logarithmic factor to a double logarithm. The proof combines stopped likelihoods with sequential screening and gives matching bounds across pool sizes and repetition caps. For finite classes of VC dimension one, a passive-sized pool instead suffices with O(1/ε) labels. The construction also gives a contextual bandit lower bound at dimension two.

Keywords: pool-based active learning, random classification noise, membership queries, VC dimension, contextual bandits
