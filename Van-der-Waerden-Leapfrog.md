---
title: "Van der Waerden Leapfrog"
description: "Preprint by Kevin Buehler: seventeen new lower bounds for the van der Waerden numbers w(2; 3, k), for k = 68, 77 and 86 to 100."
citation: leapfrog
---

# Van der Waerden Leapfrog

Seventeen New Lower Bounds for w(2; 3, k), k = 68, 77 and 86 ≤ k ≤ 100

**Kevin Buehler, supported by AI** · Preprint, 28 December 2026<br>
DOI: [10.5281/zenodo.25707584](https://doi.org/10.5281/zenodo.25707584)

[Paper](https://doi.org/10.5281/zenodo.25707584) · [Paper, colorings and Lean proofs](https://github.com/kbuehler17/van-der-waerden-leapfrog)

## Abstract

The van der Waerden number w(3, k) = w(2; 3, k) is the least N such that every red/blue coloring of {1, ..., N} contains a red 3-term or a blue k-term arithmetic progression. We give explicit red and blue colorings for seventeen values of k, improving the previous bounds by between 18 and 326: w(3, 68) ≥ 4787 (+117), w(3, 77) ≥ 5807 (+18), w(3, 86) ≥ 6777 (+31), w(3, 87) ≥ 6797 (+51), w(3, 88) ≥ 6816 (+70), w(3, 89) ≥ 6818 (+72), w(3, 90) ≥ 6820 (+74), w(3, 91) ≥ 6822 (+76), w(3, 92) ≥ 6824 (+78), w(3, 93) ≥ 6832 (+86), w(3, 94) ≥ 6841 (+95), w(3, 95) ≥ 6850 (+104), w(3, 96) ≥ 6859 (+113), w(3, 97) ≥ 6868 (+122), w(3, 98) ≥ 6877 (+131), w(3, 99) ≥ 6886 (+140) and w(3, 100) ≥ 7072 (+326). Each coloring was checked by two separately written programs, and all seventeen bounds are proved in Lean 4, using the definitions of Green’s Problem 14 from the formal-conjectures repository (which states bounds only up to k = 39), with no sorry and no native_decide.

## Background

- Rodrigue Roland, [New Van der Waerden Lower Bounds w(2; 3, t) for t = 40..100](https://doi.org/10.5281/zenodo.25698277)
- Tanbir Ahmed, Oliver Kullmann and Hunter Snevily, [On the van der Waerden numbers w(2;3,t)](https://arxiv.org/abs/1102.5433)
- [OEIS A007783](https://oeis.org/A007783)
