---
name: airplai-cv-perception
description: "Use for AirPLAi CV design, debugging, implementation and review of perception components, sport configuration, graph wiring, Scene evidence, geometry, tracking, event inference and downstream attribution. Skip unrelated CV admin, styling and deployment-only work."
---

# Perception and Scene integration

Identify the owner and evidence flow during design. Verify them during implementation
or review. This skill alone does not initiate a full review, edits or compute.

## Find the owner

Pin the monorepo worktree, branch and revision. In `apps/airplai-cv/docs/`, read
the relevant sections of `perception-framework.md` and matching rows of
`perception-component-catalog.md`. Search by capability and consumer. Expand to
related entries when ownership is unclear. Consult `perception-components.md` for
integration gaps. Check other branches before declaring a capability absent.
The old research repository is historical. Verify against source, callers,
configuration and tests.

- Identify the existing measurement, tracker, association, geometry or query
  owner. Extend that owner where the contract fits. Challenge parallel pipelines,
  private schemas, duplicate inference and per-game constants. Explain any real
  capability gap and the smallest reusable extension.
- Separate shared mechanics from sport topology, dimensions and rules, venue
  appearance and run settings. Check effective configuration in the actual
  recipe. Keep sport-specific decisions in their policy or adapter.
- Trace producer, graph ports, selected recipe, pinned artifacts, reader and
  final consumer. Distinguish implemented, installed, consumed and quality-tested.
  Check affected live, replay and post-game paths where they differ.

## Follow the evidence

Read only the sections needed for the affected contract. Use `scene-queries.md`
for windows, coverage and association, and `scene-geometry.md` for assembly,
geometry and identity. Check the actual APIs and available evidence at that stage.

- Producers own their native observations. For assembled evidence use Scene
  moment, window and event queries such as `at`, `between` and `event_context`.
  Challenge downstream joins of raw documents, local reassembly or repeated
  whole-game scans. For bound flight experiments check the revision reader.
  If evidence is missing, locate the producer, assembly or query gap before
  adding a fallback. Avoid introducing circular dependencies upstream.
- Verify source, sample, revision and artifact bindings independently. Trace the
  event sample pin from its producer. Copying it from the Scene under test can
  hide a mismatch. Preserve native clocks, exact frame identity and inclusive
  source-time windows across sampling, cuts and clip offsets.
- Distinguish missing moments, unavailable capabilities, evaluated empty
  observations and measured negatives. Preserve observed versus projected or
  inferred positions, coordinate space, calibration validity and uncertainty.
  Check optional inputs both present and absent. Respect genuine required inputs.
- Scope track IDs to each camera shot. Keep roster identity separate.
  Follow actor policies through shared association export to the actual consumer.
  Separate event detection, classification and derived timing. For signal changes
  read the workspace `docs/guides/detection-signal-design.md` and check recall
  when evidence is missing or contradictory.

## Demonstrate integration

Choose the smallest real producer-to-consumer fixture that exercises the changed
boundary. Pair a valid case with a relevant counterexample such as a mismatched
sample, a sparse window, a reused track across cuts or absent calibration.
Check representative sports and equivalence when changing shared mechanics.
For public component changes follow the catalog maintenance section, check docs and
run the applicable catalog test. Inventory coverage alone cannot prove reuse.

State which consumer received which evidence and what remains unverified.
When a matching criterion and reference population define recall, lead with
recall percentage, matched/reference counts and misses, then precision, coverage
and cost. For continuous measurements compare like-for-like samples in native
units with counts and coverage.

Use the existing airplai-cv workflow for data and evaluation constraints. Keep
heavy work off the laptop and respect existing authorization for hosted work.
