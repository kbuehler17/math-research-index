---
title: "Van der Waerden Leapfrog"
description: "Preprint by Kevin Buehler: 131 new and improved lower bounds for the van der Waerden numbers w(2; 3, k), k ≤ 200."
citation: leapfrog
---

# Van der Waerden Leapfrog

131 New and Improved Lower Bounds for w(2; 3, k), k ≤ 200

**Kevin Buehler, supported by AI** · Preprint, 31 December 2026, version 13<br>
DOI: [10.5281/zenodo.25843036](https://doi.org/10.5281/zenodo.25843036)

[Paper](https://doi.org/10.5281/zenodo.25843036) · [Paper, colorings and Lean proofs](https://github.com/kbuehler17/van-der-waerden-leapfrog-v13)

Palomar: submitted 31 December 2026; passed mechanical verification, awaiting review, not yet registered.

## Abstract

We prove lower bounds for the van der Waerden numbers w(3, k) = w(2; 3, k) at 131 values of k ≤ 200, each from an explicit coloring checked by two independent programs; the accompanying archive proves all 131 bounds in Lean 4 from the same colorings.

At 32 values of k our bound improves on the best previous explicit bound we know of: k = 51, 57, 58, 65, 67, 71, 72, 73, 76, . . . , 81, 83 and 84, every k from 86 to 100, and k = 199. For example, w(3, 71) ≥ 5121, up from 5106 (+15); w(3, 79) ≥ 5947, up from 5907 (+40); and w(3, 81) ≥ 6145, up from 6060 (+85).

At 99 values, every k from 101 to 198 and k = 200, we found no earlier coloring for that k itself; for example, w(3, 110) ≥ 10356, w(3, 130) ≥ 15007, w(3, 150) ≥ 18765, w(3, 170) ≥ 24710 and w(3, 190) ≥ 31459. The tables compare each bound with the best previous explicit value for that k. This builds on the work of Helton091 (27 Dec 2026); Roland (27 Dec 2026); Ahmed, Kullmann and Snevily (2014); Roland (14 Dec 2026); Chvátal (1970); Beeler and O’Neil (1979); Landman, Robertson and Culver (2005); Kouril (2006) and at least six other authors.

## Background

- Rodrigue Roland, [New Van der Waerden Lower Bounds w(2; 3, t) for t = 40..100](https://doi.org/10.5281/zenodo.25698277)
- Tanbir Ahmed, Oliver Kullmann and Hunter Snevily, [On the van der Waerden numbers w(2;3,t)](https://arxiv.org/abs/1102.5433)
- [OEIS A007783](https://oeis.org/A007783)

Earlier releases: [version 12](https://github.com/kbuehler17/van-der-waerden-leapfrog-v12) · [version 10](https://github.com/kbuehler17/van-der-waerden-leapfrog-v10) · [version 9](https://github.com/kbuehler17/van-der-waerden-leapfrog-v9) · [versions 6 and 7](https://github.com/kbuehler17/van-der-waerden-leapfrog)
