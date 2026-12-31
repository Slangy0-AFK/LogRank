# P_e rank at v=7 — EXACT: 2046

Date: 2026-12-30. Field: GF(1000003). Edge: e = (0,1). Matrix: the
subfunction matrix of P_e = H_v AND NOT H_{v,not-e} under the directed
incident-to-vertex-0 partition (A = 12 edges incident to vertex 0,
4096 columns, 2048 containing e; B = 30 edges, 2^30 rows).

## Result

**rank = 2046, exactly** — deficit 2 under the ceiling
2^(2v−3) = 2048, same deficit as at v=5 and v=6. (2046 was the
natural guess from the deficit pattern; it is now proved, not
guessed.)

Updated sequence (all terms exact):

| v | rank | ceiling 2^(2v−3) | deficit |
|---|------|------------------|---------|
| 3 | 4    | 8 (row-capped at 2^\|B\| = 4) | — |
| 4 | 27   | 32               | 5       |
| 5 | 126  | 128              | 2       |
| 6 | 510  | 512              | 2       |
| 7 | **2046** | 2048         | **2**   |

## How it was proved

The full 2^30 × 4096 matrix cannot be built, and the v=6 pipeline
(per-column SOS DP + row compression) does not scale: at v=6 the
union closure of path B-masks is already 966,996 of 2^20 masks, so
at v=7 it is astronomically large. Instead the rank is sandwiched:

### Upper bound 2046 — two columns are identically zero (proof)

Extracting the exact kernel at v=5 and v=6 showed the deficit there
is carried by two *single-term* relations: the columns

- **a1** = all out-edges (0,j), j = 1..v−1, plus the single in-edge
  (1,0);
- **a2** = all 12 A-edges

are identically zero. Both facts have v-independent proofs
(valid for all v ≥ 3):

- *a1:* In a1 ∪ b, vertex 0's only possible in-edge is (1,0), since
  every other in-edge is an A-edge outside a1. A Hamiltonian path
  using e = (0,1) in which 0 is not the start would need predecessor
  (1,0) — but then vertex 1 appears twice (predecessor and, via e,
  successor). So the path is 0→1→r1→…→rz, and
  1→0→r1→…→rz is a Hamiltonian path in a1 ∪ b avoiding e (it uses
  (1,0) and (0,r1), both in a1). Hence every Hamiltonian path in
  a1 ∪ b that uses e is matched by one avoiding e: P_e(a1 ∪ b) = 0
  for all b.
- *a2:* Let π be a Hamiltonian path in a2 ∪ b using e. If 0 is the
  start, π = 0→1→…→z and 1→…→z→0 avoids e ((z,0) ∈ a2). If 0 is
  interior and 1 is last, π = s→…→i→0→1 and 1→0→s→…→i avoids e.
  If 0 is interior with a tail after 1, π = s→…→i→0→1→m→…→z and
  1→m→…→z→0→s→…→i avoids e ((z,0), (0,s) ∈ a2). So again
  P_e(a2 ∪ b) = 0 for all b.

Two distinct relevant columns are zero, so rank ≤ 2048 − 2 = 2046.

### Lower bound 2046 — explicit independent rows (exact computation)

Script `pe_rank_v7c.py` (row evaluator `pe_rank_v7.py`, validated at
v=5 — #true = 37,755 and rank 126 reproduced — and at v=6 via the
union-closure pipeline: 28,722 distinct rows, rank 510 reproduced).

- 83,144 candidate B-assignments: unions of k random path B-masks
  (k = 1..8) and random masks at densities 0.1–0.8.
- Rows evaluated exactly (path-containment + SOS over the 12 A-bits)
  and inserted into an exact GF(1000003) RREF basis (float64 block
  reduction; all values are integers < 2^53 with products
  < 2048·(P−1)^2 < 2^51, so the arithmetic is exact).
- The basis reached **2046** independent rows after 53,248 evaluated
  rows (~175 s), certifying rank ≥ 2046.
- Sanity check: the a1 and a2 entries were 0 in every evaluated row,
  as the proof requires.

rank ≥ 2046 and rank ≤ 2046, so **rank = 2046**.

## What did not work (for the record)

- Direct adaptation of the v=6 pipeline: infeasible (2^30 rows;
  union closure explodes — see above).
- A Möbius-coefficient shortcut via path *pairs*
  (c_S = [S is an e-path] − #{path pairs unioning to S}) is **false**:
  it failed a complete v=5 check against Möbius inversion of the
  full truth table. The AND-basis coefficients of H_v involve
  inclusion–exclusion over arbitrary *families* of paths, not just
  pairs, so that route was abandoned, not used.

## Status in one line

The v=7 Lemma M rank is exact: **2046**, deficit 2 under the
2^(2v−3) ceiling — the sequence 4, 27, 126, 510, 2046 is now
verified at every term. (As before: this is a multilinear-formula
rank signal; the transfer (T) to general Boolean circuits, and (H)
itself, remain open.)
