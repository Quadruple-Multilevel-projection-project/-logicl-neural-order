# Neural Wikipedia — Place 360

**Status:** FORMAL MODEL / implementation in progress  
**Core object:** 360 abstract, addressable Place anchors  
**Scope:** whole and particular place; circular closure; 2D/3D spatial embeddings; interiors, boundaries, surfaces, volumes, nested spaces, and typed hyperlinks.

## Purpose
This wiki defines a spatial knowledge architecture. Its 360 points are abstract anchors that can represent and connect the whole range of place structures—not merely 360 angular positions on one flat circumference. The circle remains the governing base form because the supplied *Etz Chaim* passage explicitly describes the space as circular and equal on every side. The 360° circle supplies closure and the first address model; the architecture extends into the interior and into three-dimensional and nested spatial structures.

The 360 index values are stable addresses, not physical angles, ontological ranks, or a claim that reality contains only 360 places. Each anchor may resolve to a source-grounded page with its own spatial type, boundary, coordinate frame, content, and relations. Unassigned anchors stay unassigned.

## Main navigation

- [Place 360 — the abstract spatial field](PLACE_360_SPATIAL_FIELD.md)
- [Principle of the Universal and Particular Place — Place Superposition](PLACE_SUPERPOSITION_PRINCIPLE.md)
- [Research Catalogue — Place, Space, Totality, and Superposition](PLACE_RESEARCH_CATALOGUE.md)
- [Place: source basis and epistemic definition](PLACE_SOURCE_AND_EPISTEMIC_DEFINITION.md)
- [Circular and three-dimensional architecture](CIRCULAR_PLACE_360_ARCHITECTURE.md)
- [360 abstract anchor registry](PLACE_360_POINT_REGISTRY.json)
- [Neural place-generation algorithm](NEURAL_PLACE_GENERATION_ALGORITHM.md)
- [Source/interpretation/implementation boundaries](EVIDENCE_AND_BOUNDARY_RULES.md)
- [Oral transmission, source authority, asmachta and Talmudic method](ORAL_TRANSMISSION_SOURCE_AUTHORITY_AND_TALMUDIC_METHOD.md)
- [Foundational axioms — staged disclosure and recipient readiness](NEURAL_WIKIPEDIA_AXIOMS.md)
- [Image assets and provenance](IMAGE_ASSET_REGISTER.md)

## Architecture at a glance

```mermaid
flowchart TB
  W[Whole Place] --> C[Circular closure / 360 base form]
  C --> F[Abstract spatial field]
  F --> A[360 abstract address anchors]
  F --> B[Boundary / circumference]
  F --> I[Interior / disk / region]
  F --> S[Sphere surface]
  F --> V[Sphere volume / 3D interior]
  F --> N[Nested and embedded places]
  A --> H[Typed hyperlinks]
  H --> P[Parent / part / contains / intersects / projects]
  A --> R[Source lineage and validation]
  N --> X[Further local spatial structures]
```

## Core invariants

1. The circle is the governing base form, not a restriction to a flat ring.
2. The 360 anchors are abstract addresses; index does not equal angle or meaning.
3. The field includes boundaries and interiors, 2D regions, 3D surfaces and volumes, and explicitly declared nested/embedded structures.
4. Circle, disk, sphere surface, sphere volume, center, and nested place are distinct types.
5. Every spatial assignment declares dimensionality, topology, coordinate frame, and boundary where relevant.
6. Typed hyperlinks preserve containment, part-of, boundary-of, interior-of, surface-of, center-of, intersection, overlap, adjacency, embedding, and projection as distinct relations.
7. Source cosmological claims remain distinct from engineering mappings.
8. Multiverse models may be represented as separate domains, but this architecture does not prove a multiverse.
9. Unassigned anchors remain UNASSIGNED; no meanings are invented.
10. Neural runtime, automatic generation, and semantic completeness are not claimed before executable implementation and tests.

## What the 360 anchors represent

The 360 IDs are the addressable skeleton of the wiki. A point is not merely a dot in a drawing: it can open a complete page describing a referent, spatial role, scope, coordinate frame, source, and typed links. A place may itself contain further places and spatial structures. This recursive whole/part architecture allows a point to resolve to a local circle, a region within a sphere, a surface, a volume, or another defined topology—only when the relevant source or explicit derivation supports that assignment.

## Source and interpretation boundary

The supplied *Etz Chaim* passages describe circular space and distinguish an inclusive particular from the many worlds/particulars extending from it. The extension to 360 abstract anchors, 3D spatial embeddings, recursive graph records, and neural page generation is an engineering formalization, not a verbatim statement from the source.

## Current implementation status

This is a documentation/data-model update. A running neural engine, automatic page generation, 3D renderer, live graph traversal, and verified multiverse-related physical model remain NOT_YET_VERIFIED.
