---
title: "Schur-van der Waerden numbers"
description: "Preprint by Kevin Buehler: the exact Schur-van der Waerden numbers SW(t) for t from 3 to 12, each with a colouring and a checked SAT refutation."
citation: schurvdw
---

# Schur-van der Waerden numbers

Certified values through length 12

**Kevin Buehler, supported by AI** · Preprint, 20 December 2026<br>
DOI: [10.5281/zenodo.25464329](https://doi.org/10.5281/zenodo.25464329)

[Paper](https://doi.org/10.5281/zenodo.25464329) · [Source and supporting files](https://github.com/kbuehler17/schur-van-der-waerden-lean) · [Proof files](https://github.com/kbuehler17/schur-van-der-waerden-lean/releases/tag/t12-proofs)

## Abstract

We determine the Schur-van der Waerden numbers SW(<i>t</i>) for 3 ≤ <i>t</i> ≤ 12: they are 8, 17, 25, 38, 57, 93, 107, 123, 174 and 321. Here SW(<i>t</i>) is the least <i>N</i> such that every red-blue colouring of {1, . . . , <i>N</i>} contains a red solution of <i>x</i> + <i>y</i> = <i>z</i>, with <i>x</i> = <i>y</i> allowed, or a blue <i>t</i>-term arithmetic progression; <i>t</i> is a progression length, not a number of colours, and SW is not the classical Schur number <i>S</i>(<i>r</i>). Each value combines an explicit colouring with a SAT refutation whose proof was accepted by the formally verified checker cake_lpr. A colouring periodic modulo 29 gives SW(<i>t</i>) ≥ 29(<i>t</i> − 1) + 2 for <i>t</i> ≥ 12, which is tight at <i>t</i> = 12 and gives SW(13) ≥ 350; the GitHub user jswiergo reports that three related SAT solvers found the instance for <i>N</i> = 350, <i>t</i> = 13 unsatisfiable, with no checked refutation, so SW(13) = 350 is not certified. Colourings periodic modulo a prime give SW(<i>t</i>) ≥ (<i>t</i><sup>2</sup> + 3)/2, and middle-third colourings, introduced by jswiergo for prime moduli and extended here to every odd modulus, give SW(<i>t</i>) ≥ (3<i>t</i><sup>2</sup> − 8<i>t</i> + 9)/2 for every <i>t</i> ≥ 3. The case <i>t</i> = 3 was known.

## Background

- [Schur–van der Waerden hybrid numbers SW(t)](https://lefttosolve.com/p/schur-van-der-waerden-hybrid-numbers), the problem page on Left to Solve. A Lean proof by EugeneDraitsev that SW(<i>t</i>) has no polynomial upper bound was [merged there](https://github.com/lefttosolve2/open-math-agents/pull/348355) on 24 December and awaits human review.
