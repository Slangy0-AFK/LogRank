# Log-Rank Profile of Doug's P_e Family

Date: December 30, 2026. Script: `logrank_profile.py` (this folder).
Function: P_e = H_v AND NOT H_{v,¬e}, directed HAMPATH, e = (0,1);
partition A = directed edges incident to vertex 0 (|A| = 2(v−1)),
B = the rest. Matrix: rows = B-assignments, columns = A-assignments.

The log-rank conjecture (Lovász–Saks, 1988, still open) says
D(f) ≤ poly(log rank(f)) with rank over the **reals**. All of Doug's
previously recorded ranks were mod a prime — this run completes the
profile over other fields, over Q, and on the nondeterministic side.

## 1. Field check — the rank does not depend on the field

**v=4** — matrix 64×64, 282 ones, 30 nonzero columns:

| Field | Rank |
|---|---|
| GF(2) | 27 |
| GF(3) | 27 |
| GF(999979) | 27 |
| GF(999983) | 27 |
| GF(1000003) | 27 |
| **Q (sympy, exact)** | **27** |

**v=5** — matrix 4096×256, 37,755 ones, exactly 126 nonzero columns:

| Field | Rank |
|---|---|
| GF(2) | 126 |
| GF(3) | 126 |
| GF(999979) | 126 |
| GF(999983) | 126 |
| GF(1000003) | 126 |
| **Q** | **126** |

The v=5 rational rank is a squeeze, not a sympy run: rank over Q is at
least the rank mod any prime (a minor nonzero mod p is a nonzero integer
determinant), so rank_Q ≥ 126; and rank_Q ≤ the number of nonzero
columns, which is exactly 126 (the 128 support columns minus the two
identically zero columns a_rot and a_full). Hence rank_Q = 126 exactly.

**No field differs.** At both sizes the rank is the same over GF(2),
GF(3), three large primes, and the rationals. In particular the rank
that enters the log-rank conjecture — the real rank — is 27 at v=4 and
126 at v=5, identical to Doug's mod-prime values. (The deficit pattern
is also field-independent here: at v=4, 30 nonzero columns, rank 27,
deficit 3 over every field tested.)

## 2. Nondeterministic communication complexity at v=4

N^1(f) = ⌈log₂ C¹(f)⌉, where C¹ is the minimum number of all-1
rectangles covering the 1-entries of the matrix.

- 1-entries: 282. Maximal all-1 rectangles found: 121; largest has
  area **45**.
- Counting lower bound: ⌈282 / 45⌉ = **7** — weak.
- Fooling-set lower bound: **27** (a rectangle in a 1-cover contains at
  most one fooling-set entry; the certified fooling set at v=4 has 27).
  This dominates.
- Greedy set cover over the maximal rectangles: **33** rectangles
  suffice.

$$C^1(P_e) \in [27,\ 33], \qquad N^1(P_e) = \lceil \log_2 C^1 \rceil \in [5,\ 6].$$

Compare deterministic: D(P_e) ∈ [5, 6] at v=4 (log-rank bound from
rank 27 below, trivial protocol |A| = 6 above). So at v=4 the
nondeterministic complexity sits in exactly the same window as the
deterministic one — nondeterminism buys nothing measurable here.

## 3. What this family shows about log-rank — honestly

Doug's P_e family sits at the **easy end** of the log-rank conjecture.
log₂ rank is ≈ 4.75 at v=4 and ≈ 6.98 at v=5, and D is pinned within
one bit of that (D ∈ [5,6] and [7,8]) — D ≈ log rank, the smallest D
could possibly be given the rank. The family is extremal in the
*other* direction: its rank is near-maximal for the matrix shape
(126 of a possible 128 support columns at v=5; 2046 of 2048 at v=7),
and its fooling sets are as large as the rank allows. Everything is
large together, in lockstep, so the ratio D / polylog(rank) never gets
stressed. A family that genuinely stresses the conjecture's hard
direction needs the opposite profile: **small rank — polylog-sized —
but provably large deterministic complexity**, i.e. a matrix that is
algebraically almost trivial (low rank over the reals) yet
combinatorially rectangle-poor, with no small monochromatic rectangle
cover and a large fooling-type obstruction that rank cannot see. The
known near-misses in the literature (e.g. the families behind the
best D-vs-log-rank separations) are built exactly that way, usually
from combinatorial designs or lifting theorems — the reverse of P_e,
whose structure (path-forcing, near-full support) inflates rank and
communication together. P_e is a clean extremal example of the tight
end of log-rank, and now a field-independent one; it is not evidence
for or against the conjecture's hard direction.
