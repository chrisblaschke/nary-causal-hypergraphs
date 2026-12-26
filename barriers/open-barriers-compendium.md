# What can these tests miss?

The [December 3, 2026 compendium](https://github.com/chrisblaschke/nary-causal-hypergraphs/blob/100b7a0485e58f4f70f1602d6325f03a362ff386/barriers/open-barriers-compendium.md) combined paper results and research questions. Here, “open” means the cited source left the question unanswered. It isn't a claim that no one has answered it since.

## 1. Can a list of possible outcomes reveal a missing common cause?

[Higher-arity latent common causes](https://github.com/chrisblaschke/causal-latent-hyperedges), Theorem 10, gives a four-variable graph called `G_g`. It can produce every nonempty list of outcomes on finite alphabets, but not every assignment of probabilities to those outcomes. [Try changing the probabilities of six records](https://github.com/chrisblaschke/research/blob/main/results/common-causes/README.md) without changing the list.

Theorems 11–14 compare models in which a selector chooses among `m` receivers. In the paper's shared-`X` family, a hidden source reaches the selector and all receivers. The symbol `A` has a separate hidden source in common with each group of `r` receivers, where `1 ≤ r < m`.

- A test based only on possible outcomes can detect the missing common cause of `A` and all receivers **if and only if** `m ≥ 3` and `r = 1`. The threshold for all finite supports to be possible is `τ(2) = 1` and `τ(m) = 2` for `m ≥ 3`.
- Probability inequalities can distinguish the models for every `r < m`. When the distribution of the original symbol isn't prescribed, a single binary reading can't do so. Theorem 16 uses two calibrated readings of the same symbol. Given that symbol, the readings use fresh noise independent of each other and of the selected receiver’s output.

**Question left by the paper:** Can the two smaller graphs `G_e` and `G_f` also produce every nonempty list at every finite alphabet size? The paper covers a binary selector or up to three active input symbols. A [later unrefereed, computer-assisted result](https://github.com/chrisblaschke/causal-latent-hyperedges#known-corrections) extends three to eight, not to arbitrary finite alphabets.

## 2. What changes with five observed variables?

The same paper finishes the four-variable classification in [Khanna, Ansanelli, Pusey and Wolfe's Table III](https://eprints.whiterose.ac.uk/id/eprint/211401/1/PhysRevResearch.6.023038.pdf#page=19). It does not establish that the Henson–Lal–Pusey criterion is necessary for every graph with five observed variables.

The December 3 compendium asked whether a particular six-outcome distribution with two selectors that agree, called `P*`, can arise in the graph it labels **ID 61**. It reported tests with restricted hidden sources. Even excluding all binary sources of the symbol would not exclude larger sources. Likewise, passing a finite set of consistency checks does not construct a model.

**Status of that example:** The archive gives neither a full specification of ID 61 and `P*` nor the scripts for its reported tests. It records an unanswered question, not a classification of the five-variable graphs or a reproducible benchmark.

## 3. Can subtraction make a circuit much smaller?

[Uniform spanning trees of expanders and complete graphs versus nonnegative probabilistic circuits](https://github.com/chrisblaschke/expander-spanning-trees), Sections 10 and 13, distinguishes two cases. A structured circuit follows a fixed tree for splitting the variables into groups. A circuit without that restriction can use different splits in different places.

On two-connected bounded-degree expanders, even a sum of a fixed number of structured circuits with real weights, each using its own tree, needs exponential size to approximate the uniform spanning-tree law at fixed error below one half (Theorem 10.37, error measured by half the sum of absolute differences).

**Question left by Section 13, item 5:** Does the same lower bound hold for an arbitrary smooth, decomposable circuit with real weights and single-variable leaves? Theorem 10.38 shows that a small approximation would have to cancel almost all its absolute mass. It doesn't rule out such a circuit.

**Source correction:** The December 3 compendium attributed a linear-probe result and claims about counting satisfying assignments to the spanning-tree paper. That paper does not contain those results.

## 4. When is a proxy measurement useful?

[hypercancel](https://github.com/chrisblaschke/hypercancel) studies two different questions. A test of how many receivers share a hidden source does not, by itself, tell us how many experimental controls must be set together. That requires a separate account of how hidden sources affect those controls.

The paper's Section 4.1 and Table 2 compare estimators in SQLite and Digits experiments:

- When the proxy was exact and missing completely at random, the complete-case estimator (ccAIPW) was unbiased in the tested settings and had lower empirical variance than the signed controls.
- With the tested misclassification or workload-dependent missingness, ccAIPW was biased in every population comparison. The signed controls had zero population bias under the paper's design. This did not always give them lower error at small sample sizes.

These are comparisons under specific observation rules, not a guarantee for arbitrary missing data.

[Back to the overview](../README.md) · [Full research catalogue](https://github.com/chrisblaschke/research/blob/main/catalogue.md)
