# Circular Place Architecture — 360°

**Status:** SPECIFIED. Runtime implementation NOT_YET_VERIFIED.

## 1. Coordinate model

Let the whole circular place be a closed angular domain:
`Θ = ℝ / 360°ℤ`.

Base addresses are:
`θᵢ = i° , i ∈ {0,1,...,359}`.

The registry contains 360 stable address records. The angular address is not by itself a semantic definition. Each point requires a separately grounded identity and content record.

The boundary is periodic:
`θ = 0° ≡ θ = 360°`.

No duplicate 360th point is created. The 360° boundary closes the circle.

## 2. Whole and local place

- **Whole Place:** the enclosing circular domain and its governing context.
- **Angular point:** an address in the whole domain.
- **Local Place:** a bounded context attached to a point, once its identity and boundary are established.
- **Nested Place:** a local place that contains its own points and relations.
- **Hyperlink:** a typed edge connecting stable place IDs.

A point is not automatically a local place with content. The point becomes a fully defined local place only when its Place tuple is populated and validated.

## 3. Point schema

```json
{
  "point_id": "PLACE-360-000",
  "angle_degrees": 0,
  "whole_place_id": "PLACE-WHOLE-001",
  "referent_id": null,
  "name": null,
  "semantic_type": null,
  "boundary": null,
  "content_ref": null,
  "source_refs": [],
  "relations": [],
  "nested_place_id": null,
  "status": "RESERVED"
}
```

Required fields for a populated point:
- stable point ID;
- referent identity and name/type;
- boundary/scope;
- source references or explicit derivation record;
- typed relations;
- epistemic status.

The Place tuple additionally records observer/base, substrate state, protocol, closure, persistence criterion, time window, unit system, comparison class, uncertainty model, and verification status when relevant to the domain.

## 4. Typed edge vocabulary

| Relation | Meaning | Must not be confused with |
|---|---|---|
| contains | whole/local containment | identity |
| part-of | component membership | containment in every context |
| adjacent-to | neighborhood in angular/topological space | semantic similarity |
| points-to | navigational hyperlink | derivation |
| derived-from | explicit transformation lineage | source quotation |
| overlaps | shared region or scope | equality |
| precedes | ordered process relation | spatial adjacency |
| depends-on | dependency | causal proof |

Every edge has its own ID, direction, source, scope, and evidence status. No relation is inferred solely from proximity.

## 5. Circular geometry and symmetry

The base address ring has equal angular increments. Rotating all angular addresses by the same offset preserves circular adjacency. This is a mathematical property of the coordinate representation, not a claim that all knowledge points are semantically equivalent or interchangeable.

A square or rectangular layout may be used for screen display, but it must not replace the circular Place model in the data architecture. Rendering layout and underlying topology are separate.

## 6. Recursive place generation

A point may resolve to a local place. That local place may define its own circular or otherwise explicitly typed coordinate structure. The geometry of a child place is not silently assumed to be identical to its parent. Each level has a stable ID, boundary, source lineage, and explicit containment relation.

## 7. Acceptance invariants

1. Exactly 360 base angular address records exist in the registry.
2. IDs are unique and stable.
3. Angles are integer degrees 0 through 359, with no duplicate 360° record.
4. Wraparound adjacency is defined: 359° is adjacent to 0°.
5. Every point has a status; empty points remain RESERVED.
6. Every populated point has a referent, boundary, and provenance.
7. Typed relations are not collapsed into identity.
8. A child place cannot be created without a parent relation and a defined boundary.
9. Numeric comparisons require compatible Place/protocol/unit metadata.
10. Source-internal claims remain source-internal unless independently evidenced.

## 8. Current implementation boundary

This specification and registry are static artifacts. They do not yet implement:
- live neural node activation;
- automatic semantic extraction;
- dynamic hyperlink generation;
- recursive graph traversal;
- neural orchestrator routing;
- UI projection synchronized with changing graph state.

Those capabilities remain NOT_YET_VERIFIED until executable modules and tests demonstrate them.
