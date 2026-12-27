---
title: "Shuffling into Oddtown"
description: "Preprint by Kevin Buehler: for every odd prime p, Sylow p-subgroups can fail to be inclusion-maximal p-singular families of permutations."
citation: oddtown
---

# Shuffling into Oddtown

Prime-singular families of permutations and cosets of Sylow subgroups

**Kevin Buehler, supported by AI** · Preprint, 26 December 2026<br>
DOI: [10.5281/zenodo.25673251](https://doi.org/10.5281/zenodo.25673251)

[Paper](https://doi.org/10.5281/zenodo.25673251) · [Paper source and computation package](https://github.com/kbuehler17/shuffling-into-oddtown) · [Visual explainer (PDF download)](https://github.com/kbuehler17/shuffling-into-oddtown/raw/main/Shuffling-into-Oddtown-Explainer.pdf)

## Abstract

Call a family of permutations in *S*<sub><i>n</i></sub> *p*-singular if any two distinct members differ by an element of order divisible by the prime *p*. A Sylow *p*-subgroup *P* is such a family, and it is inclusion-maximal exactly when no coset *gP* is bad, that is, consists entirely of elements of order divisible by *p*. For *p* = 2 there is no bad coset in any *S*<sub><i>n</i></sub> or *A*<sub><i>n</i></sub>. Every odd prime behaves differently: there are bad cosets inside *A*<sub><i>n</i></sub> for infinitely many *n*, among them *n* = *p*<sup>2</sup> − 1 and *n* = *p*<sup>2</sup> − (*p* − 1)/2, and the least such degree is at most *p*<sup>2</sup>/3 + O(*p*). By exhaustive computer search the least such degree is 8 for *p* = 3, 18 for *p* = 5, 16 for *p* = 7 and 24 for *p* = 11. Below 2*p* the question reduces to one about translates of a weighted permutation of Z<sub><i>p</i></sub>, which we settle for total weight at most *p* + 3 and for affine permutations. A bad coset doubles a Sylow family. We then ask how large a *p*-singular family in *S*<sub><i>n</i></sub> can be; write *M*<sub><i>p</i></sub>(*n*) for the largest size. As in the Oddtown theorem, a rank argument gives *M*<sub><i>p</i></sub>(*n*) ≤ C(2*n* − 2, *n* − 1). For *p* = 3 a Sylow subgroup is a largest family exactly when *n* ≤ 4: an elementary bound settles *n* ≤ 4, and explicit families, among them one of size 90 in *S*<sub>9</sub>, beat it for every *n* ≥ 5. Computations give exact values for small *n*, among them *M*<sub>3</sub>(7) = 18 and *M*<sub>5</sub>(9) = 16, and 24 ≤ *M*<sub>3</sub>(8) ≤ 72.

## Background

- Nathan Lindzey, [An Eventown Result for Permutations](https://arxiv.org/abs/2601.12613)
- Kevin Buehler, [Halving the Eventown Bound](Halving-the-Eventown-Bound.md), the companion paper on the prime 2
