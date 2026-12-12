# Neural Wikipedia — Place Architecture (360°)

**Status:** SPECIFIED / first implementation slice committed for review  
**Scope:** circular place model, 360 addressable angular positions, nested local places, and provenance-preserving hyperlinks.

## Purpose

This wiki models **Place** as a whole-and-part structure. The circle is the governing geometric form in this project because the supplied *Etz Chaim* passage describes the vacant space as circular and equal on every side: “וזה מקום החלל הוא עגול בהשואה אחת מכל צדדיו”. The passage is a source-internal statement in the Ari's cosmological account. The wiki records that source claim faithfully and separately marks the engineering mapping built from it.

The 360° representation is therefore used as a circular coordinate/addressing architecture, not as a claim that the source explicitly enumerates 360 metaphysical parts.

## Main navigation

- [Place: source basis and epistemic definition](PLACE_SOURCE_AND_EPISTEMIC_DEFINITION.md)
- [Circular 360° architecture and point schema](CIRCULAR_PLACE_360_ARCHITECTURE.md)
- [360-point address registry](PLACE_360_POINT_REGISTRY.json)
- [Neural place-generation algorithm](NEURAL_PLACE_GENERATION_ALGORITHM.md)
- [Source/interpretation/implementation boundaries](EVIDENCE_AND_BOUNDARY_RULES.md)
- [Image assets and provenance](IMAGE_ASSET_REGISTER.md)

## Architecture at a glance

```mermaid
flowchart TB
  W[Whole Place / circular domain]
  W --> C[360° address space]
  C --> P[Addressable point]
  P --> L[Local Place]
  L --> N[Nested points and sub-places]
  P --> H[Hyperlinks to related points]
  P --> S[Source and provenance]
  P --> V[Validation / LOCK / ABSTAIN]
```

Each point is an addressable place record, not merely a dot on a picture. A point resolves to its own bounded content, outgoing and incoming relations, source lineage, and status. A local place may itself contain a further circular address space. This is recursive containment, not an assertion that all places have identical contents.

## Core invariants

1. **Whole/part distinction:** a point is not identical to the whole circle.
2. **Circular closure:** angular addresses wrap around at 360°; 0° and 360° are the same angular boundary, not two different places.
3. **Equal angular step:** the base address layer uses 1° increments as a coordinate convention. This does not prove equal semantic size or equal content.
4. **No forced content:** an unpopulated point remains RESERVED / NOT_YET_VERIFIED. Never invent its subject.
5. **Nested place:** a point may contain a local place only when its boundary, identity, and source are defined.
6. **Typed relations:** contains, part-of, adjacent-to, points-to, derived-from, and overlaps remain distinct.
7. **Provenance:** source text, extraction, formalization, derivation, mapping, implementation, and verification are separate states.
8. **No source promotion:** the Ari's cosmological description is not silently converted into an empirical physical claim or a proven computer algorithm.

## First implementation scope

This commit establishes the wiki entry point, a circular place schema, a 360-address registry, a generation algorithm specification, evidence rules, and an image asset register. It does **not** claim a running neural engine or 360 semantically populated articles.

## Governing WANGA alignment

The upper triad remains Neural Wikipedia, Neural Index, and Neural Orchestrator. The place wiki is the knowledge/source environment; the index resolves stable IDs and relations; the orchestrator routes extraction, formalization, validation, and rendering. Every displayed item must retain source lineage. Missing source or missing rule triggers ABSTAIN rather than plausible completion.
