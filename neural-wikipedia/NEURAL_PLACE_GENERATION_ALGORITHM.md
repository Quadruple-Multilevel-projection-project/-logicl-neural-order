# Neural Place Generation Algorithm

**Status:** SPECIFIED / algorithm contract; executable runtime NOT_YET_VERIFIED.

## Inputs

- source object or explicitly declared design request;
- parent Place ID;
- source/provenance references;
- requested topology (circle for this 360° base architecture);
- boundary/closure definition;
- identity and type;
- relation rules;
- validation profile.

## Generation pipeline

1. **Capture source** — retain the exact source and source location. Do not paraphrase before capture.
2. **Extract distinctions** — identify entities, predicates, relations, scope, and explicit spatial statements.
3. **Name and type** — assign stable IDs and typed labels; reject collisions.
4. **Define Place** — create the bounded context and its closure, persistence rule, protocol, and relevant observer/substrate fields.
5. **Assign circular address** — map the place to an angular address only after the address-space rule is defined. The address does not create meaning.
6. **Create point record** — instantiate the point schema with provenance and epistemic status.
7. **Create typed hyperlinks** — connect to parent, whole, neighboring points, sources, and related places using explicit relation types.
8. **Build nested places** — only when a source or approved derivation defines a child context and boundary.
9. **Validate** — check uniqueness, closure, topology, source lineage, relation typing, and naming/place requirements.
10. **LOCK or ABSTAIN** — commit only if all required invariants pass; otherwise preserve the draft as OPEN / NOT_YET_VERIFIED and record the failed condition.
11. **Project to wiki UI** — render page text and navigation from the validated graph records, preserving reverse traceability.
12. **Record receipt** — persist input IDs, transformation version, output IDs, source refs, validation results, and status.

## Pseudocode

```text
function generate_place(source, parent, topology, rules):
    source_record = capture_exact_source(source)
    extracted = extract_distinctions(source_record)
    if extracted.has_unresolved_source_conflict:
        return ABSTAIN("source conflict")

    identity = assign_name_and_type(extracted)
    if identity.collision or identity.missing:
        return ABSTAIN("identity not grounded")

    place = define_place(identity, extracted.scope, rules.place_contract)
    if place.missing_required_boundary or place.missing_required_context:
        return ABSTAIN("place boundary/context missing")

    address = allocate_address(parent, topology, rules.address_policy)
    point = create_point(identity, place, address, source_record)

    edges = create_only_supported_typed_edges(point, extracted, parent)
    child_places = create_only_source_grounded_children(extracted)

    result = validate(point, edges, child_places, rules)
    if not result.all_required_invariants_pass:
        return ABSTAIN(result.failed_conditions)

    lock(point, edges, child_places)
    return project_with_provenance(point, edges, child_places)
```

## Error states

- UNKNOWN_SOURCE
- SOURCE_CONFLICT
- IDENTITY_COLLISION
- PLACE_BOUNDARY_MISSING
- TYPE_UNDEFINED
- ADDRESS_COLLISION
- INVALID_EDGE_TYPE
- UNSUPPORTED_DERIVATION
- INCOMPATIBLE_COMPARISON_CONTEXT
- PROVENANCE_BROKEN
- VALIDATION_FAILED

Every error must retain the source and failed predicate. No fallback may invent a value.

## Required tests

- 360 unique angular IDs.
- 0°/360° closure equivalence.
- wraparound adjacency.
- stable IDs across re-runs.
- duplicate identity collision rejection.
- empty-source ABSTAIN.
- missing-boundary ABSTAIN.
- source-to-page and page-to-source traceability.
- typed-edge preservation.
- child place containment validation.
- deterministic output for identical input and rules.
