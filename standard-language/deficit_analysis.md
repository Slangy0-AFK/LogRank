# Deficit analysis: why rank = 2^(2v−3) − deficit for P_e

Date: 2026-12-30. Field GF(1000003), e = (0,1), directed
incident-to-vertex-0 partition (see `lemma_m_definition_hunt.md`,
`pe_rank_v6.md`). Scripts: `deficit_analysis.py` (v=3,4,5),
`deficit_analysis_v6.py` (v=6). All null-space bases below were
verified against the full matrix (v≤5) / the exactly-verified
distinct-row matrix (v=6).

## Headline

At v=5 and v=6 the deficit is **exactly two identically-zero
columns**, and nothing else. Every other support column is linearly
independent. The two zero columns are the same two assignments at
every v:

- **a_rot** = all out-edges of 0, plus the single in-edge (1,0):
  a = {(0,j) : 1≤j≤v−1} ∪ {(1,0)} — no other in-edge of 0 present.
- **a_full** = A itself: every edge incident to 0 present.

## Null-space dimensions

Support = columns a with e ∈ a (2^(2v−3) of them); all other columns
are zero by the Möbius argument.

| v | rows (full / distinct) | support cols | zero cols in support | rank | RIGHT nullity in support | LEFT nullity (full / distinct rows) |
|---|---|---|---|---|---|---|
| 3 | 4 / 4 | 8 | 2 | 4 | 4 | 0 / 0 |
| 4 | 64 / 34 | 32 | 2 | 27 | 5 | 37 / 7 |
| 5 | 4096 / 653 | 128 | 2 | 126 | **2** | 3970 / 527 |
| 6 | 2^20 / 28722 | 512 | 2 | 510 | **2** | 1048066 / 28212 |

The left null spaces are huge simply because rows (B-assignments)
vastly outnumber the rank; their dimension (rows − rank) is the
whole statement there. The right null space is where the deficit
lives.

## v=5: the two relations (complete)

Right nullity within the support is 2, and the RREF basis is:

- R1: **1 · col(a_rot) = 0**, a_rot = {(0,1),(0,2),(0,3),(0,4),(1,0)}
  (support position 15).
- R2: **1 · col(a_full) = 0**, a_full = A = {(0,1),(0,2),(0,3),(0,4),
  (1,0),(2,0),(3,0),(4,0)} (support position 127).

Both relations have support size 1: they say the two columns are
identically zero (they are also the only duplicate pair in the
support — two copies of the zero column). The remaining 126 columns
are linearly independent. **Deficit 2 = the two zero columns.**

## v=6: the same two relations, lifted verbatim

Right nullity within the 512 support columns is 2; free columns are
exactly positions 31 and 511:

- R1: **1 · col(a_rot) = 0**, a_rot = {(0,1),(0,2),(0,3),(0,4),(0,5),
  (1,0)}.
- R2: **1 · col(a_full) = 0**, a_full = A (all 10 edges incident
  to 0).

Same description, same support size 1, same coefficients. The other
510 columns are independent. **Deficit 2 = the two zero columns,
again.**

## Why those two columns vanish (all v, proof sketches)

P_e(a,·) ≡ 0 iff every Hamiltonian path in every (a,b) either
doesn't exist or can be matched by one avoiding e.

- **a_rot:** the only in-edge of 0 present is (1,0), which cannot
  appear in a simple path together with e=(0,1) (it would close
  0→1→0). So any e-using Hamiltonian path starts at 0:
  0→1→p→⋯. Rotating the first two edges gives 1→0→p→⋯, a
  Hamiltonian path in the same graph avoiding e (uses (1,0) ∈ a and
  (0,p) ∈ a). Hence H_{v,¬e} = H_v on this column.
- **a_full:** write any e-using Hamiltonian path as
  P1 → i→0→1→p → P2 (P1 possibly empty). The spliced path
  1→p→P2→t→0→(start of P1)→P1 (or 1→p→P2→t→0 if P1 is empty) uses
  only edges of the original path plus (t,0), (0, start of P1) ∈ A,
  covers every vertex once, and avoids e. Hence H_{v,¬e} = H_v on
  this column too.

So deficit ≥ 2 at every v ≥ 3. What the v=5/v=6 computations add is
that there are **no further relations** at those v.

## v=4: deficit 3 among nonzero columns — genuinely different

Support nullity at v=4 is 5: the same two zero-column units, **plus
three genuine multi-term relations** among the 30 nonzero columns
(30 − 27 = 3, the "deficit 3"). With A ordered
[(0,1),(0,2),(0,3),(1,0),(2,0),(3,0)]:

- S1 (8 terms, coefficients ±1, ±1/2; all columns have all three
  out-edges of 0):
  −½·{(0,1),(0,2),(0,3),(2,0)} + ½·{(0,1),(0,2),(1,0),(2,0)}
  + 1·{(0,1),(0,3),(1,0),(2,0)} − 1·{(0,1),(0,2),(0,3),(1,0),(2,0)}
  + ½·{(0,1),(0,2),(0,3),(3,0)} − 1·{(0,1),(0,2),(1,0),(3,0)}
  − ½·{(0,1),(0,3),(1,0),(3,0)} + 1·{(0,1),(0,2),(0,3),(1,0),(3,0)} = 0
- S2 (4 terms, coefficients +1, −2, −1, +1):
  +1·{(0,1),(0,2),(0,3),(3,0)} − 2·{(0,1),(0,2),(1,0),(3,0)}
  − 1·{(0,1),(0,2),(0,3),(2,0),(3,0)}
  + 1·{(0,1),(0,2),(1,0),(2,0),(3,0)} = 0
- S3 (4 terms; S2 with vertices 2↔3 swapped):
  +1·{(0,1),(0,2),(0,3),(2,0)} − 2·{(0,1),(0,3),(1,0),(2,0)}
  − 1·{(0,1),(0,2),(0,3),(2,0),(3,0)}
  + 1·{(0,1),(0,3),(1,0),(2,0),(3,0)} = 0

These are weighted second-difference / Möbius-type relations on
small cubes of columns — real linear dependencies, not vanishing
columns. (At v=3 the extra nullity is cruder still: two pairs of
support columns are exact duplicates.) Small v carries accidental
relations that disappear by v=5.

## Verdict — conjecture, clearly flagged

The v=5 and v=6 deficits have **identical structure**: the same two
zero columns (proved zero for all v by the rotation/splice
arguments above), and full independence of all remaining columns.
This supports:

> **Conjecture (from two computed cases, NOT a proof):**
> rank of the P_e subfunction matrix = 2^(2v−3) − 2 for all v ≥ 5,
> the deficit being exactly the two vanishing columns a_rot and
> a_full.

Caveats: the "deficit ≥ 2" half is proved for all v; the "deficit
≤ 2" half is verified only at v=5 and v=6. v=4 shows extra
relations can occur at small v, so the v ≥ 5 restriction is
essential and v=7 is the next honest test. Nothing here touches
the transfer (T) or (H) itself.
