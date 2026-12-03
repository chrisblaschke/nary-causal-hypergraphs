# Open barriers and negative results compendium

Across higher-order causal hypergraphs, hypergraph cuts, and signed arithmetic circuits, four sharp barrier theorems map where low-order projections and support-only checks go blind. We publish these negative results and open benchmarks alongside the positive theorems so others do not repeat dead ends.

## 1. Exact support-blindness threshold for latent hyperedges

Source: `causal-latent-hyperedges` (Theorems 10 and 12 to 14).

- In the four-node causal graph `G_g`, every nonempty support at every finite cardinality vector is realizable, so `S-profile(G_g) = S-profile(K)` while `M-profile(G_g) != M-profile(K)`.
- In the `(m + 2)`-node shared-`X` family `G_r^(m)`, the exact threshold for all-cardinality support blindness is `tau(2) = 1` and `tau(m) = 2` for every `m >= 3`.
- A support test detects a missing `(m + 1)`-ary common cause in `G_r^(m)` if and only if every remaining `A`-side hidden cause is pairwise (`r = 1`) and `m >= 3`. Once every pair of receivers shares an `A`-side root (`r >= 2`), all finite support tests go completely blind regardless of `m`.
- Noisy probability inequalities (Theorem 11) separate every `r < m`, and two conditionally independent calibrated binary reads (`k_obs = 3`, Theorem 16) restore separation when the fine marginal is not prescribed.

## 2. Five-node HLP shared-root selector wall on ID 61

- `causal-latent-hyperedges` confirms Henson-Lal-Pusey necessity through all 2,809 four-node marginal DAGs. At five observed nodes, 15 maximal graphs remain open.
- All 15 open five-node maxima realize the ordinary fair switch at every finite payload size and all deterministic root-coded laws, because the selector shares latent roots with the source `A`.
- A six-atom ternary duplicated-selector target `P*` isolates maximal graph ID 61: all 14 other open maxima realize `P*`, and all nine other two-child maxima realize the entire duplicated-selector family.
- `P*` reduces to a seven-valued palette threshold form, rules out key-only selectors via the square-root bound `sqrt(nu_b) + sqrt(nu_c) <= 1`, and rules out D-side keyless, complementary-key, one-split-label, and all binary-`A`-source models across 60,742 Burnside orbits.
- **Two-copy linear inflation LP blindness:** Every two-copy linear inflation LP up to 16 worlds, two key copies, and 8.5 million configurations is feasible with exact rational witnesses, even inside the already-impossible key-only class. Two-copy linear rows cannot capture the product-measure square-root obstruction on unknown decoder masses.
- **Open benchmark:** Decide whether the six-atom law `P*` is realizable in five-node maximal graph ID 61 over arbitrary measurable latent spaces.

## 3. Linear-probe decoy barrier on signed arithmetic circuits and #SAT

Source: companion release `expander-spanning-trees` v2.0 ([DOI: 10.5281/zenodo.23959688](https://doi.org/10.5281/zenodo.23959688)).

- Direct transfer from signed partial-experiment cancellation to new `#SAT` upper bounds or unstructured signed-circuit lower bounds fails: clause-scope connectivity compiles sparse Walsh and few-level CNFs into polynomial structured d-DNNFs on any vtree, while odd `#SAT` forces every Walsh coefficient nonzero.
- **Conic Caratheodory probe-decoy theorem:** Any `d` exact linear probes of output and top rails, even chosen adaptively, are matched identically by an `O(N(d + 2))` structured signed-monotone circuit.
- Any lower bound for unstructured signed sums of monotone circuits over unbounded vtrees must inspect nonlinear interaction across distinct cuts rather than linear probes or ordinary coefficient-rank catalogs.

## 4. Observational signal floors and non-ignorable proxy limits

Source: `hypercancel-methods-paper`.

- In the two-receiver switch graph `G_g`, the observational signal floor is `1/2 + Theta(1/n)`; across `m` routed receivers with `A`-side reach cap `r`, the limiting compatible signal floor is `r / m`, attained for diffuse continuous switches.
- Observational reach detection in routed switch graphs (`G_r^(m)`) does not determine the factorial experiment width `b` in Stage 2 without a separate root-incidence mapping.
- When a pre-treatment proxy is exact and missing completely at random (MCAR), complete-case AIPW (`ccAIPW`) on revealed rows is unbiased and achieves much lower variance than signed proxy control variates. Signed proxy controls earn their keep under non-ignorable proxies (misclassification or workload-dependent MNAR erasure), where `ccAIPW` is biased in every cell while signed proxy controls keep exact zero bias.
