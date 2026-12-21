# Higher-order causal hypergraphs, cut certificates, and signed cancellation

Coordinated four-spoke release by Chris Blaschke (Ax0s).

Every theorem is presented with short human-readable proofs, explicit scope boundaries, and reproducible CPU verification scripts (paired with a Lean 4 formalization in our companion cut-certificates release).

## Related preprint · December 12, 2026

[**Undecidability of causal data fusion and bag determinacy**](https://doi.org/10.5281/zenodo.25112602) · Chris Blaschke · v1.0.0 · [PDF](https://zenodo.org/records/25112602/files/causal-fusion-and-bag-determinacy.pdf) · [Three Python checks](https://zenodo.org/records/25112602/files/uid-exact-checks.zip)

The causal foundations paper below asks which distributions a causal model can explain. This separate paper asks what several studies of one population can tell us when no study measures treatment and outcome together.

**Which treatment is better?** In the 4,001-copy example on page 6, two models agree on every reported probability but favor opposite treatments. Under the same treatment, the risk is about 82.29% in one model and 17.71% in the other. These are mathematical examples, not patient data.

**Can we tell from the design alone whether the reports will suffice?** Assume a known directed acyclic graph, no hidden variables, strictly positive probabilities and exact study tables. Specify how many values each variable can take and we can decide whether the reports always determine the better treatment. Require that guarantee over **all finite sizes** and no algorithm can decide every design (Theorem 1).

The paper also addresses a [PODS 2022 question (§1.2)](https://arxiv.org/pdf/2112.12742#page=2) about databases. When views may return tuples and duplicate answers count, no algorithm can always decide whether the results of conjunctive views determine the count of a target conjunctive query (Theorem 5). This is determinacy, not query containment.

AI systems developed the proofs, drafted the manuscript and checked finite examples. The scripts test examples, not the general proofs. This is a preprint, not a peer-reviewed publication.

## Release index

| Spoke | Focus | Verification |
|---|---|---|
| **1. Causal foundations ([causal-latent-hyperedges](https://github.com/chrisblaschke/causal-latent-hyperedges), [DOI](https://doi.org/10.5281/zenodo.24771020))** | Resolves the three remaining four-node mDAGs (`G_e, G_f, G_g`), confirms HLP necessity through 2,809 four-node graphs, refutes AWS Conjectures 1 and 3, answers Ansanelli (2021) and Khanna et al. (2024) open questions, proves the exact support-blindness threshold `tau(2) = 1` and `tau(m) = 2` for `m >= 3`, and proves calibrated two-read resolution (`k_obs = 3`). | 28-page PDF, exact rational/integer replays (`bash verify/run_all.sh`) |
| **2. Hypergraph CUT queries ([hypergraph-mincut-cut-queries](https://github.com/chrisblaschke/hypergraph-mincut-cut-queries), [DOI](https://doi.org/10.5281/zenodo.24771022))** | Gives truly subquadratic CUT-query bounds on two restrictions of Blikstad et al. (STOC 2021): exact min-cut in `n r^O(1) log^O(1)(2n)` (`r <= n^c`, `c < 1/36`), and `(1 + epsilon)`-approximation at unrestricted rank in `2^O(1/epsilon^2) n^(9/5)` (Ene and Nguyen SFM) or `n^(21/11)` (peer-reviewed Iwata and Orlin SFM), plus `O(log(2n))`-approximation in `n log^O(1)(2n)`. Unrestricted exact min-cut remains open. | 16-page self-contained PDF, exact rational and 60-digit checks (`bash verify/run_all.sh`) |
| **3. SFM certificates and one-round bounds ([sfm-certificates-one-round](https://github.com/chrisblaschke/sfm-certificates-one-round), [DOI](https://doi.org/10.5281/zenodo.24771024))** | Proves `O(m log(2m))` base-polytope and exact SFM certificates with a zonotope verifier (`<= max(1, 2m - 4)` pair edges plus `<= m` terminal edges), extends Troy Lee's (`arXiv:2611.03107`) graph certificates to all real normalized symmetric submodular functions in `O(n log^3(2n))`, and classifies fixed-rank one-round and one-pass hypergraph min-cut by arity parity (`Theta_r(n^r / log n)` even `r`, `Theta_r(n^(r - 1))` odd `r`, `Theta(2^n)` unrestricted). | 10-page PDF, GMP-backed rational LP checks (`bash verify/run_all.sh`) |
| **4. Applied methods and Python package ([hypercancel](https://github.com/chrisblaschke/hypercancel), [DOI](https://doi.org/10.5281/zenodo.24771026))** | Four composable stages: routed confounder auditing, biological combinatorial screening (`352,262` triples plus physical boundary), signed partial-experiment cancellation with non-ignorable proxy controls, and certified hypergraph modularization. | 7 to 8 page PDF (`paper/hypercancel-methods.pdf`), `hypercancel` package (`9/9` `python -O` checks), `250,436` non-ignorable proxy checks, 500 paired bootstrap draws on 5-fold converged GPU Dango |

## Published companion releases

- **Hypergraph cut certificates v1.1.0 (with Lean 4 formalization):** [hypergraph-cut-certificates](https://github.com/chrisblaschke/hypergraph-cut-certificates) | [DOI: 10.5281/zenodo.24732319](https://doi.org/10.5281/zenodo.24732319)
- **Uniform spanning trees and signed circuit cancellation barriers v2.0:** [expander-spanning-trees](https://github.com/chrisblaschke/expander-spanning-trees) | [DOI: 10.5281/zenodo.23959688](https://doi.org/10.5281/zenodo.23959688)

## Open barriers and negative results

See [barriers/open-barriers-compendium.md](barriers/open-barriers-compendium.md) for four proved blindness walls and open benchmark problems, including the five-node HLP target `P*` on maximal graph ID 61 and the linear-probe decoy wall on unstructured signed circuits.

## License and disclosure

MIT for code and verification scripts; CC BY 4.0 for papers and documentation. AI systems assisted with proof exploration, adversarial auditing, code verification, and prose editing. Chris Blaschke takes full responsibility for all claims and proofs.

Hub archive: Zenodo version DOI [10.5281/zenodo.24771030](https://doi.org/10.5281/zenodo.24771030) (concept DOI [10.5281/zenodo.24771029](https://doi.org/10.5281/zenodo.24771029)).
