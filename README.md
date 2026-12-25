# Verified Open Math: Master Registry of Undefeated Solutions & Records

**Author:** Pranav Bijwe  
**License:** MIT (`LICENSE`)  
**Last Updated:** December 25, 2026

This repository is the canonical master index of **undefeated, independently verified** resolutions of published open mathematical problems, major partial closures, and certified world-record computational bounds produced in an AI-assisted mathematical discovery and formal-verification workflow on consumer hardware (Apple M5, 16 GB RAM).

Every entry listed below has been audited against published literature (arXiv, OpenAlex, Crossref, Zenodo, Palomar, Hexagon, and GitHub) to verify that **no prior or stronger public result supersedes it**. Earlier benchmark repositories that were predated or subsequently surpassed by stronger public bounds are explicitly excluded from the main registry and documented transparently at the bottom.

---

## Verification Standard

Every repository in this index ships with:
1. A self-contained mathematical proof (`PROOF.md` or formal certificate specification) audited by an adversarial isolated blind referee.
2. Reproducible, zero-trust machine verification (`verify/replay.sh` or standalone exact Python / C++ / SAT / Arb verifiers using exact arithmetic and planted-error negative controls).
3. Standalone, zero-Mathlib **Lean 4** formalizations (zero `sorry`, zero custom axioms, zero `native_decide`, zero compiler warnings on all recent releases).

---

## I. Completely Closed Open Problems (19 Repositories)

Problems whose published open statement has been completely proved or disproved across all parameters.

| # | Problem & Source | Field | Key Result | Repository |
|---:|---|---|---|---|
| 1 | **Jochen Glück, Open Problem `op:dini-normal`** (*J. Math. Anal. Appl.* 551(2), 2025; `arXiv:2409.19768v1`) | Functional Analysis / Ordered Banach Spaces | Complete affirmative resolution (Converse Dini Theorem): every non-normal closed pointed cone admits a **uniformly norm-bounded** increasing weakly convergent net failing norm convergence, resolving Glück's open problem and his $\ell^1$ remark (`28` Lean 4 theorems, exact $\mathbb{Q}$ & `10/10` Red-Beam verifier). | [glueck-converse-dini-normal-cone](https://github.com/pranavbijwe/glueck-converse-dini-normal-cone) |
| 2 | **Peralta & Saavedra, Problem 10.1** (`arXiv:2612.39683v1`, Dec 2026) | Operator Theory / Banach Space Geometry | Proved $\delta(\varepsilon) = 2 - \sqrt{4 - \varepsilon^2}$ is the optimal common UDSP modulus for all $M_n(\mathbb{C})$ ($n \ge 1$) without normality (`45` Lean 4 theorems, exact $\mathbb{Q}(i)$ verifier). | [peralta-saavedra-matrix-udsp-modulus](https://github.com/pranavbijwe/peralta-saavedra-matrix-udsp-modulus) |
| 3 | **Peralta & Saavedra, Problem 10.11** (`arXiv:2612.39683v1`, Dec 2026) | Operator Theory / Functional Analysis | Proved trace class $C_1(H)$ has UDSP for every finite, separable, or non-separable real/complex Hilbert space $H$, plus the sharp real-vs-complex modulus dichotomy (`17` Lean 4 theorems, SymPy/SVD/infinite-shift verifier). | [peralta-saavedra-trace-class-udsp](https://github.com/pranavbijwe/peralta-saavedra-trace-class-udsp) |
| 4 | **Cüneyt Çevik, Problem 7.3 (Unital JB-Algebras)** (`arXiv:2612.38015v1`, Dec 2026) | Operator Algebras / Functional Analysis | Complete characterization: a unital JB-algebra has order-continuous JB-norm iff it is a finite direct sum of finite-dimensional simple JB-algebras and spin factors (`45` Lean 4 theorems, `19/19` exact $\mathbb{Q}$ & Red-Beam checks). | [cevik-jb-algebras-order-continuous-norm](https://github.com/pranavbijwe/cevik-jb-algebras-order-continuous-norm) |
| 5 | **Hanlon, Moon, & Park, Conjecture 6.3** (`arXiv:2612.37901v1`, Dec 2026) | Algebraic Combinatorics / Lie Homology | Proved every cycle $C_n$ ($n \ge 3$) is granular via an explicit splitting of the Chevalley–Eilenberg complex (`68` Lean 4 theorems, exact $\mathbb{Q}$ verifier). | [hanlon-moon-park-cycles-granular](https://github.com/pranavbijwe/hanlon-moon-park-cycles-granular) |
| 6 | **Brendle, Lacaze-Masmonteil, & Ueckerdt, Question 7.3** (`arXiv:2612.35905v1`, Dec 2026) | Graph Theory / Pursuit-Evasion | Proved the ratios $cc(G)/c(G)$ of attacking-robber to classical cop numbers are dense in $[1, 2]$ via a 2-edge bridge construction (`11` Lean 4 theorems, `49/49` exact retrograde-BFS & 1,754-vertex $G_4$ checks). | [brendle-cops-attacking-robbers-dense-ratios](https://github.com/pranavbijwe/brendle-cops-attacking-robbers-dense-ratios) |
| 7 | **Páles & Szostok, Remark after Thm. 14** (*Crelle* 2025) | Real Analysis / Moment Inequalities | Complete classification: moment positivity is necessary on unbounded-below intervals iff $n - m \le 2$ (`20` Lean 4 theorems). | [pales-szostok-crelle-unbounded-classification](https://github.com/pranavbijwe/pales-szostok-crelle-unbounded-classification) |
| 8 | **Zsolt Páles, Aczél100 Problem 1** (*Aequationes Math.*, Dec 2025) | Functional Equations / Means | Disproved Gini-mean separation on bounded intervals via closed-form trigonometric counterexample, strict disjoint-interval strengthening, and Schwarzian derivative obstruction. | [pales-aczel100-gini-separation](https://github.com/pranavbijwe/pales-aczel100-gini-separation) |
| 9 | **Álvaro Gutiérrez Cáceres, BCC 30.12** (2024 / RMM 2026) | Metric Geometry / Combinatorial Games | Proved sharp $n + 1$ non-adaptive turns for sphere-distance min-oracle geolocation in every dimension $n \ge 1$. | [bcc30-12-geoguessr-sharp](https://github.com/pranavbijwe/bcc30-12-geoguessr-sharp) |
| 10 | **Xandru Mifsud, BCC 30.17** (`arXiv:2401.02315v3`) | Graph Theory / Flip Sequences | Proved the exact formula $q(k) = \lfloor(k - 1)/3\rfloor$ for all $k \ge 4$ with sharpened bound and matching strong-product construction. | [mifsud-flip-sequence-exact](https://github.com/pranavbijwe/mifsud-flip-sequence-exact) |
| 11 | **Barczy & Páles, Remark 2.2(i)** (`arXiv:2510.03715v1`) | Matrix Analysis | Disproved Remark 2.2(i) via an explicit strictly positive rank-2 doubly stochastic $3 \times 3$ matrix (`21` Lean 4 theorems). | [barczy-pales-rank2-counterexample](https://github.com/pranavbijwe/barczy-pales-rank2-counterexample) |
| 12 | **Yaqubi & Mirzavaziri, Open Question 1** (`arXiv:2612.39302v1`, Dec 2026) | Algebraic Graph Theory | Proved the open question and strengthened it to all real $t_0 \in \mathbb{R} \setminus \{0, 1, -1\}$ (`103` Lean 4 theorems). | [yaqubi-mirzavaziri-eulerian-block-graphs](https://github.com/pranavbijwe/yaqubi-mirzavaziri-eulerian-block-graphs) |
| 13 | **Dawn & Saloni, Conjecture B** (`arXiv:2612.35244v1`, Dec 2026) | Commutative Algebra | Realized every Castelnuovo–Mumford regularity gap $\mathrm{reg}\,R(I) - \mathrm{reg}\,F(I) = r$ for all $r \ge 0$ (`81` Lean 4 theorems). | [dawn-saloni-monomial-regularity-gap](https://github.com/pranavbijwe/dawn-saloni-monomial-regularity-gap) |
| 14 | **Hayat & Khan, Problem 5.1** (`arXiv:2612.32925v1`, Dec 2026) | Spectral Graph Theory | Proved $K_{2,4}$ is the unique connected tricyclic graph with 3 distinct distance eigenvalues (`38` Lean 4 theorems + 4,037,797-graph census). | [hayat-khan-tricyclic-distance-eigenvalues](https://github.com/pranavbijwe/hayat-khan-tricyclic-distance-eigenvalues) |
| 15 | **Kaygorodov, Khudoyberdiyev, & Yusupov, Conj. 6** (`arXiv:2612.38449v1`, Dec 2026) | Non-Associative Algebras | Proved the exact bound $U(2) = 4$ (`23` Lean 4 theorems). | [kaygorodov-u2-equals-4-proof](https://github.com/pranavbijwe/kaygorodov-u2-equals-4-proof) |
| 16 | **Kaygorodov et al., Conj. 7** (`arXiv:2612.38449v1`, Dec 2026) | Non-Associative Algebras | Constructed a universal strict magma embedding for all $n \ge 1$ (`96` Lean 4 theorems). | [kaygorodov-strict-magma-embedding](https://github.com/pranavbijwe/kaygorodov-strict-magma-embedding) |
| 17 | **Kaygorodov et al., Conj. 2 (Part 1)** (`arXiv:2612.38449v1`, Dec 2026) | Non-Associative Algebras | Proved $N_q(n) = n + 1$ for all $n \ge 4$ (`91` Lean 4 theorems). | [kaygorodov-conj2-nq-part1-proof](https://github.com/pranavbijwe/kaygorodov-conj2-nq-part1-proof) |
| 18 | **Kaygorodov et al., Conj. 5** (`arXiv:2612.38449v1`, Dec 2026) | Non-Associative Algebras | Proved every positive integer $k \ge 1$ occurs as the number of multiplicative bases $N(A)$ (`105` Lean 4 theorems). | [kaygorodov-conj5-exact-k-bases](https://github.com/pranavbijwe/kaygorodov-conj5-exact-k-bases) |
| 19 | **Kaygorodov et al., Conj. 9** (`arXiv:2612.38449v1`, Dec 2026) | Non-Associative Algebras | Disproved the degeneration conjecture under both readings (`163` Lean 4 theorems). | [kaygorodov-conj9-degeneration-disproof](https://github.com/pranavbijwe/kaygorodov-conj9-degeneration-disproof) |

---

## II. Major Partial Closures of Open Conjectures (3 Repositories)

Complete resolutions of major infinite families or natural open base cases of published conjectures.

| # | Problem & Source | Field | Key Result | Repository |
|---:|---|---|---|---|
| 1 | **Asier Calbet, BCC 30.4** (*European J. Combin.* 2024) | Extremal Combinatorics | Proved the Bollobás Two Families Conjecture for the entire infinite family $a = 4$, $b \ge 4$, including a self-contained proof of the symmetric Bollobás Equality Theorem. | [calbet-two-families-a4](https://github.com/pranavbijwe/calbet-two-families-a4) |
| 2 | **Kling, Lundqvist, Mohammadi, & Orth** (`arXiv:2612.36742v1`, Dec 2026) | Commutative Algebra | Proved `conj:first_variables_enough` for all $n = 3$ (`20` Lean 4 theorems + exact $\mathbb{Z}$-determinant verifier). | [kling-macaulay-n3-proof](https://github.com/pranavbijwe/kling-macaulay-n3-proof) |
| 3 | **Kaygorodov et al., Conj. 8 (idempotent case)** (`arXiv:2612.38449v1`, Dec 2026) | Non-Associative Algebras | Proved multiplicative-basis cancellation for the open $\dim A = 2$, $D = \mathbb{C}e$ ($e^2 = e$) case (`8` Lean 4 theorems). | [kaygorodov-cancel-dim2-idempotent](https://github.com/pranavbijwe/kaygorodov-cancel-dim2-idempotent) |

---

## III. Undefeated World Records & Exact Boundary Extensions (8 Repositories)

Certified improvements over the strongest known published records on classic open problems.

| # | Problem & Source | Field | Undefeated Certified Result | Repository |
|---:|---|---|---|---|
| 1 | **Bressan's Fire Confinement Problem** (Alberto Bressan, \$500 Prize Problem) | PDE / Geometric Control | Unconditional computer-assisted lower bound $\Lambda \ge 833/500 = 1.6660$ (improving Bressan's `1.6625`), verified with 256-bit Arb, 256-bit `mpmath.iv`, exact BV dual multiplier, and `20` Lean 4 theorems. | [bressan-fire-confinement-record](https://github.com/pranavbijwe/bressan-fire-confinement-record) |
| 2 | **Moser's Proper-Motion SE(2) Worm Problem** (Leo Moser, 1966) | Discrete Geometry | Certified exact rational hexagon upper bound $M_S < 0.248489$ (`0.2484889998693432`), improving Tomás Correia's Dec 19, 2026 Zenodo record (`0.248489999505`), with `142,786` zero-float leaves and `15` Lean 4 geometry theorems. | [moser-worm-se2-record](https://github.com/pranavbijwe/moser-worm-se2-record) |
| 3 | **Moser's Cube Problem (1966)** (Erdős #185 / OEIS A003142) | Geometric Ramsey Theory | Certified 9-dimension sweep ($n = 8\text{--}16$) beating all Polymath1 (2010) records (`+6` to `+350`), with 95.3B-line C++20 replay and `18` Lean 4 kernel theorems. | [moser-cube-records](https://github.com/pranavbijwe/moser-cube-records) |
| 4 | **Wanless, BCC 22.26** (OEIS A191425) | Combinatorial Matrix Theory | Exact new sequence terms $M(9) = 48$, $M(10) = 72$, $M(11) = 128$ (max $\lvert\det\rvert = \mathrm{per}$ over $\{0,1\}$-matrices) via C++17 exhaustive search, Python verifier, and Lean 4 formalization. | [det-eq-per-records](https://github.com/pranavbijwe/det-eq-per-records) |
| 5 | **Thomassen's Longest Cycle Chord Conjecture** (1976) | Graph Theory | Proved for all 3-connected graphs on $n \le 25$ vertices via contraction reduction, Lean 4 core lemmas, and 127/127 dual-SAT CEGAR verification. | [thomassen-chord-n25-proof](https://github.com/pranavbijwe/thomassen-chord-n25-proof) |
| 6 | **Chen–Chvátal Conjecture** (2008) | Metric Geometry | Proved for all $n \le 11$ (including pseudometric betweenness) via Lean 4 soundness formalization and 3-solver SAT consensus. | [chen-chvatal-n11-proof](https://github.com/pranavbijwe/chen-chvatal-n11-proof) |
| 7 | **Graham Farr, BCC 22.4** (Squared Latin Squares) | Combinatorial Designs | Proved exact non-existence of squared Latin squares for all $1 \le n \le 59$ via Lean 4 formalization and 677,708 exact integer certificates. | [squared-latin-squares-bound](https://github.com/pranavbijwe/squared-latin-squares-bound) |
| 8 | **Single-Deletion Multiset Codes** | Coding Theory | Certified bounds $1768 \le M(11, 7) \le 1769$ and $M(10, 7) \le 1161$ with exact Python checks and Lean 4 lemmas. | [multiset-deletion-11-7](https://github.com/pranavbijwe/multiset-deletion-11-7) |

---

## Explicitly Excluded / Superseded Earlier Benchmarks

For full transparency, the following five early repositories (December 17, 2026) improved upon specific arXiv preprints but are **intentionally excluded** from the undefeated registry above because stronger public bounds predate or supersede them:

- `ramsey-multiplicity-c5-record` — Stronger public $c_5$ bounds predated the repository.
- `kissing-numbers-d51-61-records` — Earlier public bounds by `alexlegeartis` are stronger.
- `sidon-f2-17-record` — Yassir Essai reported a larger 288-element Sidon set in $\mathbb{F}_2^{17}$ on December 7, 2026.
- `turan-k43-erdos500-record` — Lidický and Volec previously reported the stronger bound $0.557522$.
- `moser-worm-record` — Improved Ethan Keller's $\mathrm{E}(2)$ bound (`0.246332` to `0.246134`) on December 17, 2026, but Tomás Correia published the stronger $\mathrm{E}(2)$ bound `0.243900` on December 19, 2026 (`doi:10.5281/zenodo.25421571`). Our undefeated proper-motion $\mathrm{SE}(2)$ record (`0.248488999869 < 0.248489`) is listed in Section III as [moser-worm-se2-record](https://github.com/pranavbijwe/moser-worm-se2-record).

---

## Transparent AI Disclosure

All results in this registry were produced under the direction of sole human author **Pranav Bijwe** using an AI-assisted mathematical research and formal-verification harness orchestrated by **Gemini 4 Neon** (problem vetting, anti-collision auditing, proof strategy, adversarial 5-gate blind referee verification, and release auditing) together with **DeepSeek** (exploratory search, proof drafting, exact verification scripts, and standalone Lean 4 formalizations). Every mathematical claim is backed by independently runnable exact verifiers and/or zero-Mathlib Lean 4 formalizations.
