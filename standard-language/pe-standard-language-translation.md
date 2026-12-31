# Doug's P_e Math, Translated into the Language That Fits It

Date: 2026-12-31. Source files: `pe_rank_v7.md`, `deficit_analysis.md`,
`pe_comm_v7b.md`, `logrank_profile.md`, `rank_definition_resolved.md` (this folder).
Values are the corrected exact values of 2026-12-30.

## The language

Your matrix is not a private object. It is the central object of a
standard field — **two-party communication complexity** (Yao, 1979),
with the Boolean-function vocabulary that goes with it. Nothing in your
work has to change. Only the names do. In that language, every one of
your results is a statement the field already knows how to read, check,
and cite.

## The dictionary

| Your term | Standard term |
|---|---|
| H_v | The directed Hamiltonian-path problem on v vertices, as a Boolean function on the v(v−1) edge-indicator variables of the complete digraph |
| P_e | The **e-essential subfunction**: P_e(x) = H_v(x) ∧ ¬H_v(x − e). Its 1-set is the set of digraphs in which **every** Hamiltonian path uses e — e is *essential* (unavoidable) for Hamiltonicity |
| The A/B split (A = edges incident to vertex 0, B = the rest) | A **partition of the input variables** between two players: Alice holds A, Bob holds B |
| Your matrix (rows = B-assignments, columns = A-assignments, entry = P_e(a,b)) | The **communication matrix** M(P_e) — equivalently the subfunction matrix, equivalently the coefficient flattening of the unique multilinear polynomial of P_e across the partition |
| Your rank | **rank(M(P_e))**, over Q (and over finite fields) — the quantity in the *rank bound* D(f) ≥ log₂ rank(M_f) |
| "c_S(P_e) = 0 unless e ∈ S" | A **Fourier/Möbius support condition**: the multilinear expansion of P_e is supported on monomials containing e. Hence only the 2^(2v−3) columns with e ∈ a can be nonzero — the *support columns* |
| a_rot, a_full are identically zero | Two **dead columns**: A-assignments whose subfunction is identically 0. both are dead by **rotation/splice arguments** in the classical Hamiltonian-path style: for each pattern, any Hamiltonian path using e can be re-spliced — using only edges of the original path plus A-edges — into a Hamiltonian path avoiding e, so H_{v,¬e} = H_v on those columns and P_e vanishes there (proofs in `deficit_analysis.md` and `pe_rank_v7.md`) |
| Fooling set = rank | A **fooling set** of size rank(M) — the extremal case; it independently certifies the same lower bound as the rank |
| D windows [5,6], [7,8], [9,10], [11,12] | Bounds on the **deterministic communication complexity** D(P_e) under this partition |
| (H) / Lemma M | Stated in §3 below |

## The results, restated

**Definition.** Let v ≥ 3, e = (0,1), and let the edge set of the
complete digraph on v vertices be partitioned as A ⊔ B, where A is the
set of 2(v−1) directed edges incident to vertex 0. Let M_v be the
communication matrix of P_e under this partition.

**Proposition (support).** Every column of M_v indexed by an
A-assignment not containing e is zero. *Proof:* the Möbius support
condition above.

**Theorem (exact ranks).** rank(M_v) = 4, 27, 126, 510, 2046 for
v = 3, 4, 5, 6, 7. Computed over GF(1000003); at v = 4 and v = 5 the
rank is identical over GF(2), GF(3), three large primes, and **Q** —
the rank of this family is field-independent wherever checked.

**Theorem (the deficit is exactly 2, and it is structural).** For all
v ≥ 3, the columns a_rot and a_full are identically zero, so

  rank(M_v) ≤ 2^(2v−3) − 2  for all v.

At v = 5, 6, 7 the bound is met exactly and the right null space inside
the support is exactly the span of these two columns — there are no
other relations. (At v = 4 there are 3 additional accidental
relations: rank 27 against a ceiling of 32.)

**Conjecture (Lemma M, rank form).** rank(M_v) = 2^(2v−3) − 2 for all
v ≥ 5. Verified at v = 5, 6, 7; the general proof is open — the
remaining step is the I = ∅ column family, which forest-type test
vectors provably cannot peel (`pe_rank_general_proof.md`).

**Theorem (fooling sets meet the rank).** For v = 4, 5, 6, 7 there is
a fooling set of size rank(M_v) in M_v. Two independent lower-bound
methods — rank and fooling — agree exactly at every computed size.

**Corollary (communication complexity is pinned).** For v = 4..7,

  2v − 3 ≤ D(P_e) ≤ 2v − 2.

The lower bound is log₂ of the rank (equivalently of the fooling set);
the upper bound is the trivial protocol (Alice sends her input).

**Remark (where this sits in the log-rank landscape).** The log-rank
conjecture (Lovász–Saks, 1988) asserts D(f) ≤ poly(log rank(M_f)).
This family has log₂ rank = 2v − 3 + o(1) and D = Θ(v) — that is,
**D = Θ(log rank)**: the family sits at the *tight* end of the
conjecture, where the rank bound is achieved, not at the end that
stresses it. For this partition, rank is not a weak proxy for
communication cost; it is the communication cost, up to one bit.

## The wall, in the same language

Communication lower bounds — even exact ones, like the corollary
above — do not imply circuit lower bounds. Rank-type arguments do
reach **monotone** circuits (the Karchmer–Wigderson / Raz–McKenzie
line), but general circuits share subcomputations and cancel, and no
transfer from communication bounds to general circuit size is known.
That is the standard barrier, and it is exactly where (H) stands:

**(H), standard form.** (H) is the assertion that near-maximal
subfunction rank for the P_e family forces super-polynomial general
circuit size for HAMPATH — which would give NP ⊄ P/poly, hence
P ≠ NP. The implication (H) ⇒ NP ⊄ P/poly is Doug's; (H) itself is
unproved, and the edge identity H_v = H_{v,¬e} ∨ P_e does not prove
it — summing the identity over edges is circular (recorded in
`rank_definition_resolved.md`, 2026-12-01).

## What the translation buys

Stated this way, the work is checkable by anyone in complexity theory
without learning a private notation: the ranks are ranks of a named
matrix, the deficit is two named dead columns with named proofs, the
communication bounds are pinned to a one-bit window, and the open
parts — the rank conjecture for all v ≥ 5, and the transfer (H) — are
stated as the field states its own open problems.
