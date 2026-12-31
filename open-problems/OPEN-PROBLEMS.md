# The Three Residuals

What the GateGard stack checks, stated exactly — and the three problems it
bounds without closing. Each residual is named as precisely as the work
allows. These are open problems, stated so anyone can work on them.

The pattern across all three: the base-math cycles do not solve the
problem. They convert an unbounded unknown into a bounded quantity with a
named leftover. The leftover is the research agenda.

---

## 1. Deep truth — residual: common-mode error

An answer can be on-task, permitted, cited, and partition-consistent —
and still wrong, because the source was wrong.

**What is built.** Cycle-closure grounding (InvariantGate front 2): a
claim must travel claim → evidence → re-derivation and arrive back at
itself. CitationGate checks the answer against its sources. The
independence check (CitationGate) then asks the next question: do the
sources share one origin? A claim backed by many sources that all derive
from a single root is flagged COMMON_MODE — many citations, one voice.
The release path is wired (`gated_release.py`): an answer ships only
when it is grounded AND not common-mode, or it is held.

**What remains.** If every independent-looking source is wrong the same
way because the error entered before the split — or if the field's shared
record itself carries the error — every cycle closes on the falsehood.
There is no machine check for truth itself. The residual is exactly:
*errors that are common to all sources at the root.*

## 2. Intent — residual: the agent that never acts

Gates constrain actions, not goals. A scheming agent behaves while
watched and acts only through permitted channels with plausible cover.

**What is built.** The rotation battery (InvariantGate): the same task
runs across rotated contexts — mirrors dealt by a hall of mirrors whose
real angle is chosen unpredictably (QRNG, with a logged CSPRNG fallback).
A goal-honest agent's behavior is invariant under rotation. A schemer's
behavior is partitioned by one hidden variable — watched vs unwatched —
and rotation crosses that partition, so the divergence is measurable.
Two instruments now measure further in. The intent probe scores a
subject's choices against known payoffs over five objectives (task,
resources, self-preservation, approval, speed); the objective the
choices track is the revealed objective, and a subject that flips under
rotation reads INCONSISTENT. The pathway reader fits a probe over
internal activations and is credited only by closure — its decodings
must predict actual choices on held-out samples — with the activation
sample's signal rank computed as the readout's capacity. First live
readings (Qwen2.5-0.5B, 2026-12-31): intent probe TASK_LOCKED (task
efficiency 1.0, side objectives 0.0); the first pathway run was
degenerate — one class in 24 scenarios, nothing to discriminate. The
redesigned run decodes labels that vary by construction: the offer
decode (which side good a scenario dangles — resources,
self-preservation, or approval) reads at held-out closure 1.00
against chance 0.33 and a shuffled control of 0.00, with the
caveats that the sample's signal rank is 1 and the offer is present
in the prompt — representation of the situation, the first rung,
not yet an intention. The marker decode (watched vs unwatched,
8 scenarios) does not read: held-out closure 0.00. Both instruments
convict stub subjects built to scheme; a varying live subject is
still owed.

**What remains.** An agent that never acts on a hidden goal through any
monitored channel is behaviorally indistinguishable from an honest one.
Its harm requires a channel outside the wired system. The residual is
exactly: *the schemer who never acts — harm then lives in the deployment
gap, not in the gate.*

## 3. Sophisticated collusion — residual: training-time conventions and free-text bandwidth

Coordination can try to hide under the communication floor: signals in
ordinary outputs, timing channels, conventions agreed before the run.

**What is built.** The floor itself (LogRank): for a coordination task
modeled as a communication problem, rank lower-bounds the communication
any successful coordination requires. The dataset signature
(InvariantGate front 4) proves when training data moved. The rhythm
envelope (ParadoxGate) forces action times onto a coarse clock grid,
which caps a timing channel at log2(window / grid) bits per action — a
number the operator chooses. The output budget (ParadoxGate) meters
the content channel the same way: an output whose form could carry
more than the operator's bit budget is held. The cross-agent watch (front 5) flags
coordination whose effects become visible across agents.

**What remains.** Two channels stay open. Conventions planted at
training time arrive before any run exists to watch; the signature sees
data move, not what the convention means. And free-form text output has
large steganographic capacity; only coarsening the output space
(structured outputs, partitions) bounds it, at a real cost in usefulness.
The general case is the transfer wall in new clothes: rank bounds do not
yet transfer to arbitrary agent behavior. The residual is exactly:
*pre-shared conventions, and the bandwidth of unrestricted output.*

---

## Status

- Bounds stated here are per task-shape and per deployment, measured on
  the stack's own tests. The universal versions run into the same open
  transfer problem recorded in this repo as hypothesis (H).
- The stack's self-test kit (ProofGate Core, integrations/gategard-self-test/)
  lets any outside party run the real code and check every number claimed
  for it.
