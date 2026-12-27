# mncs-learn

<!-- MNCS:generated:begin -->
## Project entry

Machine-native learning orchestration for heterogeneous micro-models, adaptive graphs, and evidence-driven state transitions: training as evidence-governed state transition across a heterogeneous computational graph.

```bash
bin/mncs-learn check --result-file target/learn-check.json
```

Declared capabilities (declarations do not establish execution health):

- `learning-protocol/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Machine-native learning orchestration for heterogeneous micro-models, adaptive graphs, and evidence-driven state transitions in the MNCS ecosystem.

> **Core thesis:** training is not parameter optimization. Training is **evidence-governed state transition across a heterogeneous computational graph**.

`mncs-learn` defines how MNCS components are allowed to change because of evidence. It is intentionally broader than gradient descent, backpropagation, epochs, batches, or even neural networks. A micro-model may be a tiny neural network, Bayesian estimator, prototype store, graph neighborhood, state machine, symbolic rule set, memory structure, mathematical function, controller, router, or another machine-native computational form. What they share is not a weight representation; they share a learning protocol.

This repository begins by making that protocol explicit and testable.

## Why this exists

Conventional ML frameworks tend to make the optimizer the center of training:

```text
loss -> backward -> optimizer.step
```

That is a useful implementation for one class of learner, but it is too narrow for the MNCS micro-model architecture. In MNCS, learning may change:

1. **Internal state** — parameters, prototypes, rules, thresholds, statistics, memories, transitions.
2. **Relationships** — edge strength, direction, type, confidence, eligibility, or decay between micro-models.
3. **Topology** — create, split, merge, specialize, retire, or reorganize micro-models.
4. **Routing** — change which observations reach which models and which neighboring models activate.

Gradient descent is therefore one learning operator among many, not the definition of learning.

## System boundary

The intended family-level separation is:

```text
outside world
    |
    v
mncs-ingest
    "What did we observe?"
    |
    v
machine-native observation / evidence
    |
    v
mncs-learn
    "What should change because of it?"
    |
    +--> adaptation proposals
    +--> evaluation / fitness
    +--> commit or reject
    +--> consolidation
    +--> topology / routing evolution
    |
    v
mncs-memory
    "What state and relationships persist?"
```

Other family members participate without collapsing these boundaries:

- **MNEL** supplies one or more learning mechanisms/backends. It does not define learning for every micro-model class.
- **mncs-language** should eventually express the learning contracts and operators natively. This repository does not invent unsupported MNCS syntax to pretend that work is already complete.
- **mncs-actions** proves the repository boundary and machine-verifiable invariants.
- **rights / provenance services** constrain whether evidence may be used, retained, propagated, or transformed.
- **mncs-fabric** may later schedule learning across heterogeneous workers and accelerators without changing the learning contract.

## The learning lifecycle

The native loop is not fundamentally an epoch loop. It is:

```text
OBSERVE
   |
   v
ROUTE
   |
   v
ACTIVATE
   |
   v
COMPARE
   |
   v
PROPOSE
   |
   v
TEST
   |
   v
ADAPT
   |
   v
CONSOLIDATE
```

A live learner may execute this one observation at a time. A GPU-backed neural micro-model may accumulate eligible observations and perform a batch update. A Bayesian node may update immediately. A graph node may reinforce an edge. A symbolic learner may defer until enough consistent evidence exists. The lifecycle stays the same while implementation strategy varies.

## The transactional rule

Observations do **not** mutate persistent model state directly.

```text
evidence
   |
   v
adaptation proposal
   |
   v
evaluation
   |
   +--> REJECT / DEFER
   |
   v
COMMIT
```

Every durable learning change should be attributable to a proposal and a decision. This makes learning inspectable, replayable, auditable, reversible where the underlying model permits it, and compatible with provenance and rights constraints.

The rule applies to all four mutation scopes: internal state, relationships, topology, and routing.

## Core machine-native objects

### Observation

A typed result from ingestion or another trusted producer. It carries payload plus confidence, provenance, rights, time/context, and enough structure for routing.

### Learning event

An observation promoted into the learning plane with desired effects and contextual information. Desired effects may include `remember`, `associate`, `predict`, `discriminate`, `generalize`, `specialize`, or other declared goals.

### Learnable capability

A micro-model advertises what it can consume, which learning operators it supports, how plastic it currently is, what timescales it participates in, and how improvement can be evaluated.

A universal `train()` method is deliberately avoided.

### Adaptation proposal

A candidate state transition. It names the target, operator, mutation scope/timescale, reason, expected effect, preconditions, patch/change description, and evidence ancestry.

### Fitness

Evaluation is multidimensional rather than forced into one scalar loss. A learner may care about prediction error, retrieval quality, relational consistency, compression, task success, stability, resource cost, or other declared dimensions and constraints.

### Evaluation

Compares the relevant before/after state or predicted effect and resolves the proposal to `commit`, `reject`, or `defer`.

## Learning operators

The initial operator vocabulary intentionally spans different learning families:

```text
gradient
hebbian
anti_hebbian
bayesian_update
prototype_update
centroid_update
nearest_neighbor
rule_induction
threshold_adaptation
state_transition_update
graph_edge_update
graph_pruning
reinforcement
memorization
forgetting
temporal_decay
replay
distillation
compression
node_split
node_merge
route_update
no_learning
```

The catalog is a capability vocabulary, not a claim that every operator is implemented here today. Operators are selected according to the target micro-model's declared capability and the learning event. `no_learning` is first class because retaining or reasoning over evidence does not imply permission or need to generalize from it.

See [`docs/operators.md`](docs/operators.md).

## Plasticity is state

Plasticity is not assumed constant. A micro-model can advertise and eventually adapt values such as:

- current plasticity,
- minimum/maximum bounds,
- novelty response,
- contradiction response,
- decay/consolidation behavior.

A young or uncertain model may be highly plastic. Repeated consistent evidence can reduce plasticity. Strong contradiction or distribution shift can raise it within policy bounds. This provides a native place to reason about stability, continual learning, and catastrophic forgetting without pretending one optimizer solves them all.

## Three learning timescales

`mncs-learn` distinguishes three timescales even when an implementation chooses to collapse them:

### Fast adaptation

Immediate or near-immediate updates such as edge reinforcement, short-term state, episodic capture, online statistics, or prototype movement.

### Consolidation

Periodic integration of accumulated evidence: deduplication, replay, distillation, strengthening stable structure, weakening noise, migration from episodic to semantic structures, or controlled compression.

### Evolution

Lower-frequency structural change: split/merge models, change model class, alter routing, retire nodes, create specialists, or reorganize topology.

## Micro-model birth, split, merge, and retirement

Topology is learnable state. A model that is forced to represent two stable modes may be better served by a split than by another parameter update. Two independently created models that converge may be merge candidates. A low-value model may decay or retire under policy.

These are not special cases outside training; they are structural learning operators with stronger evaluation and governance requirements.

## Heterogeneity by design

The same graph may contain:

```text
A -> tiny neural network
B -> Bayesian estimator
C -> finite-state machine
D -> semantic prototype
E -> episodic key/value memory
F -> decision tree
G -> mathematical function
H -> graph neighborhood
```

There is no requirement that these share parameters, tensors, optimizers, or even mathematical learning families. The shared abstraction is an evidence-governed state transition contract.

## Repository map

```text
AGENTS.md                     agent/contributor invariants
README.md                     project orientation
ROADMAP.md                    staged implementation path
mncs-boundary.json            machine-readable repository boundary
rfcs/0001-machine-native-learning.md
                              normative architectural RFC
spec/mncs-learn-v0.schema.json
                              bootstrap contract vocabulary
native/mncs/learn/           canonical native implementation:
  codes.mncs                  shared numeric vocabulary
  contract.mncs               eligibility/proposal/fitness/commit protocol
  centroid.mncs               nearest-centroid operator (operator 0)
  lifecycle.mncs            proposal and revision gates
  command.mncs              datasets, training, prediction and evaluation
  check.mncs                native suites and MNCS Actions aggregation
bin/mncs-learn                Gen-10 launcher
spec/operators.json           operator catalog
tests/sample-r2.json          known-answer artifact
examples/fox-learning-cycle.json
                              end-to-end heterogeneous example
docs/architecture.md          component model and mutation scopes
docs/operators.md             operator semantics
docs/integration.md           MNCS family boundaries
docs/PRESSURES.md             genuine language/runtime pressures
applications/                 native application descriptors
.github/workflows/            CI and family conformance
```

## What is actually implemented (v1)

Learning here means **evidence-governed state transition**, and v1
implements one complete path through it:

```text
typed dataset (mncs-data Table, digest-identified)
  -> eligibility (rights/kind/plasticity, native contract)
  -> proposal (operator envelope, native contract)
  -> training/update (native centroid_update)
  -> learned artifact (typed JSON: algorithm, classes, state,
     dataset digest, config, metrics, revision)
  -> prediction (nearest centroid + squared distance)
  -> held-out evaluation (accuracy, confusion, majority baseline)
  -> fitness decision (commit/reject/defer, native contract)
```

The first native learner is a **nearest-centroid classifier**
(`centroid_update`, internal scope, fast timescale): per-class counts
and feature sums, truncating integer centroids, checked arithmetic
(overflow is a structured reason, never a trap or NaN), ties resolving
to the lowest class index. State is `(count, sums)`, so incremental
update provably equals batch training — asserted by test, not assumed.
`no_learning` (operator 2) is the intentional no-op. The wider
23-operator vocabulary remains a registry; adapters land one at a time.

Datasets reuse `mncs-data` Tables (4 Int columns `[f0, f1, f2,
label]`, ≤16 rows); Missing/Invalid cells skip rows with counts,
never coerce to zero. Statistics reuse `mncs-math` checked ops.
Persistence is atomic JSON artifacts; Store generations remain the
long-term durability story (see `docs/PRESSURES.md`).

### Run Learn

Use a Gen-10 compiler on PATH with Test, Stdlib, Data, Math and Actions as sibling repositories.
Run from the Learn root. For a linked checkout, set MNCS_TEST_ROOT, MNCS_STDLIB_ROOT,
MNCS_DATA_ROOT, MNCS_MATH_ROOT and MNCS_ACTIONS_ROOT to the corresponding repository roots.

```bash
export MNCS_BIN="$(realpath "$(command -v mncs-gen10)")"
export MNCS_COMPILER_GRANT="compiler=$MNCS_BIN"
export MNCS_LIBRARY_PATH="${MNCS_STDLIB_ROOT:-../mncs-stdlib}/library"
bin/mncs-learn check --result-file target/learn-check.json --revision "$(git rev-parse HEAD)"
bin/mncs-learn train --file examples/two-class.json --name known --evaluate --held-out examples/held.json
bin/mncs-learn show state/artifacts/known-r4.json
bin/mncs-learn predict --artifact state/artifacts/known-r4.json --features 12,0
bin/mncs-learn evaluate --artifact state/artifacts/known-r4.json --file examples/held.json
bin/mncs-learn eligible --capability '{"model":1,"accepts_kind":0,"operator":0,"plasticity":[500,0,1000]}' --obs-kind 0
```

Training publishes a candidate artifact. An evaluation decision alone never mutates an active model.
With `--evaluate` alone, every third row is held out before fitting. Supply
`--held-out FILE` for a separate evaluation dataset. Feature order must match.
`--ndim` selects a leading subset. The dataset uses one to three distinct
feature names, up to sixteen rows of signed integers or nulls, integer labels,
and an optional label-name map (up to 4096 compact JSON bytes, with nonempty names up to 1024 bytes each). Use letters, digits, underscores and hyphens for artifact names.

The launcher selects its compiler via PATH. For a different state root, create
its artifacts and evaluations directories first and pass `--state-dir DIR` before
the command. Structured output paths must remain inside the working directory.
Linux CI verifies atomic publication and uploads the revision-bound check result.
Windows runs all four native suites and prediction from a known artifact.
The pinned Windows runtime cannot sync a directory after replacing a file.

## Normative status

The learning contract and its native tests govern eligibility, proposals, fitness
and revision advancement. The JSON schema describes the interchange vocabulary.

## Current definition of done

The foundation is considered healthy when:

- learning is not defined in terms of gradient descent or a universal `train()` method;
- all durable changes pass through proposal -> evaluation -> decision -> commit;
- internal, relationship, topology, and routing mutation are explicit;
- rights and provenance can prevent or constrain learning;
- heterogeneous micro-model capabilities can coexist;
- fast adaptation, consolidation, and evolution are distinguishable;
- the contract artifacts and examples are machine-checked;
- the repository produces an MNCS conformance result through `mncs-actions`.

## License

Apache-2.0.
