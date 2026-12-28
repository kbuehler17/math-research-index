---
title: "Van der Waerden Leapfrog"
description: "Preprint by Kevin Buehler: seventeen new lower bounds for the van der Waerden numbers w(2; 3, k), for k = 68, 77 and 86 to 100."
citation: leapfrog
---

# Van der Waerden Leapfrog

Seventeen New Lower Bounds for w(2; 3, k), k = 68, 77 and 86 ≤ k ≤ 100

**Kevin Buehler, supported by AI** · Preprint, 28 December 2026<br>
DOI: [10.5281/zenodo.25707583](https://doi.org/10.5281/zenodo.25707583)

[Paper](https://doi.org/10.5281/zenodo.25707583) · [Paper, colorings and Lean proofs](https://github.com/kbuehler17/van-der-waerden-leapfrog)

## Abstract

The van der Waerden number w(3, k) = w(2; 3, k) is the least N such that every red/blue coloring of {1, ..., N} contains a red 3-term or a blue k-term arithmetic progression. We give explicit red and blue colorings for seventeen values of k, improving the previous bounds by between 18 and 1278: w(3, 68) ≥ 4787 (+117), w(3, 77) ≥ 5807 (+18), w(3, 86) ≥ 6860 (+114), w(3, 87) ≥ 6929 (+183), w(3, 88) ≥ 7005 (+259), w(3, 89) ≥ 7065 (+319), w(3, 90) ≥ 7265 (+519), w(3, 91) ≥ 7349 (+603), w(3, 92) ≥ 7449 (+703), w(3, 93) ≥ 7521 (+775), w(3, 94) ≥ 7581 (+835), w(3, 95) ≥ 7685 (+939), w(3, 96) ≥ 7729 (+983), w(3, 97) ≥ 7788 (+1042), w(3, 98) ≥ 7872 (+1126), w(3, 99) ≥ 7908 (+1162) and w(3, 100) ≥ 8024 (+1278). Each coloring was checked by two separately written programs, and all seventeen bounds are proved in Lean 4, using the definitions of Green’s Problem 14 from the formal-conjectures repository (which states bounds only up to k = 39), with no sorry and no native_decide.

## Background

- Rodrigue Roland, [New Van der Waerden Lower Bounds w(2; 3, t) for t = 40..100](https://doi.org/10.5281/zenodo.25698277)
- Tanbir Ahmed, Oliver Kullmann and Hunter Snevily, [On the van der Waerden numbers w(2;3,t)](https://arxiv.org/abs/1102.5433)
- [OEIS A007783](https://oeis.org/A007783)
