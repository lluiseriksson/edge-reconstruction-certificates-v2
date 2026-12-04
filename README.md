# Standalone Lean 4 Mechanization of Kelly's Edge Lemma, Lovász's 1972 Edge Reconstruction Theorem, Sharp Boundary Counterexample, and Exact Prime Legendre Valuation (v2)

**Major Revision (`v2`) of [`ARR-2026-01PYB3Q92196PV85`](https://airr.science/papers/ARR-2026-01PYB3Q92196PV85/)**  
**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript `CC-BY-4.0` · Metadata/Data `CC0-1.0` · Lean 4 & Python Code `MIT`

## What This Artifact Mechanizes (Zero Mathlib, Zero `sorry`, Zero `native_decide`)

`lean/EdgeReconV2.lean` (2,200 lines, standalone Lean 4.36.0 with `-DwarningAsError=true`, **20 audited primary theorems** in `lean/AuditAxioms.lean`: 12 `{propext, Quot.sound}`, 8 `{propext, Classical.choice, Quot.sound}`) replaces v1's decoupled arithmetic fragments with real finite simple graphs, real symmetric-group permutations $S_n$, real edge-decks, and complete end-to-end proofs across four pillars:

1. **Finite Simple Graphs, Complements, Edge Deletion & Symmetric Group $S_n$:** Exact complement identity $2(|E(G)|+|E(\overline{G})|) = n(n-1)$ (`edgeCount_add_compl`), edge deletion (`edgeCount_delEdge`), duplicate-free complete enumeration `allPerms n` of $S_n$ (`mem_allPerms`, `nodup_allPerms`), embedding-to-isomorphism rigidity (`subgraphEmb_eq_edgeCount_implies_iso`), and self-embedding/vanishing bounds (`embCount_pos_self_and_zero_of_more_edges`).
2. **Edge-Deck Isomorphism & Kelly's Edge-Reconstruction Lemma:** Exact isomorphism invariance (`embCount_iso_invariant`), Kelly's double-counting identity $(|E(G)|-|E(F)|)\,\mathrm{emb}(F,G) = \sum_{e \in E(G)} \mathrm{emb}(F, G-e)$ (`kelly_edge_lemma`), and unique edge-deck determination of all proper subgraph counts (`kelly_edge_deck_determines_proper_subgraphs`).
3. **Lovász's 1972 Edge Reconstruction Theorem & Formal $n=4$ Sharpness:** Pointwise and global alternating inclusion–exclusion over all $2^{|E(X)|}$ edge subsets (`lovasz_inclusion_exclusion_perm`, `lovasz_inclusion_exclusion_global`), edge-deck difference cancellation (`lovasz_edge_deck_difference_identity`), **Lovász's 1972 Edge Reconstruction Theorem** (`4 * |E(G)| > n * (n - 1) ∧ EdgeDeckIso G H → ∃ π, IsGraphIso G H π = true`, `lovasz_edge_reconstruction_theorem`), and a **formal constructive proof that the strict inequality is sharp** at $n = 4, m = 3$ via $K_{1,3} \not\cong K_3 \sqcup K_1$ with identical edge-decks (`lovasz_threshold_sharp_n4_m3`).
4. **Exact Prime Legendre $p$-adic Valuation, Handshaking/Degree-Excess & Repaired Scaled Closure:** Universal truncated Legendre upper bound $(p-1) L(p,s,R) \le R$ (`legendre_truncated_upper_bound`), multiplicativity $\nu_p(ab) = \nu_p(a)+\nu_p(b)$ (`padicVal_mul`), exact prime factorial valuation $\nu_p(R!) = \sum_{j=1}^s \lfloor R/p^j\rfloor$ for $R < p^s$ (`legendre_prime_factorial_exact`), graph-level Handshaking + high-degree excess over $H_{\ge \Delta}$ (`handshaking_and_high_degree_excess`), and exact cross-multiplied scaled density closure (`scaled_density_contradiction_closure`).

## Quick Reproduction

```bash
lean -DwarningAsError=true -o lean/EdgeReconV2.olean lean/EdgeReconV2.lean
LEAN_PATH=lean lean lean/AuditAxioms.lean
python scripts/verify_edge_recon_v2.py
python tests/test_redteam.py
```
