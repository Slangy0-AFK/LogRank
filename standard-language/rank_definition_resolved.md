# Rank definition pinned down + edge identity (2026-12-01 evening)

## Exact definition of the rank computed
rk_part = rank of the SUBFUNCTION matrix (equivalently, the
coefficient-flattening matrix of the multilinear polynomial) for the
DIRECTED incident-to-0 edge partition, over GF(1000003).
Rows = assignments to B (non-incident edges), columns = assignments
to A (edges incident to vertex 0), entry = f(a,b). Rank mod p is
<= rank over Q, so the numbers are lower bounds on the Q-rank.
Trivial bound = min(2^|A|, 2^|B|), where |A| = 2(v-1) (directed:
in AND out edges incident to 0), |B| = (v-1)(v-2).

Verified (recomputed):
- v=3: n=6,  |A|=4, |B|=2,  P_e rank=4,   bound 2^min=4.   OK.
- v=4: n=12, |A|=6, |B|=6,  P_e rank=28,  bound 2^min=64.  OK.
- v=5: n=20, |A|=8, |B|=12, P_e rank=125, bound 2^min=256. OK.

## The 2^{v-1} bound does NOT apply
The bound 2^{v-1} (v=3:4, v=4:8, v=5:16) is the UNDIRECTED bound:
it assumes |A| = v-1 incident edges and C(v,2) total edges.
Our problem is DIRECTED HAMPATH: |A| = 2(v-1), total n = v(v-1).
So 28 > 8 and 125 > 16 do NOT show an inconsistency; they only
show the undirected bound is the wrong bound here. There is NO
inconsistency: 4, 28, 125 are all below the correct directed bounds
4, 64, 256. The rank notion is defined and consistent.

## Edge identity (exact, but non-recursive)
H_v = H_{v,¬e} ∨ P_e, where H_{v,¬e} = Ham path avoiding e.
Proof: if a path avoids e, H_v holds; if no path avoids e but H_v
holds, every path uses e, so P_e holds; if H_v fails, both fail.
Gives C(H_v) <= C(H_{v,¬e}) + C(P_e) + O(1). But H_{v,¬e} is
HAMPATH on the SAME v vertices with one fewer edge; it does not
reduce v. Iterating over all edges gives C(H_v) <= Σ_e C(P_e) + O(1),
and since C(P_e) <= 2C(H_v)+O(1), this is circular:
C(H_v) <= v^2 · C(H_v). No lower bound follows. No equivalence to
the standard lower bound is available this way.
Contrapositive stands: C(H_v)=poly implies NOT(H), so (H) is at
least as strong as NP not subset P/poly; it may be strictly stronger.

## v=6 note
For the DIRECTED case v=6 has n = 30 edges (not 15; 15 = C(6,2) is
the undirected count). The direct 2^30 truth-table computation is
out of reach; an exact v=6 rank needs a smarter method (e.g.
basis-building / sampling for a lower bound), not the direct method.
