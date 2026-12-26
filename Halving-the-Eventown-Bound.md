---
title: "Halving the Eventown Bound"
description: "Preprint by Kevin Buehler: for n not a power of two, the bound on even-cycle-intersecting families of permutations of n points halves to 2^(n−2)."
citation: true
---

# Halving the Eventown Bound

Even-cycle-intersecting families of permutations and exact values

**Kevin Buehler, supported by AI** · Preprint, 25 December 2026<br>
DOI: [10.5281/zenodo.25642687](https://doi.org/10.5281/zenodo.25642687)

[Paper](https://doi.org/10.5281/zenodo.25642687) · [Lean 4 source](https://github.com/kbuehler17/halving-the-eventown-bound-v11/tree/v11) · [Visual explainer (PDF download)](https://github.com/kbuehler17/halving-the-eventown-bound-v11/raw/main/Halving-the-Eventown-Bound-Explainer.pdf)

## Abstract

Let *M*(*n*) be the largest size of an even-cycle-intersecting family of permutations of *n* points. In January 2026, Nathan Lindzey proved that *M*(*n*) ≤ 2<sup><i>n</i>−1</sup>, with equality whenever *n* is a power of two. We show that in every degree that is not a power of two the bound halves, to *M*(*n*) ≤ 2<sup><i>n</i>−2</sup>. We also prove the doubling bound *M*(2*m*) ≥ 2<sup><i>m</i></sup> *M*(*m*) for every *m* ≥ 1. Our results increase the number of known exact values among the first 32 degrees from 9 to 26. The upper bound, the doubling bound and both bounds of all 26 exact values are formally proved in Lean 4. Among the first 32 degrees, *n* = 13, 21, 25, 26, 27, 29 remain open. Finally, we prove that every coset of a Sylow 2-subgroup of *S*<sub><i>n</i></sub> contains an element of odd order, so the Sylow 2-subgroups are inclusion-maximal even-cycle-intersecting families. This result is also formally proved in Lean 4.

## Palomar registry entries

- [Theorem 1: the upper bound 2<sup><i>n</i>−2</sup>](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000136&version=1)
- [Theorem 2: the doubling bound](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000126&version=1)

## Background

- Nathan Lindzey, [An Eventown Result for Permutations](https://arxiv.org/abs/2601.12613)
