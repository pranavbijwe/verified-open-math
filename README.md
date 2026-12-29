# Verified Open Math: Master Registry of Undefeated Solutions & Records

**Author:** Pranav Bijwe  
**License:** MIT (`LICENSE`)  
**Last Updated:** December 29, 2026

This repository is the canonical master index of **44 undefeated, independently verified** mathematical results — **30 completely closed open problems**, **6 major partial closures**, and **8 certified world records & exact boundary extensions** — produced in an AI-assisted mathematical discovery and formal-verification workflow on a single consumer laptop (Apple M5, 16 GB RAM).

Entries are organized by **mathematical prominence, venue prestige, and broad significance**, with flagship breakthroughs on classic problems and top-tier journals highlighted first and narrower specialist resolutions cataloged below.

Every entry has been audited against published literature (arXiv, Crossref, OpenAlex, DataCite/Zenodo, Palomar, Hexagon, TruReturing, and GitHub) to verify that **no prior or stronger public result supersedes it**. Earlier benchmark repositories that were predated or later surpassed are explicitly excluded and documented transparently at the bottom.

---

## Verification Standard

Every repository in this registry ships with:
1. **Adversarial Blind Referee Audit:** A self-contained proof (`PROOF.md`) or certificate specification vetted by an isolated blind skeptical referee against primary TeX sources and prior literature.
2. **Zero-Trust Machine Replay:** Standalone exact verifiers (`verify/replay.sh` using exact integer/rational arithmetic, interval arithmetic via 256-bit Arb, or SAT certificates) with planted-error ("Red-Beam") negative controls.
3. **Standalone Lean 4 Core-Lemma Formalizations:** Zero-Mathlib Lean 4 kernel proofs (zero `sorry`, zero custom axioms, zero `native_decide`, zero compiler warnings on all recent releases) formalizing the core algebraic, combinatorial, or certificate-checking pillars. Each repository's `README.md` includes an explicit **Scope of Lean 4 Formalization** section distinguishing what is formally kernel-checked in Lean 4 from what is proved in `PROOF.md` or checked by the exact computational verifier.

---

## I. Flagship Highlights: Classic Problems & Top-Tier Journals (18 Repositories)

Headline resolutions of published open problems in flagship journals (*Adv. Math.*, *Trans. AMS*, *Israel J. Math.*, *DCG*, *SIMAX*, *JCTB*, *Proc. AMS*, *Mathematika*, *Combinatorial Theory*, *JMAA*, *Crelle*) and undefeated certified records on iconic multi-decade open problems (Erdős, Moser, Bressan).

### 1. Realizability of Totally Nonnegative Matrices by Wupho Posets (*Adv. Math.* 2026) — *Complete Finite-vs-Infinite Dichotomy*
- **Source:** Petter Brändén & Leonardo Saud Maia Leite, Section 5, Problem `TNTUTNP`, *Advances in Mathematics* **487** (2026), 110760 (`DOI: 10.1016/j.aim.2025.110760`, `arXiv:2412.06595v3`)
- **In plain terms:** In a weak upper homogeneous (wupho) poset, every element at the same level has the same number of elements above it at every higher level, forming a triangular matrix of upper counts $\overline{R}(P)$. Brändén and Saud Maia Leite asked whether every totally nonnegative, row-nonincreasing integer matrix arises from a wupho poset.
- **Result:** Complete sharp dichotomy across all $`N \in \mathbb{N} \cup \{\infty\}`$ — for **finite $`N`$**, the answer is **YES** (characterized completely by row monotonicity alone; total nonnegativity is unnecessary, while multiple minima are provably required); for **infinite $`N = \infty`$**, the answer is **NO even under total nonnegativity**, witnessed by the explicit infinite $\mathrm{TN}$ matrix with rows $[1], [2,1], [3,2,1], [3,2,2,1], \ldots$ via a 3-line Whitney bidiagonal $\mathrm{TN}$ reduction and a stabilizing-pair pigeonhole proof.
- **Verification:** `41` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, certifying abstract row-monotonicity, explicit 24-element $`\mathrm{TN}`$ and 6-element non-$`\mathrm{TN}`$ posets, general Whitney bidiagonal identity for all $`n,k`$, and the stabilizing-pair contradiction), exact verifier (`16/16` adversarial + `120/120` random matrices, all `48,619` Bareiss minors up to $`9 \times 9`$, CP-SAT $`R^{(4)}/R^{(5)}`$ diagnostics, `11/11` Red-Beam controls).
- **Repository:** [branden-leite-wupho-tn-dichotomy](https://github.com/pranavbijwe/branden-leite-wupho-tn-dichotomy)

### 2. Isoperimetric Periodic Double Tilings of the Plane (*Trans. AMS*) — *Complete Negative Resolution*
- **Source:** Francesco Nobili, Matteo Novaga, & Emanuele Paolini, Section 4.1, Problem 4.1 (`prob:G exists`), *Transactions of the American Mathematical Society* (`DOI: 10.1090/tran/9629`, `arXiv:2502.08396v3`)
- **In plain terms:** When partitioning the plane periodically into two repeating shapes of areas $`x`$ and $`1 - x`$ with minimal boundary length, only three combinatorial patterns can win: `(3; 9)`, `(4; 8)`, and `(6; 6)`. Nobili, Novaga, and Paolini asked whether there exists any planar lattice $`G`$ for which `(4; 8)` is never optimal at any area fraction $`x`$.
- **Result:** Complete negative resolution (answer: **NO**) — proved that for *every* unit-covolume planar lattice $`G_\tau`$ in the Gauss fundamental domain, an explicit valid non-overlapping `(4; 8)` periodic 2-tiling at $`x = 1/(4H)`$ strictly beats universal lower bounds for all `(3; 9)` and `(6; 6)` tilings.
- **Verification:** `30` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, certifying universal `(3; 9)` and `(6; 6)` quadratic-form sublattice lower bounds across all 7 Gauss-reduced cases and the swap inequality), 256-bit pure-`arb` Krawczyk cover (`100` cusp + `703` compact boxes, `min_margin = 0.167553 > 0`), 50-digit 2D tile reconstruction up to $`H = 1000`$ (area error $`1.3 \times 10^{-81}`$), and `9/9` Red-Beam controls.
- **Repository:** [nobili-novaga-paolini-double-tilings](https://github.com/pranavbijwe/nobili-novaga-paolini-double-tilings)

### 3. Forbidden Missing-Face Gap for Neighborly $`2k`$-Spheres (*Israel J. Math.* 2026) — *Part 1 Complete & Neighborly 4-Spheres Characterized*
- **Source:** Isabella Novik & Hailun Zheng, Section 6, Conjecture `conj:m_{k+1} not equal to max minus 1` (Part 1), *Israel Journal of Mathematics* (to appear 2026, `arXiv:2505.20699v2`)
- **In plain terms:** A neighborly $`2k`$-sphere on $`n`$ vertices can have at most $`\binom{n - k - 3}{k}`$ missing $`(k + 1)`$-faces. Novik and Zheng proved that the value one below the maximum never occurs for $`k = 2`$ (neighborly $`4`$-spheres) only conditionally, and conjectured this forbidden gap persists for all $`k \ge 2`$.
- **Result:** Completely proved Part 1 for **every $`k \ge 2`$ and every $`n \ge 2k + 2`$**: $`m_{k+1}(\Delta) \ne \binom{n - k - 3}{k} - 1`$ for every neighborly $`2k`$-sphere $`\Delta`$, via a skew-symmetric commutator block reduction (`rank T = 1` forces every block $`T_{ij} = 0`$, hence $`T = 0`$) paired with the Hard Lefschetz $`\mathbb{F}_2(t) \to \mathbb{Q}`$ WLP lift. Combined with Novik–Zheng's realizability theorem, this **completely characterizes the $`m`$-vectors of neighborly $`4`$-spheres on $`n \ge 9`$ vertices** (Part 2 realizability for $`k \ge 3`$ remains open). Also proves sharpness of WLP and characteristic hypotheses via explicit $`N = 5`$ Perazzo and $`N = 13`$ ($`e = 1`$) rational counterexamples.
- **Verification:** `20` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, certifying the general rank-1 exclusion theorem for arbitrary $`m \times d \times d`$ skew-symmetric block tuples and Pascal/Macaulay identities), exact $`\mathbb{Q}`$ verifier across `56` compressed Artinian Gorenstein algebras + `5` end-to-end simplicial spheres + `8/8` Red-Beam controls.
- **Repository:** [novik-zheng-neighborly-missing-gap](https://github.com/pranavbijwe/novik-zheng-neighborly-missing-gap)

### 4. Non-Isostatic 2-Triangulations on the Moment Curve in $`\mathbb{R}^4`$ (*DCG* 2025) — *Complete Disproof*
- **Source:** Luis Crespo Ruiz & Francisco Santos, Conjecture `conj:rigid-k=2`, *Discrete & Computational Geometry* **73** (2025), 973–1015 (`DOI: 10.1007/s00454-024-00698-y`, `arXiv:2212.14265v2`)
- **In plain terms:** Every planar triangulation on $`n`$ vertices is minimally rigid (isostatic) in $`\mathbb{R}^2`$ regardless of point positions in general position. Crespo Ruiz and Santos conjectured that every $`2`$-triangulation of an $`n`$-gon is similarly isostatic for *every* choice of $`n`$ distinct points along the moment curve $`(t, t^2, t^3, t^4)`$ in $`\mathbb{R}^4`$.
- **Result:** Complete negative resolution at $`n = 10`$ via an explicit `30`-edge $`2`$-triangulation circuit $`T`$ (`0/4,060` $`3`$-crossings, `15/15` maximal) realized at $`t_i(\gamma)`$ where $`\gamma \approx 23.6890866 \in (23, 24)`$ is the unique positive root of $`Q(G) = 12G^5 - 244G^4 - 905G^3 - 1134G^2 - 594G - 108`$. Proved by two independent methods: exact rank `29 < 30` with primitive $`\mathbb{Z}[G]^{30}`$ equilibrium self-stresses (`30/30` nonzero entries) over $`\mathbb{Q}(\gamma)`$ on all three rigidity matrices ($`R, P_4, C_4`$), and a zero-field Bareiss IVT sign flip $`\det \widetilde{R}(23) < 0 < \det \widetilde{R}(24)`$ (while generic isostaticity remains open and holds at $`G = 1, 23, 24`$).
- **Verification:** `21` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, kernel-checking all `30` edges, `0` $`3`$-crossings, maximality, $`Q(23) < 0 < Q(24)`$, and $`\omega_R^T R \equiv 0 \pmod{Q}`$ on all `40` columns), exact SymPy/$`\mathbb{Q}(\gamma)`$ & Bareiss verifier, 65-digit SVD ($`\sigma_{30} = 7.31 \times 10^{-60}`$), and `7/7` Red-Beam controls.
- **Repository:** [crespo-santos-2triangulation-moment-curve-counterexample](https://github.com/pranavbijwe/crespo-santos-2triangulation-moment-curve-counterexample)

### 5. Injectivity Radius of the Stiefel Manifold (*SIMAX* 2025) — *Complete Analytic Disproof ($`\beta > 2`$)*
- **Source:** P.-A. Absil & Simon Mataigne, Conjecture 8.1 (`conj:inj`), *SIAM Journal on Matrix Analysis and Applications (SIMAX)* **46**(2) (2025) (`DOI: 10.1137/24M1644808`, `arXiv:2403.02079v3`)
- **In plain terms:** The Stiefel manifold $`\mathrm{St}(n, p)`$ of orthonormal $`p`$-frames in $`\mathbb{R}^n`$ carries a one-parameter family of Riemannian metrics $`g_\beta`$ interpolating between the canonical ($`\beta = 1/2`$) and Euclidean ($`\beta = 1`$) metrics. Absil and Mataigne conjectured that the injectivity radius equals $`\pi`$ for all $`\beta \ge 1`$.
- **Result:** Complete analytic disproof for **every $`\beta > 2`$ and every $`2 \le p \le n - 1`$**, via **three independent proofs**: (i) Duhamel singularity of $`D\mathrm{Exp}_I(t_A \xi)`$ at $`t_A = \pi\sqrt{2/\beta} < \pi`$; (ii) direct Euler–Lagrange / parallel-frame Jacobi harmonic oscillator $`\ddot{W}_1 + (\beta/2) W_1 = 0`$ (proving $`t_A`$ is the exact first conjugate point with multiplicity $`2(n - p)`$, cross-checked via Milnor curvature on $`\mathrm{St}_\beta(3, 2) \cong \mathrm{SO}(3)`$); and (iii) an elementary finite shorter-geodesic witness with exact squared length deficit $`L(\tilde\gamma)^2 - t^2 = -\frac{2\beta}{2\beta - 1}(t - t_A)^2 < 0`$ for all $`t \in (t_A, \pi]`$. Combined with Ma–Zhang (Dec 2026), this pins down the exact value $`\mathrm{inj}(\mathrm{St}_\beta(n, n-1)) = \mathrm{conj}(\mathrm{St}_\beta(n, n-1)) = \pi\sqrt{2/\beta}`$ for all $`n \ge 3, \beta > 2`$.
- **Verification:** `35` standalone zero-Mathlib Lean 4 core-lemma theorems (`0` warnings, `0` `native_decide`, certifying the exact shorter-geodesic deficit identity, Milnor curvature identities, and harmonic-oscillator algebra; exact scope documented in README), `76`-check exact SymPy + 80-digit `mpmath` verifier (`4` positive + `8` Red-Beam controls).
- **Repository:** [absil-mataigne-stiefel-injectivity-disproof](https://github.com/pranavbijwe/absil-mataigne-stiefel-injectivity-disproof)

### 6. Fisher Information of Centered Gaussian Scale Mixtures (*Mathematika* 2024) — *Complete Disproof & Exact Threshold*
- **Source:** Alexandros Eskenazis & Lampros Gavalakis, Section 1.1, Question `q:fi`, *Mathematika* **70**(2) (2024), e12246 (`DOI: 10.1112/mtk.12246`, `arXiv:2308.15997v3`)
- **In plain terms:** When forming a unit-norm linear combination $`S_a = \sum a_i X_i`$ of i.i.d. centered Gaussian scale mixtures $`X_i = \sqrt{V_i} Z_i`$, does the equal-weight diagonal $`a = (1/\sqrt{n}, \ldots, 1/\sqrt{n})`$ universally minimize Fisher information $`I(S_a)`$ (or is $`I(S_a)`$ Schur-convex in $`(a_1^2, \ldots, a_n^2)`$)?
- **Result:** Complete negative resolution — for equiprobable $`V \in \{1, 1000\}`$, $`I(S_{1/50}) = 0.136542 < I(S_{1/2}) = 0.161110 < I(S_0) = 0.415953`$ with $`g''(1/2) = -0.092978 < 0`$, proving the diagonal is a **strict local maximum** (whereas for $`M = 2`$, $`g''(1/2) = +0.040023 > 0`$ and the diagonal wins). Hence no universal unit vector $`a \in S^{n-1}`$ minimizes $`I(S_a)`$, refuting diagonal optimality, coordinate optimality, and Schur-convexity; also certifies the exact critical sign-change threshold $`M_* \in [67.3416200057, 67.3416203707]`$ and persistence under smooth positive perturbations.
- **Verification:** `23` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, certifying exact 4-component mixture variance invariance, $`t \leftrightarrow 1 - t`$ symmetry, the general 4-term Titu/Cauchy–Schwarz inequality for the tail bound, and rational interval separations), dual-engine 256-bit `mpmath.iv` + `flint.arb` verifier (`1.39 s`), and `7/7` Red-Beam controls.
- **Repository:** [eskenazis-gavalakis-fisher-mixture-counterexample](https://github.com/pranavbijwe/eskenazis-gavalakis-fisher-mixture-counterexample)

### 7. Unbounded Periodic Chromatic Number at $`\chi = 3`$ (*Combinatorial Theory* 2025) — *Complete Disproof*
- **Source:** Tara Abrishami, Louis Esperet, Ugo Giocanti, Matthias Hamann, Paul Knappe, & Rögnvaldur G. Möller, Section 4.1, Problem `pro:pc2`, *Combinatorial Theory* **5**(4) (2025), #5 (`DOI: 10.5070/C65465671`, `arXiv:2411.01951v3`)
- **In plain terms:** A periodic coloring of a quasi-transitive infinite graph is a proper coloring preserved by a quasi-transitive subgroup of automorphisms. Abrishami et al. constructed a graph with $`\chi = 3`$ and $`\chi_{\mathrm{per}} = 4`$ and asked whether $`\chi_{\mathrm{per}}(G)`$ is bounded by some function $`f(\chi(G))`$ for all connected locally finite quasi-transitive graphs.
- **Result:** Complete negative resolution — replacing the vertices of the directed 3-regular tree $`\vec{T}_3`$ with crown-cone gadgets $`H_n = \mathrm{cone}(K_{n,n} - M)`$ yields, for every $`n \ge 3`$, an explicit connected locally finite quasi-transitive graph $`G_n`$ with $`\chi(G_n) = 3`$ and exact periodic chromatic number $`\chi_{\mathrm{per}}(G_n) = n + 1`$ (with $`n = 3`$ recovering the paper's $`W_7`$ gadget), proved via equidistant-height port swaps and an exact $`\mathbb{Z}/2\mathbb{Z}`$-cocycle homomorphism $`\mathrm{Aut}(\vec{T}_3) \hookrightarrow \mathrm{Aut}(G_n, c)`$.
- **Verification:** `23` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, proving proper 3-coloring, strict degree separation, the general rigid-swap and $`K_{n+1}`$ pigeonhole lower bound, and the $`\mathbb{Z}/2\mathbb{Z}`$-cocycle lift law for all $`n \ge 3`$), exact Python verifier across $`n = 3, 4, 5, 6`$ (`85/85` checks, `0.06 s`), and `7/7` Red-Beam controls.
- **Repository:** [abrishami-esperet-periodic-coloring-unbounded](https://github.com/pranavbijwe/abrishami-esperet-periodic-coloring-unbounded)

### 8. Sharp Khintchine Constants for Martingales (*Proc. AMS* 2026) — *Complete Disproof*
- **Source:** Grigori A. Karagulyan, Section 5, Problem 1 & Inequality (1.14), *Proceedings of the American Mathematical Society* **154** (2026), 267–281 (`DOI: 10.1090/proc/17420`, `arXiv:2401.16153v1`)
- **In plain terms:** For $p \ge 3$, classical Khintchine inequalities for martingales and Haar sums are sharpest at the Gaussian constant $B_p = \lVert Z \rVert_p$. Karagulyan proved that Haar sums attain the universal martingale constant $A_p$ for all $p > 2$ and asked whether the Gaussian constant $B_p$ still holds across the gap $2 < p < 3$.
- **Result:** Complete negative resolution — constructed an explicit 4-level mean-zero rational Haar martingale (`16` dyadic leaves) with $\lVert S(M) \rVert_\infty^2 = 2499992003/2500000000 < 1$ that strictly violates (1.14) and its general martingale counterpart (1.13) at $p = 21/10$ by $\lVert M \rVert_p^p - B_p^p \lVert S(M) \rVert_\infty^p \ge 0.0003525692559411823 > 0$ (and across $p \in [2.01, 2.13]$, while obeying (1.14) at $p = 2, 3, 4, 6$), proving $A_p = A_p(\mathrm{Haar}) > B_p$ in $2 < p < 3$.
- **Verification:** `36` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, certifying all 16 leaves, Parseval, $\lVert S(M) \rVert_\infty < 1$, exact integer 10th-power lower bound $\lVert M \rVert_{21/10}^{21/10} \ge 1.03869925$, and $p = 2, 4$ controls), 256-bit `mpmath.iv` certification, and `7/7` Red-Beam controls.
- **Repository:** [karagulyan-haar-khintchine-counterexample](https://github.com/pranavbijwe/karagulyan-haar-khintchine-counterexample)

### 9. Complex Anisotropic Littlewood & Steinhaus Threshold (*Proc. AMS* 2025) — *Exact Threshold & Region CII Subregion*
- **Source:** N. Caro-Montoya, D. Núñez-Alarcón, & D. Serrano-Rodríguez, Section 1, Problem 2, *Proceedings of the American Mathematical Society* **153** (2025), 5053–5067 (`DOI: 10.1090/proc/17367`, `arXiv:2407.06804v3`)
- **In plain terms:** Littlewood's $`4/3`$ inequality bounds bilinear forms by mixed $`\ell_a, \ell_b`$ norms. In the complex setting, Caro-Montoya et al. left open the sharp constants $`\mathsf{L}^{\mathbb{C}}_{a,b}`$ across Region $`\mathsf{CII}`$ ($`1 < 1/a + 1/b \le 3/2`$) and the Steinhaus Khintchine constants $`\mathsf{S}_r`$ for $`r > 2`$.
- **Result:** Proved the exact sharp Steinhaus threshold $`\mathsf{S}_r = 1 \iff r \ge \rho = \ln 2 / \ln(4/\pi) \approx 2.86940859`$, and by Proposition 2.4 interpolation established $`\mathsf{L}^{\mathbb{C}}_{a,b} = 1`$ on the entire new exact subregion $`1 < 1/a + 1/b \le 1 + 1/\rho \approx 1.34850387`$ of Region $`\mathsf{CII}`$ (with the complementary strip $`1 + 1/\rho < 1/a + 1/b \le 3/2`$ remaining open).
- **Verification:** `26` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`, kernel-checking the pentagon convex-hull geometry, quartic small $`x`$ proof, and exact $`\pi`$ power bounds), 256-bit `mpmath.iv` AGM/convexity certification, Bessel $`J_0`$ cross-check, and `7/7` Red-Beam controls.
- **Repository:** [caromontoya-steinhaus-littlewood-region](https://github.com/pranavbijwe/caromontoya-steinhaus-littlewood-region)

### 10. Oriented Hamilton Paths in Digraphs (*JCTB* Oct 2026) — *Counterexample & Classification*
- **Source:** Louis DeBiasio & Andrew Treglown, Section 4, Problem 4.3, *Journal of Combinatorial Theory, Series B* **183** (2026) (`DOI: 10.1016/j.jctb.2026.10.004`, `arXiv:2505.09793v2`)
- **In plain terms:** DeBiasio and Treglown asked whether every $n$-vertex digraph with minimum total degree $\delta(G) \ge n - 1$ contains every possible orientation of a Hamilton path, except for one known family $F_{2m+1}$ and Grünbaum's three exceptional tournaments ($n = 3, 5, 7$).
- **Result:** Strictly disproved the universal statement ("For all $n \ge 2$") via the extremal 7-vertex digraph $G_7 = C_3[\overline{K}_2, \overline{K}_2, \overline{K}_2] + z$ (with universal bidirectional vertex $z$), backed by a 10-line computer-free proof. $G_7$ satisfies both $\delta(G_7) = 6 = n - 1$ and stronger semi-degree $\delta^0(G_7) = 3$, misses strictly the two anti-directed Hamilton paths (`62/64` orientations present), is edge-minimal and edge-maximal, and completes the exact 3-class classification $\{F_7, G_7, QR_7\}$ at $n = 7$. (The cases of even $n$ and sufficiently large $n$ remain open.)
- **Verification:** `42` standalone zero-Mathlib Lean 4 theorems (`0` warnings, `0` `native_decide`), exhaustive $7! \times 2^6$ exact verifier + `9/9` Red-Beam controls.
- **Repository:** [debiasio-treglown-jctb-g7-counterexample](https://github.com/pranavbijwe/debiasio-treglown-jctb-g7-counterexample)

### 11. Failure of Neumann Domain Monotonicity (*Proc. AMS* 2025) — *Complete Resolution*
- **Source:** Pedro Freitas & James B. Kennedy, Section 5, Question 5.5, *Proceedings of the American Mathematical Society* **153** (2025), 5315–5328 (`DOI: 10.1090/proc/17394`, `arXiv:2307.06593v2`)
- **In plain terms:** For Dirichlet (clamped-drum) eigenvalues, enlarging a drum always lowers its pitches: $\lambda_k(\Omega_2) \le \lambda_k(\Omega_1)$. For Neumann (free-boundary) eigenvalues, monotonicity fails, so Freitas and Kennedy asked whether the worst-case ratio $\beta_{k,d} = \inf\{\mu_k(\Omega_1)/\mu_k(\Omega_2)\}$ stays strictly positive when the inner domain $\Omega_1 \subset \Omega_2$ is convex and $\Omega_2$ is any bounded Lipschitz domain.
- **Result:** Complete negative resolution — proved $\beta_{k,d} = 0$ for every integer $k \ge 1$ and every dimension $d \ge 2$ (contrasting with $\beta_{k,1} = 1$) via an explicit narrowing exponential double-trumpet $\Omega_2(M,\varepsilon) \supset \Omega_1$ achieving $\mu_k(\Omega_1)/\mu_k(\Omega_2) \le 2k^2\pi^2/M^2 \to 0$.
- **Verification:** `14` standalone Lean 4 theorems (`0` warnings), exact SymPy algebra, independent 1D and physical-coordinate 2D FEM checks, and `7/7` Red-Beam controls.
- **Repository:** [freitas-kennedy-neumann-monotonicity](https://github.com/pranavbijwe/freitas-kennedy-neumann-monotonicity)

### 12. Converse Dini Theorem for Ordered Banach Spaces — *Complete Resolution*
- **Source:** Jochen Glück, Open Problem `op:dini-normal`, *Journal of Mathematical Analysis and Applications* **551(2)** (2025), 129694 (`arXiv:2409.19768v1`)
- **In plain terms:** Dini's classical theorem says an increasing sequence of functions converging pointwise to a continuous limit must converge uniformly. In infinite-dimensional ordered Banach spaces, when does weak convergence of increasing nets force norm convergence? Glück proved that a "normal" positive cone is sufficient and asked whether it is also necessary.
- **Result:** Complete affirmative resolution — every non-normal closed pointed cone admits a **uniformly norm-bounded** increasing weakly convergent net that fails to converge in norm (closing both `op:dini-normal` and Glück's companion remark on his $\ell^1$ cone) via Rosenthal's $\ell^1$ theorem and Bessaga–Pełczyński block selection.
- **Verification:** `28` standalone Lean 4 theorems (`0` warnings), exact $\mathbb{Q}$ verifier (`2` models + `10/10` Red-Beam controls).
- **Repository:** [glueck-converse-dini-normal-cone](https://github.com/pranavbijwe/glueck-converse-dini-normal-cone)

### 13. Moser's Cube Problem (1966) / Erdős #185 — *Undefeated World Records (n = 8–16)*
- **Source:** Leo Moser (1966) / Paul Erdős Problem #185 / Polymath1 (2010) / OEIS A003142
- **In plain terms:** What is the largest subset of the $n$-dimensional $3 \times 3 \times \cdots \times 3$ grid that contains no three points in a straight line (a high-dimensional generalization of Tic-Tac-Toe)? Attacked by Terence Tao's Polymath1 collaboration in 2010.
- **Result:** Certified improvements over every published Polymath1 (2010) lower bound across **9 consecutive dimensions ($n = 8$ through $n = 16$)**, with gains from `+6` to `+350` points.
- **Verification:** Exact 95.3-billion-line C++20 verification replay + `18` standalone Lean 4 kernel theorems.
- **Repository:** [moser-cube-records](https://github.com/pranavbijwe/moser-cube-records)

### 14. Bressan's Fire Confinement Problem (\$500 Prize Problem) — *Undefeated World Record*
- **Source:** Alberto Bressan, Fire Confinement Prize Problem (PDE / Geometric Control)
- **In plain terms:** A circular wildfire expands outward at speed `1`, while a firefighter builds a barrier curve at speed $\sigma$. How fast must the firefighter build to successfully enclose the fire? Determining the exact threshold $\sigma^*$ carries a \$500 prize.
- **Result:** Unconditional computer-assisted lower bound $\Lambda \ge 833/500 = 1.6660$, beating Bressan's published `1.6625` barrier.
- **Verification:** `26,296` leaves certified with 256-bit Arb and 256-bit `mpmath.iv`, exact rational BV dual multiplier, and `20` standalone Lean 4 theorems.
- **Repository:** [bressan-fire-confinement-record](https://github.com/pranavbijwe/bressan-fire-confinement-record)

### 15. Moser's Proper-Motion $\mathrm{SE}(2)$ Worm Problem (1966) — *Undefeated World Record*
- **Source:** Leo Moser (1966) — Discrete Geometry (proper rigid motions without reflections)
- **In plain terms:** What is the smallest planar shape (a "blanket") that can cover every unit-length curve ("worm") using only rotations and translations?
- **Result:** Certified exact rational hexagon upper bound $M_S < 0.248489$ (`0.2484889998693432`), improving Tomás Correia's December 19, 2026 Zenodo record (`0.248489999505`).
- **Verification:** `142,786` zero-float exact rational branch-and-bound leaves + `15` standalone Lean 4 geometry theorems + `5/5` Red-Beam controls.
- **Repository:** [moser-worm-se2-record](https://github.com/pranavbijwe/moser-worm-se2-record)

### 16. Moment Positivity on Unbounded Intervals (*Crelle* 2025) — *Complete Classification*
- **Source:** Zsolt Páles & Tomasz Szostok, Remark after Theorem 14, *Journal für die reine und angewandte Mathematik (Crelle)* (2025)
- **In plain terms:** Higher-order convexity inequalities can be tested by checking positivity of polynomial moments. In a 2025 *Crelle* paper, Páles and Szostok left open exactly when moment positivity remains necessary on intervals unbounded below.
- **Result:** Complete sharp classification: moment positivity is necessary on unbounded-below intervals if and only if $n - m \le 2$.
- **Verification:** Complete analytic proof + `20` standalone Lean 4 theorems + exact rational verifier.
- **Repository:** [pales-szostok-crelle-unbounded-classification](https://github.com/pranavbijwe/pales-szostok-crelle-unbounded-classification)

### 17. Limit-Point Spectrum of Maximal Cliques in 3-Paley Graphs (*Proc. AMS* 2025) — *Complete Disproof*
- **Source:** Greg Martin & Chi Hoi Yip, Section 6, Conjecture `\label{spectrum conj}`, *Proceedings of the American Mathematical Society* **153** (2025), no. 1, 109–124 (`DOI: 10.1090/proc/17035`, `arXiv:2403.04312v2`)
- **In plain terms:** In generalized $d$-Paley graphs $`GP(q^d, d)`$, Martin and Yip proved that maximal cliques often have normalized sizes clustering near $`0`$ and negative powers $`d^{-j}`$, and conjectured that no other limit points can appear as $`q \to \infty`$.
- **Result:** Complete disproof for $`d = 3`$ — constructed a strictly increasing sequence of odd prime powers $`q_k = p_k^2 \equiv 1 \pmod{3}`$ and maximal cliques $`C_k \subset GP(q_k^3, 3)`$ with $`|C_k|/q_k \to 1/2 \notin \{0\} \cup \{3^{-j} : j \ge 0\}`$ by combining Martin–Yip's character-sum estimate with the prime number theorem in arithmetic progressions. Replacing $`1/2`$ by any $`\lambda > 0`$ further shows that the $`d = 3`$ limit-point spectrum contains the entire ray $`[0, \infty)`$.
- **Verification:** `11` standalone zero-Mathlib Lean 4 core-lemma theorems (`0` warnings, `0` `sorry`, `0` custom axioms, certifying the divisibility congruences, strict monotonicity, and exact integer $`k \ge 11`$ thresholds; character-sum inputs and PNT-in-AP proved in `PROOF.md`), exhaustive finite-field clique verifier scanning up to `24,137,569` vertices ($`p = 5, 11, 17`$), and `6/6` planted-error Red-Beam controls.
- **Repository:** [martin-yip-paley-cliques-disproof](https://github.com/pranavbijwe/martin-yip-paley-cliques-disproof)

### 18. $F$-Purity of Odd Anti-Hole Binomial Edge Ideals (*JLMS* 2026) — *Complete Odd Anti-Hole Family & Table 1 Resolutions*
- **Source:** Adam LaClair & Jason McCullough, Section 7 (`\label{sec:further_questions}`) & Table 1 (`\label{table:results}`), *Journal of the London Mathematical Society* **113** (2026), no. 2, e70474 (`DOI: 10.1112/jlms.70474`, `arXiv:2601.15403v2`)
- **In plain terms:** LaClair and McCullough classified $F$-purity of binomial edge ideals at characteristic $2$ and ruled out every graph containing an asteroidal triple in all characteristics, leaving open the four "co-regular" Gallai families (odd anti-holes $`\overline{C_{2\ell+1}}`$ and the `co-XF` families) in odd prime characteristics $`p \ge 3`$.
- **Result:** Proved that **every** odd anti-hole $`\overline{C_{2\ell+1}}`$ ($`\ell \ge 2`$) defines an $F$-pure binomial edge ideal in **every** odd prime characteristic $`p \ge 3`$ (completely characterizing odd anti-holes across all characteristics: $F$-pure iff $p$ is odd) via an explicit closed-form Fedder witness $`h = Y \cdot G(z)`$ gluing a universal 3-variable local section $`P_p`$. Additionally resolved all three remaining Table 1 `co-XF` entries — $`\mathrm{co\text{-}XF}_1^3`$, $`\mathrm{co\text{-}XF}_5^3`$, and $`\mathrm{co\text{-}XF}_6^2`$ — showing all are **not** $F$-pure at both $`p = 5`$ and $`p = 7`$.
- **Verification:** `15` standalone zero-Mathlib Lean 4 core-lemma theorems (`0` warnings, `0` `sorry`, `0` custom axioms, certifying the universal odd-prime local-section bounds, universal face gluing, hockey-stick prime divisibility, global lift bound, and exact $`((\mathrm{co\text{-}XF}_5^3)_1 \setminus \{1\}) = \mathrm{co\text{-}XF}_1^3`$ identity), zero-trust direct polynomial cofactor certificates $`h \cdot f_e = \sum q_f f_f^p`$ in $`\mathbb{F}_p[x, y]`$ for $`\overline{C_5}`$ ($`p = 3, 5, 7`$), $`\overline{C_7}`$ ($`p = 3, 5, 7`$), $`\overline{C_9}`$ ($`p = 3`$), local $`P_p`$ checks up to $`p = 31`$, full unreduced (`--nosym`) C++17 token-component certification up to `2,473,325` monomials, and `8/8` Red-Beam / sensitivity controls.
- **Repository:** [laclair-mccullough-odd-antiholes-fpure](https://github.com/pranavbijwe/laclair-mccullough-odd-antiholes-fpure)

---

## II. Major Open-Problem Resolutions (8 Repositories)

Substantial theorems and complete resolutions in broadly recognized research areas — extremal combinatorics, operator theory, functional equations, graph theory, and algebraic combinatorics.

| # | Problem & Source | Field | Type | Key Result & Verification | Repository |
|---:|---|---|---|---|---|
| 1 | **Collares, Doolittle, & Erde, Conjecture 3.3** (*Combinatorial Theory*, `arXiv:2404.17260v3`) | Extremal Combinatorics / Cayley Graphs | Major Partial Closure ($r=2$) | Settled the first nontrivial case $r = 2$ ($n = 5, k = 36$): proved $i_{36}(\mathrm{Perm}(5)) = 1$ with full rigidity (unique $20$ cosets of $S_3 \times S_3$), sharp stability gap $e(A) \le 69$, and strict bound for all $1 \le \lvert A \rvert \le 35$ (`38` Lean 4 theorems, exact `17,293`-partition & `8/8` Red-Beam verifier). | [collares-doolittle-erde-permutahedron-r2](https://github.com/pranavbijwe/collares-doolittle-erde-permutahedron-r2) |
| 2 | **Asier Calbet, BCC 30.4** (*European J. Combin.* 2024) | Extremal Combinatorics | Major Partial Closure | Proved the Bollobás Two Families Conjecture for the entire infinite family $a = 4$, $b \ge 4$, including a self-contained proof of the symmetric Bollobás Equality Theorem. | [calbet-two-families-a4](https://github.com/pranavbijwe/calbet-two-families-a4) |
| 3 | **Peralta & Saavedra, Problem 10.11** (`arXiv:2612.39683v1`) | Operator Theory / Functional Analysis | Complete Resolution | Proved the trace class $C_1(H)$ has the uniform diametral strong diameter-2 / UDSP property for every finite, separable, or non-separable real or complex Hilbert space $H$, plus the sharp real-vs-complex modulus dichotomy (`17` Lean 4 theorems, SymPy/SVD verifier). | [peralta-saavedra-trace-class-udsp](https://github.com/pranavbijwe/peralta-saavedra-trace-class-udsp) |
| 4 | **Peralta & Saavedra, Problem 10.1** (`arXiv:2612.39683v1`) | Operator Theory / Matrix Analysis | Complete Resolution | Proved $\delta(\varepsilon) = 2 - \sqrt{4 - \varepsilon^2}$ is the optimal common UDSP modulus for all $M_n(\mathbb{C})$ ($n \ge 1$) without assuming normality (`45` Lean 4 theorems, exact $\mathbb{Q}(i)$ verifier). | [peralta-saavedra-matrix-udsp-modulus](https://github.com/pranavbijwe/peralta-saavedra-matrix-udsp-modulus) |
| 5 | **Zsolt Páles, Aczél100 Problem 1** (*Aequationes Math.*, Dec 2025) | Functional Equations / Means | Complete Disproof | Disproved Gini-mean separation on bounded intervals via a closed-form trigonometric counterexample, strict disjoint-interval strengthening, and Schwarzian derivative obstruction. | [pales-aczel100-gini-separation](https://github.com/pranavbijwe/pales-aczel100-gini-separation) |
| 6 | **Cüneyt Çevik, Problem 7.3** (`arXiv:2612.38015v1`) | Operator Algebras / Functional Analysis | Complete Resolution | Complete structural characterization: a unital JB-algebra has order-continuous JB-norm iff it is a finite direct sum of finite-dimensional simple JB-algebras and spin factors (`45` Lean 4 theorems, `19/19` exact $\mathbb{Q}$ & Red-Beam checks). | [cevik-jb-algebras-order-continuous-norm](https://github.com/pranavbijwe/cevik-jb-algebras-order-continuous-norm) |
| 7 | **Brendle, Lacaze-Masmonteil, & Ueckerdt, Question 7.3** (`arXiv:2612.35905v1`) | Graph Theory / Pursuit-Evasion | Complete Resolution | Proved the ratios $cc(G)/c(G)$ of attacking-robber to classical cop numbers are dense in $[1, 2]$ via an explicit 2-edge bridge family (`11` Lean 4 theorems, `49/49` exact retrograde-BFS & 1,754-vertex $G_4$ checks). | [brendle-cops-attacking-robbers-dense-ratios](https://github.com/pranavbijwe/brendle-cops-attacking-robbers-dense-ratios) |
| 8 | **Hanlon, Moon, & Park, Conjecture 6.3** (`arXiv:2612.37901v1`) | Algebraic Combinatorics / Lie Homology | Complete Resolution | Proved every cycle $C_n$ ($n \ge 3$) is granular via an explicit splitting of the Chevalley–Eilenberg complex (`68` Lean 4 theorems, exact $\mathbb{Q}$ verifier). | [hanlon-moon-park-cycles-granular](https://github.com/pranavbijwe/hanlon-moon-park-cycles-granular) |

---

## III. Classic Conjecture Boundary Extensions & BCC Problem Resolutions (7 Repositories)

Undefeated exact computational bounds on classic conjectures (Thomassen 1976, Chen–Chvátal 2008), new exact OEIS sequence terms, and complete closures of British Combinatorial Conference (BCC) and matrix-analysis problems.

| # | Problem & Source | Field | Type | Key Result & Verification | Repository |
|---:|---|---|---|---|---|
| 1 | **Wanless, BCC 22.26** (OEIS A191425) | Combinatorial Matrix Theory | Exact New Terms | Proved exact new sequence terms $M(9) = 48$, $M(10) = 72$, $M(11) = 128$ (max $\lvert\det\rvert = \mathrm{per}$ over $\{0,1\}$-matrices) via C++17 exhaustive search, Python verifier, and Lean 4 formalization. | [det-eq-per-records](https://github.com/pranavbijwe/det-eq-per-records) |
| 2 | **Thomassen's Longest Cycle Chord Conjecture** (1976) | Graph Theory | Boundary Extension | Proved for all 3-connected graphs on $n \le 25$ vertices via contraction reduction, Lean 4 core lemmas, and 127/127 dual-SAT CEGAR verification. | [thomassen-chord-n25-proof](https://github.com/pranavbijwe/thomassen-chord-n25-proof) |
| 3 | **Chen–Chvátal Conjecture** (2008) | Metric Geometry | Boundary Extension | Proved for all $n \le 11$ (including pseudometric betweenness) via Lean 4 soundness formalization and 3-solver SAT consensus. | [chen-chvatal-n11-proof](https://github.com/pranavbijwe/chen-chvatal-n11-proof) |
| 4 | **Xandru Mifsud, BCC 30.17** (`arXiv:2401.02315v3`) | Graph Theory / Flip Sequences | Complete Resolution | Proved the exact formula $q(k) = \lfloor(k - 1)/3\rfloor$ for all $k \ge 4$ with sharpened upper bound and matching strong-product construction. | [mifsud-flip-sequence-exact](https://github.com/pranavbijwe/mifsud-flip-sequence-exact) |
| 5 | **Álvaro Gutiérrez Cáceres, BCC 30.12** (2024 / RMM 2026) | Metric Geometry / Games | Complete Resolution | Proved sharp $n + 1$ non-adaptive turns for sphere-distance min-oracle geolocation ("GeoGuessr in $\mathbb{R}^n$") in every dimension $n \ge 1$. | [bcc30-12-geoguessr-sharp](https://github.com/pranavbijwe/bcc30-12-geoguessr-sharp) |
| 6 | **Graham Farr, BCC 22.4** (Squared Latin Squares) | Combinatorial Designs | Boundary Extension | Proved exact non-existence of squared Latin squares for all $1 \le n \le 59$ via Lean 4 formalization and 677,708 exact integer certificates. | [squared-latin-squares-bound](https://github.com/pranavbijwe/squared-latin-squares-bound) |
| 7 | **Barczy & Páles, Remark 2.2(i)** (`arXiv:2510.03715v1`) | Matrix Analysis | Complete Disproof | Disproved Remark 2.2(i) via an explicit strictly positive rank-2 doubly stochastic $3 \times 3$ matrix (`21` Lean 4 theorems). | [barczy-pales-rank2-counterexample](https://github.com/pranavbijwe/barczy-pales-rank2-counterexample) |

---

## IV. Specialized & Recent-Preprint Resolutions (11 Repositories)

Machine-verified resolutions of narrower specialist open problems, base cases, and recent arXiv preprint conjectures — demonstrating harness breadth, rapid turnaround, and full Lean 4 formalization.

| # | Problem & Source | Field | Type | Key Result & Verification | Repository |
|---:|---|---|---|---|---|
| 1 | **Kling, Lundqvist, Mohammadi, & Orth** (`arXiv:2612.36742v1`) | Commutative Algebra | Partial Closure ($n=3$) | Proved `conj:first_variables_enough` for all $n = 3$ (`20` Lean 4 theorems + exact $\mathbb{Z}$-determinant verifier). | [kling-macaulay-n3-proof](https://github.com/pranavbijwe/kling-macaulay-n3-proof) |
| 2 | **Dawn & Saloni, Conjecture B** (`arXiv:2612.35244v1`) | Commutative Algebra | Complete Resolution | Realized every Castelnuovo–Mumford regularity gap $\mathrm{reg}\,R(I) - \mathrm{reg}\,F(I) = r$ for all $r \ge 0$ (`81` Lean 4 theorems). | [dawn-saloni-monomial-regularity-gap](https://github.com/pranavbijwe/dawn-saloni-monomial-regularity-gap) |
| 3 | **Yaqubi & Mirzavaziri, Open Question 1** (`arXiv:2612.39302v1`) | Algebraic Graph Theory | Complete Resolution | Proved Open Question 1 and strengthened it to all complex $`t_0 \in \mathbb{C} \setminus \{0, 1, -1\}`$ and $`y_0 \in \mathbb{C} \setminus \{0\}`$ via a single rank-1 nested transfer-matrix family (v2.0, `157` Lean 4 core-lemma theorems; independently verified by the authors). | [yaqubi-mirzavaziri-eulerian-block-graphs](https://github.com/pranavbijwe/yaqubi-mirzavaziri-eulerian-block-graphs) |
| 4 | **Hayat & Khan, Problem 5.1** (`arXiv:2612.32925v1`) | Spectral Graph Theory | Complete Resolution | Proved $K_{2,4}$ is the unique connected tricyclic graph with 3 distinct distance eigenvalues (`38` Lean 4 theorems + 4,037,797-graph census). | [hayat-khan-tricyclic-distance-eigenvalues](https://github.com/pranavbijwe/hayat-khan-tricyclic-distance-eigenvalues) |
| 5 | **Single-Deletion Multiset Codes** | Coding Theory | Tightened Bounds | Certified bounds $1768 \le M(11, 7) \le 1769$ and $M(10, 7) \le 1161$ with exact Python checks and Lean 4 lemmas. | [multiset-deletion-11-7](https://github.com/pranavbijwe/multiset-deletion-11-7) |
| 6 | **Kaygorodov et al., Conj. 9** (`arXiv:2612.38449v1`) | Non-Associative Algebras | Complete Disproof | Disproved the degeneration conjecture under both readings (`163` Lean 4 theorems). | [kaygorodov-conj9-degeneration-disproof](https://github.com/pranavbijwe/kaygorodov-conj9-degeneration-disproof) |
| 7 | **Kaygorodov et al., Conj. 5** (`arXiv:2612.38449v1`) | Non-Associative Algebras | Complete Resolution | Proved every positive integer $k \ge 1$ occurs as the number of multiplicative bases $N(A)$ (`105` Lean 4 theorems). | [kaygorodov-conj5-exact-k-bases](https://github.com/pranavbijwe/kaygorodov-conj5-exact-k-bases) |
| 8 | **Kaygorodov et al., Conj. 2 (Part 1)** (`arXiv:2612.38449v1`) | Non-Associative Algebras | Complete Resolution | Proved $N_q(n) = n + 1$ for all $n \ge 4$ (`91` Lean 4 theorems). | [kaygorodov-conj2-nq-part1-proof](https://github.com/pranavbijwe/kaygorodov-conj2-nq-part1-proof) |
| 9 | **Kaygorodov et al., Conj. 7** (`arXiv:2612.38449v1`) | Non-Associative Algebras | Complete Resolution | Constructed a universal strict magma embedding for all $n \ge 1$ (`96` Lean 4 theorems). | [kaygorodov-strict-magma-embedding](https://github.com/pranavbijwe/kaygorodov-strict-magma-embedding) |
| 10 | **Kaygorodov, Khudoyberdiyev, & Yusupov, Conj. 6** (`arXiv:2612.38449v1`) | Non-Associative Algebras | Complete Resolution | Proved the exact bound $U(2) = 4$ (`23` Lean 4 theorems). | [kaygorodov-u2-equals-4-proof](https://github.com/pranavbijwe/kaygorodov-u2-equals-4-proof) |
| 11 | **Kaygorodov et al., Conj. 8 (idempotent case)** (`arXiv:2612.38449v1`) | Non-Associative Algebras | Partial Closure | Proved multiplicative-basis cancellation for the open $\dim A = 2$, $D = \mathbb{C}e$ ($e^2 = e$) case (`8` Lean 4 theorems). | [kaygorodov-cancel-dim2-idempotent](https://github.com/pranavbijwe/kaygorodov-cancel-dim2-idempotent) |

---

## Explicitly Excluded / Superseded Repositories

For full transparency, the following repositories are **intentionally excluded** from the registry above because prior or stronger public bounds or independent private submissions predate or supersede them:

- `ambrus-gargyan-laplace-polya-log-convexity` — Independently proved and Lean-formalized with no public literature collision at release, but on December 26, 2026 Prof. Gergely Ambrus informed us that the authors had already received this proof from several sources; excluded here to preserve strict novelty.
- `ramsey-multiplicity-c5-record` — Stronger public $c_5$ bounds predated the repository.
- `kissing-numbers-d51-61-records` — Earlier public bounds by `alexlegeartis` are stronger.
- `sidon-f2-17-record` — Yassir Essai reported a larger 288-element Sidon set in $\mathbb{F}_2^{17}$ on December 7, 2026.
- `turan-k43-erdos500-record` — Lidický and Volec previously reported the stronger bound $0.557522$.
- `moser-worm-record` — Improved Ethan Keller's $\mathrm{E}(2)$ bound (`0.246332` to `0.246134`) on December 17, 2026, but Tomás Correia published the stronger $\mathrm{E}(2)$ bound `0.243900` on December 19, 2026 (`doi:10.5281/zenodo.25421571`). Our undefeated proper-motion $\mathrm{SE}(2)$ record (`0.248488999869 < 0.248489`) is highlighted in Section I as [moser-worm-se2-record](https://github.com/pranavbijwe/moser-worm-se2-record).

---

## Transparent AI Disclosure

All results in this registry were produced under the direction of sole human author **Pranav Bijwe** using an AI-assisted mathematical research and formal-verification harness orchestrated by **Gemini 4 Neon** (problem vetting, anti-collision auditing, proof strategy, adversarial 5-gate blind referee verification, and release auditing) together with **DeepSeek** (exploratory search, proof drafting, exact verification scripts, and standalone Lean 4 formalizations). Every mathematical claim is backed by independently runnable exact verifiers and/or zero-Mathlib Lean 4 formalizations.
