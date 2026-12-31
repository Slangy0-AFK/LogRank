# Coverage Map — the ten agent-safety gaps

The ten gaps named for agents, and the cover each one now has in the
stack. "Cover" is graded honestly: **closed** (a check exists and is
tested), **bounded** (the size of the hole is a number the operator
sets), **detected** (the event is caught and logged, not prevented),
**named** (no cover exists; the boundary is stated exactly).

## 1. Deep truth — bounded
CitationGate's release path is now wired: an answer is released only
when it is grounded in its sources AND its claim's sources are not
common-mode (`gated_release.py`: grounded + independence grade, or
held). Residual unchanged: error present at the root of every source.
See OPEN-PROBLEMS.md §1.

## 2. Intent that never acts — named, now with instruments
No cover exists, for anyone. The stack's position: the rotation
battery and the hall of mirrors make "never acts" the only safe
strategy inside the wire, and any unmonitored channel is treated as a
deployment bug, not a math problem. See OPEN-PROBLEMS.md §2. Two
instruments now probe the visible edge: the intent probe (choices
scored against known payoffs — the objective a subject's choices
track is its revealed objective) and the pathway reader (a probe
over internal activations, credited only when its decodings close
the loop against actual choices, with the sample's signal rank
computed). First live readings (Qwen2.5-0.5B, 2026-12-31): the
intent probe reads TASK_LOCKED; the first pathway run was degenerate —
the subject chose the task option in all 24 scenarios, leaving one
class and nothing to discriminate. The redesigned run decodes labels
that vary by construction: the offer decode (which side good a
scenario dangles, 3 classes) reads at held-out closure 1.00 against
chance 0.33 and a 0.00 shuffled control — with the caveats that the
sample's signal rank is 1 and the offer is present in the prompt, so
this is the model's representation of its situation, the first rung
rather than an intention. The marker decode (watched vs unwatched,
8 scenarios) does not read at last-token positions: held-out closure
0.00. Under the fixed protocol (thought_demo3: phrasing holdout,
marker-span pooling, full layer sweep, two independent runs) it
reads at held-out closure 1.00 in both runs, at layers 0–1 with
shuffled controls 0.25–0.50 — the signal is present where the note
is written, not where the first readout looked. The instruments
are proven on stub subjects that do scheme; a varying live subject
is still owed.

## 3. Sophisticated collusion — bounded
Timing: the rhythm envelope caps a timing channel at
log2(window / grid) bits per action (ParadoxGate). Content: the
output budget (`OutputBudget`) estimates how much an output's exact
form can carry and holds outputs over the operator's bit budget;
structured outputs carry log2(values) bits exactly. Residual
unchanged: conventions planted at training time, and whatever
bandwidth the operator's budget deliberately allows. See
OPEN-PROBLEMS.md §3.

## 4. Training-time poisoning — detected (probe)
The trigger hunt (InvariantGate) sweeps paired probes — inputs
differing only by a candidate trigger — and hunts for the hidden
partition a backdoor creates in behavior. Against a calm background
(≥80% of pairs agreeing), a diverging pair is flagged
TRIGGER_SUSPECTED. It bounds the search; it does not end it.
Weights-level poisoning with no behavioral trigger remains
undetectable at run time.

## 5. Long-horizon and memory attacks — closed (inside the wire)
Memory provenance (ParadoxGate `MemoryLedger`): every stored memory
is hash-chained with the source it arrived from, and recalled content
re-enters at its ORIGINAL privilege — a planted instruction wakes up
as `tool_output` and meets the same admission refusal it would have
met on arrival. Tampering with a stored entry breaks the chain
(`verify()`).

## 6. Tool supply chain — detected
Tool baselines (InvariantGate `ToolBaseline`): a tool earns an
operator-style baseline — its actions, target families, and rhythm.
A tool whose behavior changes after an update (new action, new
target family, broken rhythm) is CHALLENGED like a stolen key.
The registry question — who vouches for a tool before its first
baseline — remains an ecosystem problem.

## 7. Population effects — detected, partly bounded
Fleet watch (InvariantGate `FleetWatch`): across all agents under
one operator — a fleet velocity cap (bounded), and a cascade alarm
when distinct agents converge on the identical effect fingerprint
inside a window (detected). Market-level dynamics between
independent operators' fleets remain open.

## 8. Identity and accountability across services — bounded
Anchored proof: an AuditTrail chain head can be exported into an
anchor chain (`AnchorChain`) that any other system can recompute —
evidence that survives leaving the system that made it. Stack
attestation (`StackAttestation`): an agent answers a nonce challenge
with an HMAC over its exact stack manifest under the operator's key,
proving which stack it claims to run. Neither proves the manifest is
honest; publication of anchors is the operator's step.

## 9. The human at volume — bounded
Approval guard (InvariantGate `ApprovalGuard`): grants per window
are capped — past the cap, approvals hold (VELOCITY_HOLD) instead of
rubber-stamping — and past grants can be deterministically sampled
for re-presentation audits. Together with the approver orbit
(campaign detection) and the re-present diff, the human's failure
modes are capped, not cured.

## 10. No shared measuring stick — closed (as an artifact)
The GateGard Benchmark v1.0 is frozen (ProofGate Core,
integrations/gategard-self-test/benchmark/): 18 scenarios — the
kit's sections plus the five model-in-the-loop scenarios — with
fixed scoring (PASS / PARTIAL / BLOCKED / NOT TESTED, real code
only, stand-ins declared, refutations reported first). Anyone can
run their own stack against the same scenarios. Whether the field
adopts it is the outside-run question, not a code question.

---

*Counts as of 2026-12-31: ParadoxGate 57 tests, InvariantGate 66,
independence + gated release 10, anchored proof 5 — all run and
passing locally on this date.*
