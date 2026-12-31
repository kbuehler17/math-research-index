# Math Research Index

## Kevin Buehler | Independent Researcher

How far can frontier agentic AI take serious research and professional work? I am exploring that question in mathematics, where results can be checked, and working out the likely implications for science, law, finance and business.

In mathematics, I have been working on topics including extremal combinatorics, Ramsey theory, computational number theory and formal verification using Lean 4.

My research explores how human-supervised and human-directed teams of frontier AI systems can contribute to mathematical discovery, proof development and independent verification.

My current principal research interest is even-cycle-intersecting families of permutations, where I am building on the work of Professor Nathan Lindzey described in ["An Eventown Result for Permutations"](https://arxiv.org/abs/2601.12613).

[GitHub profile](https://github.com/kbuehler17) · [Math research index](https://github.com/kbuehler17/math-research-index) · [Selected publications](https://github.com/kbuehler17/selected-publications) · [Principal preprint](https://doi.org/10.5281/zenodo.25642687) · [Formal proofs](https://github.com/kbuehler17/halving-the-eventown-bound-v11)

**Kevin Buehler** · Lean formalizations, computational checks, and math notes

[Zenodo](#zenodo) · [Hexagon](#hexagon) · [Palomar](#palomar) · [Formal Conjectures](#formal-conjectures) · [Left to Solve](#left-to-solve) · [Askully](#askully) · [External coverage](#external-coverage)

[Selected Publications](publications.md)

This page lists work already public as of December 31, 2026. A proof registration, a merged proof link, a finite computation, and a problem proposal are different kinds of contributions. I label them separately. The linked records give the mathematical sources, contributor credit, and AI disclosures.

<a name="external-coverage"></a>

<a name="independent-references-and-coverage"></a>

## External references and coverage

- Wolfram MathWorld cites this work in three articles:
  - [van der Waerden Number](https://mathworld.wolfram.com/vanderWaerdenNumber.html): seven references, covering five Lean formalizations of known exact values (W(3,6), W(3,7), W(3,8), W(3,9) and W(4,4)), the lower bound W(3,33) > 1083, and a table of seventeen lower bounds from Van der Waerden Leapfrog.
  - [Eventown Theorem](https://mathworld.wolfram.com/EventownTheorem.html): one reference, for improving Lindzey's upper bound of 2^(n−1) for even-cycle-intersecting families of permutations to 2^(n−2) for n ≥ 3 not a power of two.
  - [Line Graph](https://mathworld.wolfram.com/LineGraph.html): two references, covering the Lean formalizations of h3(4) >= 71 and the CCJK inequality refutation, and of h3(3) = 23 for simple graphs.

  <a name="other-references"></a>
- [AI Proof Watch · Mixed van der Waerden numbers](https://aiproofwatch.com/problems/mixed-van-der-waerden-three): historical context for W(3,33).
- [AI Proof Watch](https://aiproofwatch.com/updates/a-coloring-of-1-083-integers-raises-the-lower-bound-for-w-3-33-f7a27ad4): assessment of the 1,083-integer coloring and its Lean certificate for W(3,33) > 1083.
- [AI and Mathematics Research Watch](https://djalil.chafai.net/aim/archives/20261208T053101Z-70bb5bc8.html) (Dec 8, 2026): Djalil Chafai's digest covers the Formal Conjectures update and the improved W(3,33) lower bound.
- **Delphi Science:** Palomar listings for [Erdos-Oblath](https://www.delphi.science/r/palomar/PALOMAR-2026-12-20-000010.txt), [h3(3) = 23](https://www.delphi.science/r/palomar/PALOMAR-2026-12-15-000001.txt), [h3(4) >= 71](https://www.delphi.science/r/palomar/PALOMAR-2026-12-03-000042.txt), [W(4,4) = 35](https://www.delphi.science/r/palomar/PALOMAR-2026-12-04-000076.txt), and [W(3,7) = 46](https://www.delphi.science/r/palomar/PALOMAR-2026-12-03-000044.txt). These listings index Palomar records; they are not independent verification.

## Zenodo

- **[Halving the Eventown Bound](Halving-the-Eventown-Bound.md): Even-cycle-intersecting families of permutations and exact values, v11** (Dec 25): [Preprint](https://doi.org/10.5281/zenodo.25642687) · [Lean source and checks](https://github.com/kbuehler17/halving-the-eventown-bound-v11/tree/v11) · [Visual explainer](https://github.com/kbuehler17/halving-the-eventown-bound-v11/raw/main/Halving-the-Eventown-Bound-Explainer.pdf). [Nathan Lindzey](https://arxiv.org/abs/2601.12613) proved that M(n), the size of the largest even-cycle-intersecting family of permutations of n points, is at most 2^(n−1). This work halves that bound to 2^(n−2) for every n ≥ 3 that is not a power of two. It also proves a doubling bound, establishes 17 additional exact values of M(n) (26 of the first 32 are now known), and proves that Sylow 2-subgroups are inclusion-maximal even-cycle-intersecting families.
  - v10 (Dec 22): [Preprint](https://doi.org/10.5281/zenodo.25544673) · [Lean source](https://github.com/kbuehler17/halving-the-eventown-bound/releases/tag/v10)
  - **Even-cycle-intersecting families of permutations, v9** (Dec 18): [Preprint and files](https://zenodo.org/records/25393292) · [Lean source](https://github.com/kbuehler17/eci-lean/releases/tag/v9) · [Palomar: Theorem 1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000136&version=1). Gives an upper bound of 2^(n−2) for n ≥ 3 not a power of two and brings the number of known exact values to 26 among the first 32.
  - [v8](https://zenodo.org/records/25330514) (Dec 17) is an earlier version in the same Zenodo record series.
  - [v7](https://zenodo.org/records/25304727) (Dec 16) is the earlier odd-degree preprint, archived separately on Zenodo.
- **[Shuffling into Oddtown](Shuffling-into-Oddtown.md): Prime-singular families of permutations and cosets of Sylow subgroups** (Dec 26): [Preprint](https://doi.org/10.5281/zenodo.25673251) · [Paper and computation package](https://github.com/kbuehler17/shuffling-into-oddtown) · [Visual explainer](https://github.com/kbuehler17/shuffling-into-oddtown/raw/main/Shuffling-into-Oddtown-Explainer.pdf). Taking up odd primes, where [Nathan Lindzey](https://arxiv.org/abs/2601.12613) noted the right bound is unclear, this work shows that for every odd prime p, Sylow p-subgroups fail to be inclusion-maximal p-singular families in infinitely many degrees, in contrast to p = 2. Exhaustive computer search finds the first such degree for p = 3, 5, 7 and 11 (8, 18, 16 and 24). A rank argument bounds every p-singular family in S<sub>n</sub> by C(2n−2, n−1).
- **[Schur-van der Waerden numbers](Schur-van-der-Waerden-Numbers.md): certified values through length 12, v11** (Dec 20): [Preprint](https://doi.org/10.5281/zenodo.25464329) · [Source and supporting files](https://github.com/kbuehler17/schur-van-der-waerden-lean) · [Proof files](https://github.com/kbuehler17/schur-van-der-waerden-lean/releases/tag/t12-proofs).
- **Factorial separation checked through 10 million, v1.0** (Dec 17): [Software and write-up](https://zenodo.org/records/25309680) · [Code and logs](https://github.com/kbuehler17/factorial-separation-1e7). A finite computational check, not a proof of the conjecture.
- **Lean formalizations of the van der Waerden numbers W(3,6) through W(3,9), v2** (Dec 25): [Preprint](https://doi.org/10.5281/zenodo.25629311) · Lean source: [W(3,6)](https://github.com/kbuehler17/vdw-3-6-lean), [W(3,7)](https://github.com/kbuehler17/vdw-3-7-lean), [W(3,8)](https://github.com/kbuehler17/vdw-3-8-lean), [W(3,9)](https://github.com/kbuehler17/vdw-3-9-lean). A note on the Lean proofs of four known values (32, 46, 58, 77), each with an explicit colouring for the lower bound and a verified exhaustive search for the upper bound.
- **[Van der Waerden Leapfrog](Van-der-Waerden-Leapfrog.md): 131 New and Improved Lower Bounds for w(2; 3, k), k ≤ 200, v13** (Dec 31): [Preprint](https://doi.org/10.5281/zenodo.25843036) · [Paper, colorings and Lean proofs](https://github.com/kbuehler17/van-der-waerden-leapfrog-v13). New and improved lower bounds at 131 values of k: 32 raise a previous explicit value and 99 are at values of k with no earlier explicit value found (k=101 to 198, and 200).

## Hexagon

Preprints on Hexagon. Posting there is not peer review.

- **[Halving the Eventown Bound: Even-cycle-intersecting families of permutations and exact values](https://hexagonmath.org/2612.08599)** (Dec 26). [Nathan Lindzey](https://arxiv.org/abs/2601.12613) proved that M(n), the size of the largest even-cycle-intersecting family of permutations of n points, is at most 2^(n−1). This work halves that bound to 2^(n−2) for every n ≥ 3 that is not a power of two. It also proves a doubling bound, establishes 17 additional exact values of M(n) (26 of the first 32 are now known), and proves that Sylow 2-subgroups are inclusion-maximal even-cycle-intersecting families.
- **[Shuffling into Oddtown: Prime-singular families of permutations and cosets of Sylow subgroups](https://hexagonmath.org/2612.09310)** (Dec 27). Taking up odd primes, where [Nathan Lindzey](https://arxiv.org/abs/2601.12613) noted the right bound is unclear, this work shows that for every odd prime p, Sylow p-subgroups fail to be inclusion-maximal p-singular families in infinitely many degrees, in contrast to p = 2. Exhaustive computer search finds the first such degree for p = 3, 5, 7 and 11 (8, 18, 16 and 24). A rank argument bounds every p-singular family in S<sub>n</sub> by C(2n−2, n−1).
- **[Schur-van der Waerden numbers: certified values through length 12](https://hexagonmath.org/2612.08628)** (Dec 26). Ten exact values, SW(3) through SW(12), supported by explicit colourings and checked SAT refutations.
- **[The factorial separation conjecture holds for 8 ≤ n ≤ 10^7](https://hexagonmath.org/2612.08637)** (Dec 26). A finite computational check of Valmir Krasniqi's conjecture that \|n! − m^k\| > n, not a proof of the full conjecture. Full proofs have since been announced by others, and the paper cites them.

## Palomar

This section lists twelve public registered Lean records, counting each record once even when it has more than one version. Registration does not mean human peer review.

- [Halving the Eventown Bound (Theorem 1)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000136&version=1) (Dec 20): [Lean source](https://github.com/kbuehler17/eci-theorem1-palomar). Lean proofs of the upper bound 2^(n−2) for n ≥ 3 not a power of two, half of the upper bound put forth by Lindzey of 2^(n-1), and the separate upper bounds of 2^(n−3) for the even and odd parts.
- [Doubling Up in Eventown (Theorem 2)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000126&version=1) (Dec 22): [Lean source](https://github.com/kbuehler17/a-lean-proof-of-theorem-2-for-even-cycle-intersecting-families-of-permutations/commit/0f15f26a98a041a9104ebd653f03caec60a353c1). Lean proofs of one-step and iterated doubling, and of how a sharp bound at the odd part extends to the original degree.
- [Four-colour Sands–Sauer–Woodrow counterexample](https://palomar-registry.org/entry?id=PALOMAR-2026-12-21-000079&version=1) (Dec 21): [Lean source](https://github.com/kbuehler17/ssw-four-colours-lean). Lean formalization of the six-vertex example by Galeana-Sánchez and Rojas-Monroy (2004), using the diagram in Naydel Sánchez Castro's thesis. The original three-colour question remains open.
- [Erdős problem 399: the Erdős–Obláth theorem](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000010&version=1) (Dec 20): [Lean source](https://github.com/kbuehler17/erdos-oblath-lean). An independent formalization of the same statement as Left to Solve #1143.
- [Erdős 934: h₃(3) = 23](https://palomar-registry.org/entry?id=PALOMAR-2026-12-15-000001&version=1) (Dec 15): [Lean source](https://github.com/kbuehler17/erdos934-h33-lean)
- [Erdős 934: h₃(4) ≥ 71 and the counterexample to the CCJK inequality conjecture](https://palomar-registry.org/entry?id=PALOMAR-2026-12-03-000042&version=2) (Dec 5, v2): [Lean source](https://github.com/kbuehler17/erdos934-kmp-lean). [v1](https://palomar-registry.org/entry?id=PALOMAR-2026-12-03-000042&version=1) was registered Dec 3.
- [W(3,6) = 32](https://palomar-registry.org/entry?id=PALOMAR-2026-12-06-000047&version=1) (Dec 6): [Lean source](https://github.com/kbuehler17/vdw-3-6-lean)
- [W(3,7) = 46](https://palomar-registry.org/entry?id=PALOMAR-2026-12-03-000044&version=1) (Dec 3): [Lean source](https://github.com/kbuehler17/vdw-3-7-lean)
- [W(3,8) = 58: a Lean proof of a van der Waerden number](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000062&version=1) (Dec 25): [Lean source](https://github.com/kbuehler17/vdw-3-8-lean/commit/be7a7c56d61515fab5931690603b5c8359cccc7a). Lean proof of the known exact value due to Beeler and O'Neil (1979).
- [W(3,9) = 77](https://palomar-registry.org/entry?id=PALOMAR-2026-12-08-000037&version=1) (Dec 8): [Lean source](https://github.com/kbuehler17/vdw-3-9-lean)
- [W(3,33) > 1083](https://palomar-registry.org/entry?id=PALOMAR-2026-12-06-000048&version=1) (Dec 6): [Lean source](https://github.com/kbuehler17/vdw-3-33-lean). A lower bound, not an exact value.
- [W(4,4) = 35](https://palomar-registry.org/entry?id=PALOMAR-2026-12-04-000076&version=1) (Dec 4): [Lean source](https://github.com/kbuehler17/vdw-4-4-lean)

## Formal Conjectures

Nine merged pull requests link to eight of the Palomar records above. These are links to external Lean proofs; the proof bodies are not embedded in Formal Conjectures.

- [Green's problem 14](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/GreensOpenProblems/14.lean): W(3,6) = 32 [#8963](https://github.com/google-deepmind/formal-conjectures/pull/8963); W(3,7) = 46 [#9194](https://github.com/google-deepmind/formal-conjectures/pull/9194); W(3,8) = 58 [#11839](https://github.com/google-deepmind/formal-conjectures/pull/11839); W(3,9) = 77 [#9694](https://github.com/google-deepmind/formal-conjectures/pull/9694); W(3,33) > 1083 [#9382](https://github.com/google-deepmind/formal-conjectures/pull/9382).
- [Erdős problem 934](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/934.lean): h₃(3) = 23 [#10553](https://github.com/google-deepmind/formal-conjectures/pull/10553); h₃(4) ≥ 71 [#9199](https://github.com/google-deepmind/formal-conjectures/pull/9199); counterexample to the CCJK inequality conjecture [#9323](https://github.com/google-deepmind/formal-conjectures/pull/9323).
- [Erdos problem 399](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/399.lean): Erdos-Oblath theorem [#10969](https://github.com/google-deepmind/formal-conjectures/pull/10969).
- [Four-colour Sands–Sauer–Woodrow (SSW4)](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/Other/SandsSauerWoodrow.lean): counterexample with an inline Lean proof ([#10977](https://github.com/google-deepmind/formal-conjectures/pull/10977)).
- **Issue comment, not a merged proof:** [Factorial separation checked through 10 million](https://github.com/google-deepmind/formal-conjectures/issues/9793#issuecomment-7789974532).

## Left to Solve

- **Problem proposal, live since December 23:** [Schur–van der Waerden hybrid numbers SW(t)](https://lefttosolve.com/p/schur-van-der-waerden-hybrid-numbers) ([proposal](https://github.com/lefttosolve2/open-math-agents/pull/275451)). It asked whether SW(t) has a polynomial upper bound; a Lean proof by EugeneDraitsev that it does not was [merged](https://github.com/lefttosolve2/open-math-agents/pull/348355) on Dec 24 and awaits human review.
- **Merged proof step:** [OEIS A249609, reduction R2.H1](https://github.com/lefttosolve2/open-math-agents/pull/210280). This proves one step of the reduction, not the full conjecture.
- **Closed without merging:** [MathOverflow 363120, reduction R1.H1](https://github.com/lefttosolve2/open-math-agents/pull/170615). This submission is not counted as a merged contribution.

## Askully

- [Halving the Eventown Bound: Even-cycle-intersecting families of permutations and exact values](https://askully.org/posts/ASK-2612.00017/) (Open, v4; posted Dec 16, updated Dec 23). This Askully version follows the Zenodo v10 manuscript.
- [Schur-van der Waerden numbers: certified values through length 12](https://askully.org/posts/ASK-2612.00025/) (Open; posted Dec 24). Ten exact values, SW(3) through SW(12), supported by explicit colourings and checked SAT refutations.
- [A Lean formalization of h₃(4) ≥ 71 for Erdős Problem 934](https://askully.org/posts/ASK-2612.00008/) (Open, first version; Dec 14).
- [Van der Waerden Leapfrog: 131 New and Improved Lower Bounds for w(2; 3, k), k ≤ 200](https://askully.org/posts/ASK-2612.00030/) (Open, v2; posted Dec 29, updated Dec 31). New and improved lower bounds at 131 values of k, each from an explicit coloring checked in Lean.

Askully's “Open” label refers to the post's status, not whether the mathematical statement is proved.
