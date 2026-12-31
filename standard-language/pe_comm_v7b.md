# P_e communication lens at v=7 — fooling set, second attack: 2046

Date: 2026-12-30. Script: `pe_comm_v7b.py` (this folder). Fooling set
saved in `pe_comm_v7b_fooling.txt` (2,046 lines of `b a` mask pairs).
This run closes the gap left open by `pe_comm_v7.md` (2,022).

## Result

**A fooling set of size 2046 exists at v=7 — the fooling set equals
the rank.** Verified exactly, twofold (see below).

| quantity | value | implied bound |
|---|---|---|
| rank over GF(1000003) (`pe_rank_v7.md`) | 2046 | D ≥ log2(2046) ≈ 10.999 → **D ≥ 11** |
| fooling set, 1-entries (this run) | **2046** | D ≥ log2(2046) ≈ 10.999 → **D ≥ 11** |
| trivial protocol | — | **D ≤ \|A\| = 12** |

So **11 ≤ D(P_e) ≤ 12** at v=7, now certified by two independent
lower-bound quantities that agree exactly, as at v = 4, 5, 6.

## The pattern, updated

| v | rank | fooling set (1-entries) | D window |
|---|------|------|------|
| 4 | 27 | 27 | [5, 6] |
| 5 | 126 | 126 | [7, 8] |
| 6 | 510 | 510 | [9, 10] |
| 7 | 2046 | **2046** | **[11, 12]** |

The equality fooling set = rank, previously unverified at v=7,
now holds at every computed size v = 4, 5, 6, 7.

## How it was found

**Pool.** 1,553,619 candidate B-assignments evaluated exactly with
`pe_rank_v7.eval_rows`: the 2,022 saved assignments (forced in),
3,960 structured masks (complementary two-path forest unions and
Lemma-4 detour tests), unions of k = 1..12 random path B-masks,
complements of unions, unions with random bit flips, XORs of
unions, and random masks at densities 0.05–0.95. Yield:
**176,967 distinct nonzero rows** over the 2,046 support columns
(19,031,418 ones, average popcount 107.5) — six times the 29,222
rows of the first attack. Rows stored as Python-int bitsets;
column supports stored popcount-sorted.

**Search.** A true iterated local search this time (the first
attack's restart loop consumed its whole budget before ILS ran):

- Seed: the saved 2,022 set, re-verified pairwise inside the new
  pool (exact).
- A greedy zero-conflict fill on the enlarged pool alone raised
  the seed to **2,033** — eleven of the missing 24 columns were
  purely a pool-size effect.
- ILS then ran 14 iterations (~14 s each): targeted min-conflict
  swaps on uncovered columns (remove ≤ 3 conflicting members,
  insert, refill), with random 2–5% perturbations and restore-best
  on stagnation held in reserve. Every iteration improved the best
  by exactly one: 2034, 2035, …, **2046**, at which point the
  search stopped (target reached, ~2.5 minutes into the 13-minute
  search box; total run 621 s including pool construction).

**Verification (exact, twofold).** (1) The 2046×2046 submatrix on
the pool bitsets has all-ones diagonal and satisfies (V ∧ Vᵀ) = I —
all ~2.09M pairs checked. (2) The 2,046 chosen rows were
re-evaluated from scratch with `eval_rows` and the full submatrix
compared: identical, diagonal all ones, no off-diagonal conflicts.
A fooling set inside an exactly-evaluated pool is a fooling set of
the full matrix, since the defining conditions involve only the
chosen entries.

## What this does and does not settle

It settles the v=7 instance of the question left open in
`pe_comm_v7.md`: fooling set = rank = 2046 at v=7, so the
communication conclusion is unchanged but now rests on both
quantities at every v from 4 to 7. It does not touch the general
questions: whether fooling set = rank for P_e at all v, the
log-rank-type behaviour of this family in general, or the transfer
(T) / (H) — all remain open, exactly as before.
