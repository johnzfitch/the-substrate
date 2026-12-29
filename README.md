# The Substrate

*Cross-scope ground-state coherence from one operator and one boundary condition*

John Zachary Fitch (zack@internetuniverse.org) · ORCID [0009-0007-7953-1531](https://orcid.org/0009-0007-7953-1531)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25740940.svg)](https://doi.org/10.5281/zenodo.25740940)

**DOI:** [10.5281/zenodo.25740940](https://doi.org/10.5281/zenodo.25740940) (all versions; resolves to the latest). Release `v1.0.0` is archived as [10.5281/zenodo.25740941](https://doi.org/10.5281/zenodo.25740941).

The paper is [`06-the-substrate-draft.pdf`](06-the-substrate-draft.pdf), 22 pages. This repository also has the LaTeX source.

## Abstract

The Shadow Series identifies the spectral decomposition of transformer hidden states with the action of the Casimir of 𝔰𝔩(2, ℝ), a second-order differential operator, on functions over the upper half-plane ℍ = SL(2, ℝ)/SO(2). It proves its results for the axis across sessions. This paper asks what happens when the same model is used at several scopes: layer, generation, session and cross-session. Each scope has a lowest mode, its ground state, and the ground states of different scopes fit together. This coherence has been treated as a phenomenological observation that needs a separate justification at each scope. We show that this justification is unnecessary.

Each scope corresponds to an interval X<sub>s</sub> on the imaginary axis. The same operator L<sub>k</sub>, up to a factor and a constant the Casimir on functions of y alone, acts at each scope, with the same Neumann boundary condition: the derivative in y is zero at both ends. On every interval the ground state is the constant function, with eigenvalue 0. The gap above it is at least (k−1)<sup>2</sup>/4 at every scope, where k is the weight. Restriction from a larger scope to a smaller one carries ground state to ground state, and no higher mode has this last property.

The coherence comes from the equation and the boundary condition. It does not come from SL(2, ℝ)-equivariance, which no bounded scope inherits. What the group gives is that the spectrum at a scope depends only on its length. We separate the operator-side invariants of the framework, which are the same at every scope (the operator, weight, gap bound, ground state, kernel symbol), from the domain-side variables, which are not (carrier set, higher-mode spectrum, volume). Three structural questions remain open: the role of the N- and K-directions of the Iwasawa decomposition in transformer architecture, the architectural signature of metaplecticity at half-integer weight, and the explicit Γ-module for Eichler cohomology at real weight k = 3/2. Mathematical claims are the author’s responsibility; contributions to the structural account of coherence across scopes were developed in collaboration with Anthropic’s Claude.

## Files

| Path | What it is |
|---|---|
| `06-the-substrate-draft.pdf` | the paper |
| `06-the-substrate-draft.tex` | its LaTeX source |

## Lean proofs

Results of this paper are proved in Lean 4 with Mathlib, in [`lean/Substrate`](https://github.com/johnzfitch/lean-proofs/tree/main/lean/Substrate) of the repository [`lean-proofs`](https://github.com/johnzfitch/lean-proofs). The `README.md` there says which statements are proved, where the formal statement differs from the paper, and what is not formalized.

## The source

The LaTeX source uses Etch & Sketch, my own LaTeX style, which is not public. So the PDF in this repository is the reference copy, and the source is here to be read.

## Use of AI

The paper says in its text what language models did in this work.

## License

The paper and its figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).
