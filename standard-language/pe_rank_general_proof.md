# General proof attempt: rank of the P_e subfunction matrix = 2^(2v−3) − 2 for all v ≥ 5

Date: 2026-12-30. Field GF(1000003) where a field is needed (the
independence question is over GF(1000003), matching all computed
ranks). Edge e = (0,1), directed HAMPATH, A = edges incident to
vertex 0, B = the rest. Background: `deficit_analysis.md`,
`pe_rank_v7.md`.

## Status: PARTIAL — the gap is named precisely (§7)

What is proved for all v: the split characterization of the entries
(Lemma 1), exact entry formulas for all forest tests (Theorem 2),
the detour lemma on prescribed Hamiltonian-path start sets
(Lemma 4), and a rigorous proof that **forest tests cannot carry
the triangularity argument** (§5). What is missing: a uniform-in-v
family of *non-forest* tests with controlled survivor sets.
Exhaustive computation at v=5 shows triangular certificates exist
there — but 122 of the 126 certificates are non-forest, with no
uniform pattern visible. So the conjecture

> rank = 2^(2v−3) − 2 for all v ≥ 5

remains **open**: deficit ≥ 2 is proved for all v (the two zero
columns a1, a2 — see `deficit_analysis.md`), deficit ≤ 2 is verified
only at v = 5, 6, 7.

---

## 1. Setup

Vertices {0, 1, …, v−1}, v ≥ 5. W = {1, …, v−1}. A column is an
assignment a ⊆ A; write it as a pair (I, O) with

- I = {i ∈ W : (i,0) ∈ a} (in-edges of 0 present),
- O = {j ∈ W : (0,j) ∈ a} (out-edges of 0 present).

a ↔ (I, O) is a bijection. The **support** is 1 ∈ O (columns with
e ∉ a are identically zero by the Möbius argument); |support| =
2^(v−1) · 2^(v−2) = 2^(2v−3). The two known zero columns are
a1 = ({1}, W) and a2 = (W, W). Target: the remaining
2^(2v−3) − 2 columns are linearly independent.

For a test row b ⊆ B and a column a' = (I', O'), the entry is
P_e(a', b) = 1 iff the graph a' ∪ b has a Hamiltonian path using e
and none avoiding e. The **survivor set** of b is
S(b) = {target columns a' : P_e(a', b) = 1}. Triangularity
(peeling): if the target columns can be ordered a_1, …, a_N with
tests b_k such that P_e(a_k, b_k) = 1 and P_e(a_j, b_k) = 0 for
j > k — equivalently S(b_k) ∩ {a_k, …, a_N} = {a_k} — then the
columns are independent.

## 2. Lemma 1 (split characterization — proved, all v)

Call a **split** of b an ordered pair (X, Y) of vertex-disjoint
directed paths in b whose vertex sets partition W (either may be
empty, not both). Then:

- **(e-split)** a' ∪ b has a Hamiltonian path using e iff there is
  a split (X, Y) with start(Y) = 1 and (X empty or end(X) ∈ I').
- **(avoiding split)** a' ∪ b has a Hamiltonian path avoiding e
  iff there is a split (X', Y') with (X' empty or end(X') ∈ I')
  and (Y' empty or start(Y') ∈ O'∖{1}).

*Proof.* A Hamiltonian path using e has the form
[path in b ending at i] →(i,0)→ 0 →(0,1)→ 1 → [path in b starting
at 1]: the two bracketed parts are paths in b (their edges do not
touch 0), are vertex-disjoint, and cover W; the first is empty iff
0 starts the path. Conversely any e-split assembles into such a
path. A Hamiltonian path avoiding e meets 0 in one of three ways:
0 is the start, using (0,j), j ∈ O'∖{1} (j ≠ 1 since (0,1) = e),
followed by a Hamiltonian path of b starting at j — the split
(∅, Y'); 0 is the end, preceded by a Hamiltonian path of b ending
at i ∈ I' — the split (X', ∅); or 0 is interior, using (i,0) and
(0,j) with i ∈ I', j ∈ O'∖{1}, splitting the b-path into (X', Y'),
both nonempty. These are exactly the avoiding splits. ∎

## 3. Theorem 2 (forest test formulas — proved, all v; machine-verified)

A **forest test** is a b whose edges form one path or two disjoint
paths covering W. Splits of a forest are severely limited: a path
in b is a subpath of one track, and two subpaths covering W must
be whole tracks (two-path case) or a prefix/suffix cut (one-path
case). Lemma 1 then gives:

- **(**) Single path** Q = (q_1 = 1, q_2, …, q_{v−1}), ℓ = q_{v−1}:
  P_e((I',O'), Q) = 1 ⟺ ℓ ∉ I' and for all t = 1..v−2,
  ¬(q_t ∈ I' ∧ q_{t+1} ∈ O'∖{1}).
  (The e-split is (∅, Q), always present; the avoiding splits are
  (Q, ∅) and the cuts.)
- **(*) Two paths** (X, Y), Y starting at 1, x1 = start(X),
  x2 = end(X), y2 = end(Y):
  P_e((I',O'), b) = 1 ⟺ x2 ∈ I' ∧ ¬(y2 ∈ I' ∧ x1 ∈ O').
  (The only splits are (X,Y) and (Y,X); b has no Hamiltonian path,
  so the degenerate avoiding splits do not occur.)

*Verification* (script `pe_triangular_check.py`; the evaluator is a
Held–Karp DP with a "used-e" flag, first validated against the v=5
truth table on 3,372 entries, 0 mismatches): formulas (*) and (**)
agree with direct evaluation on **all** forest tests × **all**
support columns at v=5 (24 tests × 128 columns) and at v=6
(120 tests × 512 columns = 61,440 entries), and on 400 random
(test, column) pairs at v=7. **0 mismatches everywhere.**

## 4. Corollary 3 (the I = ∅ readout — proved, all v)

If I' = ∅, Lemma 1 collapses: the e-split forces X empty, and the
only possible avoiding split is (∅, Y') with Y' a Hamiltonian path
of b. Hence, writing HamStart(b) for the set of start vertices of
Hamiltonian paths of b,

  P_e((∅, O'), b) = 1 ⟺ 1 ∈ HamStart(b) ∧ HamStart(b) ∩ (O'∖{1}) = ∅.

So the I = ∅ columns (there are 2^(v−2) of them) read b only
through its start set.

## 5. The obstruction: forest tests cannot peel (proved + computed)

**(a) Two-path tests read only 3 bits.** By (*), S(b) is determined
by the three bits [x2 ∈ I'], [y2 ∈ I'], [x1 ∈ O'] of the target
column. Survivor sets are therefore unions of 3-bit cylinders —
far too coarse to isolate one column among 2^(2v−3) − 2 while many
remain.

**(b) Path tests never separate the I = ∅ family.** By (**), every
(∅, O') survives every path test (both conditions are vacuous),
and by (*) no two-path test contains any (∅, O') at all. Hence, in
any peeling that uses only forest tests, an I = ∅ column could be
peeled only after every other I = ∅ column is gone — but forest
tests can never remove an I = ∅ column (its only forest 1-tests
are path tests, whose survivor sets contain all 2^(v−2) ≥ 8 of
them). By induction, **no I = ∅ column is ever peeled by forest
tests**, for any v ≥ 5. ∎

**(c) Computed strength of the obstruction.** Exhaustively over
all forest tests, the minimum *positive* survivor-set size within
the target columns is **27 at v=5** and **81 at v=6** (equal to
3^(v−2) at both sizes — observed pattern, not proved). No forest
test comes close to a singleton survivor set: greedy peeling with
forest tests removes **0 of 126** columns at v=5 and **0 of 510**
at v=6 (script `pe_triangular_check.py`).

So the triangular scheme suggested in the task — one explicit
forest b(a) per column, with a uniform ordering — **does not
exist**. This is a statement about the method, not about the
columns: see §6.

## 6. Triangularity itself survives at v=5 — with non-forest tests

Running the same greedy peeling at v=5 with **all** 4,096 rows b
(not just the 24 forests) **completes: 126 of 126 columns peel.**
So at v=5 the independence of the columns does have a triangular
certificate. But the greedy certificates are non-forest for **122
of the 126** columns (only the last few columns, peeled when almost
nothing remains, receive forest certificates). The isolating rows
for e.g. (I, O) = (∅, {1}), ({2}, {1}), (∅, {1,3}), … are dense,
 unstructured b's; no pattern uniform in (I, O) — let alone in v —
is visible in them.

## 7. A positive fragment, and the precise gap

**Lemma 4 (detour lemma — proved, all v ≥ 5).** Let
Q = (q_1 = 1, …, q_{v−1}) be any ordering of W and let s = q_k
with 3 ≤ k ≤ v−2. Let b consist of the Q-edges plus the two extra
edges (s, 1) and (q_{k−1}, q_{k+1}). Then HamStart(b) = {1, s}
exactly.

*Proof sketch.* Start 1: the backbone. Start s:
s → 1 → q_2 → … → q_{k−1} → q_{k+1} → … → q_{v−1}. Start q_j with
1 < j < k: every edge from {q_j, …, q_{v−1}} to {q_1, …, q_{j−1}}
is (q_k, q_1); if the path uses it, the vertices q_{k+1}, …,
q_{v−1} become unreachable (their only in-edges come from already
visited vertices); if it does not, the path ends inside
{q_j, …, q_{v−1}} with q_1, …, q_{j−1} unvisited. Start q_j with
j > k: all edges from {q_j, …, q_{v−1}} stay inside that set
(the detour sources q_k, q_{k−1} lie outside it), so
q_1, …, q_{j−1} are unreachable. ∎ (Verified computationally on 90
random backbones at v = 5, 6, 7 — script
`pe_triangular_check2.py`, 0 counterexamples.)

By Corollary 3, detour tests are exactly the kind of test the
I = ∅ family needs: b with HamStart(b) = {1, s}, s ∉ O, gives
P_e((∅, O), b) = 1. But its survivor set within the I = ∅ family
is {(∅, O') : s ∉ O'} — still large. Peeling the I = ∅ family in
increasing-O order would need, for each O, a test with
**HamStart(b) = (W∖O) ∪ {1} exactly** — many prescribed starts at
once. Whether multi-detour tests (one detour pair per desired
start) interact without creating extra starts is **not proved**;
the single-detour case analysis does not extend directly, because
a path can chain one detour's jump into another's.

**The gap, stated exactly.** A general proof by triangularity
needs a family of tests b(a), defined uniformly in v and in
a = (I, O), whose survivor sets are controlled well enough to
peel. Two specific pieces are missing:

1. **Start-set control (for I = ∅, and degenerate splits in
   general):** a uniform construction of b with prescribed
   HamStart(b) = S for arbitrary S ∋ 1 — or at least for
   S = (W∖O) ∪ {1} — with a proof that no other vertex starts a
   Hamiltonian path. Proved only for |S| = 2 (Lemma 4).
2. **Rich readouts (for general (I, O)):** tests whose survivor
   sets depend on more than 3 bits of (I', O') / one separation
   pattern. Forest tests provably cannot (Theorem 2 + §5). The
   v=5 certificates show such tests exist at v=5 but give no
   uniform recipe; in particular there is no known uniform choice
   for the resistant shapes: I = ∅ (any O), and columns where the
   only available witnesses collide — e.g. O = W with 2 ≤ |I| ≤
   v−2, where (**) is unusable (F_Q(I) ≠ ∅ forces an avoiding
   split for every Q) and (*) works for the entry itself but its
   3-bit survivor set has size ≥ 27 at v=5 (≥ 81 at v=6) within
   the target columns, by the §5(c) computation.

Until (1) and (2) are supplied, the honest statement is:
**rank = 2^(2v−3) − 2 is proved for v ∈ {5, 6, 7} (computation),
the deficit ≥ 2 half is proved for all v, and the deficit ≤ 2
half for general v is open**, with the obstruction localized to
the two items above — not to any suspected extra relation: the
v=5 peeling (§6) shows triangular certificates exist at v=5, so
there is no evidence of additional relations at any v; what is
missing is uniformity of the construction in v.

## 8. Verification summary

| Claim | Method | Result |
|---|---|---|
| Evaluator = truth table | v=5, 3,372 entries (forest + random b) | 0 mismatches |
| Formulas (*), (**) | v=5 exhaustive (24 × 128) | 0 mismatches |
| Formulas (*), (**) | v=6 exhaustive (120 × 512 = 61,440) | 0 mismatches |
| Formulas (*), (**) | v=7 random sample (400) | 0 mismatches |
| Forest peeling | v=5 / v=6 greedy | 0 / 126, 0 / 510 peeled |
| Min positive forest survivor set | v=5 / v=6 exhaustive | 27 / 81 |
| All-row peeling | v=5 greedy, all 4,096 b | 126 / 126 peeled |
| Non-forest certificates | v=5 greedy | 122 of 126 |
| Detour lemma | 90 random instances, v=5,6,7 | 0 counterexamples |

Scripts: `pe_triangular_check.py`, `pe_triangular_check2.py`
(this folder).
