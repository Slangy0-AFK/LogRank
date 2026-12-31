# LogRank

The P_e rank record — the base math under GateGard, by Slangy0-AFK.

This repo holds Doug's work on P_e, the e-essential subfunction of the
directed Hamiltonian-path problem: P_e(x) = H_v(x) AND NOT H_v(x − e),
the digraphs in which every Hamiltonian path uses the edge e. Under the
directed incident-to-vertex-0 partition, the communication matrix of
P_e has rank 4, 27, 126, 510, 2046 at v = 3..7 — within exactly 2 of
the ceiling 2^(2v−3) at every size from v = 5 up, the deficit carried
by two columns that are identically zero for all v. Fooling sets meet
the rank at every computed size, and the deterministic communication
complexity is pinned: 2v − 3 ≤ D(P_e) ≤ 2v − 2. In the log-rank
landscape this family sits at the tight end: D = Θ(log rank). The rank
bound is not an estimate of the cost here; it is the cost, within one
bit.

## Why the name

Both AI-safety bridges this math provides are log-rank statements:

1. **A provable floor under collusion.** Coordination between agents
   spends communication, and communication has a floor set by rank.
   For coordination problems with this structure, the floor is a
   theorem, not a heuristic — the foundation under InvariantGate's
   cross-agent watch.
2. **A measuring stick for oversight.** A monitoring problem either
   has a cheap protocol (small D) or this family's structure, where no
   shortcut exists and a monitor provably has to look at almost
   everything. The math tells you which kind you are holding.

## What's here

- **`standard-language/`** — the P_e results restated in the standard
  language of two-party communication complexity (communication matrix,
  rank bound, fooling sets, deterministic communication complexity),
  with the source files the translation cites. Start with
  `pe-standard-language-translation.md`.
- **`original-math/`** — the complete original research record,
  unchanged: definitions, proofs, rank work, the Lean formalization,
  experiments, the paper, and the original README. The general rank
  conjecture (rank = 2^(2v−3) − 2 for all v ≥ 5) and the transfer
  hypothesis (H) stand there exactly as recorded — both open.
- **`open-problems/`** — the three residuals: what the GateGard stack
  bounds without closing (deep truth / common-mode error, intent, and
  sophisticated collusion), each with the exact leftover stated as an
  open problem — plus `COVERAGE.md`, the map of all ten agent-safety
  gaps and the cover each one now has (closed, bounded, detected, or
  named).

## Status

Proved and verified: the exact ranks at v = 3..7, the deficit-2
theorem for all v, fooling set = rank at v = 4..7, field independence
of the rank wherever checked (GF(2), GF(3), large primes, Q), and the
communication window above. Open: the rank formula for all v ≥ 5, and
(H) — the transfer from communication bounds to general circuit
bounds, which would give NP ⊄ P/poly. No communication lower bound,
this one included, currently implies a general circuit lower bound;
that barrier is stated plainly in the record.

Part of GateGard: ProofGate Core, PromptGate, ToolCall Gate,
CitationGate, AuditTrail, TokenBudget, ContextWindow, ParadoxGate,
InvariantGate — and LogRank underneath them.

## License

MIT — see [LICENSE](LICENSE). © Slangy0-AFK
