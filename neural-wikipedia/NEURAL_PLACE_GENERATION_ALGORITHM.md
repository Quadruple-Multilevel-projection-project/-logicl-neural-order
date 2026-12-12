# Neural Place Generation Algorithm

**Status:** SPECIFIED / algorithm contract; executable runtime NOT_YET_VERIFIED.

## Purpose

Generate wiki pages and graph nodes for the 360 abstract Place anchors and for spatial structures contained within them. The algorithm must not treat the anchors as 360 points on a circumference. It must support the circle as the governing base form while separately representing interiors, surfaces, volumes, nested spaces, and explicitly declared spatial topologies.

## Inputs

- exact source object or explicitly declared design request;
- parent/whole Place ID;
- source/provenance references;
- target referent and semantic type;
- spatial role (whole, part, boundary, circumference, interior, surface, volume, center, nested place, intersection, etc.);
- dimensionality and topology, when grounded;
- coordinate frame and closure/boundary definition, when relevant;
- typed relation rules;
- validation profile.

## Generation pipeline

1. Capture exact source and location.
2. Extract entities, predicates, relations, scope, and explicit spatial statements.
3. Assign stable IDs and typed labels; reject collisions.
4. Distinguish the represented referent from its geometric/wiki representation.
5. Define bounded context, parent, closure, and relevant observer/substrate fields.
6. Classify spatial role: boundary, interior, surface, volume, center, whole, part, or relation.
7. Declare dimensionality/topology only when supported; do not infer a sphere from a circle or a volume from a surface.
8. Assign the referent to one of the 360 abstract IDs. The anchor index is not a coordinate or meaning.
9. Create the point/page record with identity, scope, spatial type, provenance, and status.
10. Create typed hyperlinks to parent, whole, contained places, sources, and related anchors.
11. Build nested places only when source or approved derivation defines child context and boundary.
12. Validate uniqueness, spatial typing, topology, coordinate compatibility, source lineage, and relation consistency.
13. LOCK only if required invariants pass; otherwise preserve OPEN / UNASSIGNED and record the failed condition.
14. Render the article, graph links, and spatial views from validated records.
15. Persist inputs, transformation version, output IDs, sources, validation results, and status.

## Pseudocode

```text
function generate_place(source, parent, anchor_id, spatial_rules):
    source_record = capture_exact_source(source)
    extracted = extract_distinctions(source_record)
    if extracted.has_unresolved_source_conflict:
        return ABSTAIN("source conflict")

    referent = identify_and_type_referent(extracted)
    if referent.missing_or_ambiguous:
        return ABSTAIN("referent not grounded")

    spatial_role = classify_spatial_role(extracted, spatial_rules)
    geometry = declare_geometry_only_if_supported(
        spatial_role, dimensionality, topology,
        coordinate_frame, boundary
    )

    place = define_bounded_context(referent, parent, geometry)
    if place.missing_required_boundary_or_context:
        return ABSTAIN("place boundary/context missing")

    point = bind_to_abstract_anchor(anchor_id, referent, place)
    edges = create_only_supported_typed_edges(point, extracted, parent)

    result = validate(point, geometry, edges, source_record, spatial_rules)
    if not result.all_required_invariants_pass:
        return ABSTAIN(result.failed_conditions)

    lock(point, geometry, edges)
    return project_with_provenance(point, geometry, edges)
```

## Error states

UNKNOWN_SOURCE; SOURCE_CONFLICT; IDENTITY_COLLISION; REFERENT_AMBIGUOUS; PLACE_BOUNDARY_MISSING; SPATIAL_ROLE_UNDEFINED; DIMENSIONALITY_UNSUPPORTED; TOPOLOGY_UNSUPPORTED; COORDINATE_FRAME_MISSING; INVALID_EDGE_TYPE; UNSUPPORTED_DERIVATION; PROVENANCE_BROKEN; VALIDATION_FAILED.

## Required tests

- 360 unique abstract anchor IDs.
- No implicit conversion of anchor index to degrees.
- No implicit conversion of circle to sphere or surface to volume.
- Boundary/interior/surface/volume type separation.
- Nested-place parent/boundary validation.
- Typed-edge preservation.
- Stable IDs across re-runs.
- Missing-source and missing-boundary ABSTAIN.
- Source-to-page and page-to-source traceability.
- Deterministic output for identical input and rules.
