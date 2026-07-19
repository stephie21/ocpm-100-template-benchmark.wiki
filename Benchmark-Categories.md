The 100 templates are grouped according to the mathematical structure of the underlying OC-DFG/OCPM question.

The goal is not to collect arbitrary analyst questions. Instead, the benchmark covers graph-structured process-mining operations that can be instantiated from OCEL-derived metadata and checked against deterministic reference values.

## Category 1: Local node and activity metrics

These templates test local properties of individual activities from the perspective of a selected object type.

Typical metrics include:

- in-degree
- out-degree
- node weight
- start frequency
- end frequency
- object frequency

This category answers questions such as:

> What is the object-type-specific end frequency of activity X?

## Category 2: Edge and temporal metrics

These templates focus on directly-follows relations between activities.

Typical metrics include:

- edge weight
- edge duration
- waiting time
- lead time
- aggregated temporal values such as `sum`, `avg`, `min`, and `max`

This category answers questions such as:

> Which directed transitions have a positive average waiting time for object type X?

## Category 3: Path structures and reachability

These templates test graph-theoretic reasoning over the OC-DFG beyond single nodes or direct edges.

Typical structures include:

- path existence
- direct reachability
- indirect reachability
- transitive closure
- shortest path distance
- loops
- reachable activity sets

This category answers questions such as:

> Is activity Y reachable from activity X for a selected object type?

## Category 4: Multi-object interaction patterns

These templates address the object-centric part of the benchmark.

Typical structures include:

- object-type co-occurrence
- activity-level co-occurrence
- convergence patterns
- divergence patterns
- synchronization-related structures
- multi-object interaction counts

This category answers questions such as:

> Which activities involve multiple object types or show object-type interaction patterns?

## Why these categories?

The categories follow the increasing structural complexity of object-centric process analysis:

1. **Nodes**: local activity properties
2. **Edges**: directly-follows relations and temporal behavior
3. **Paths**: graph reachability and structural relations
4. **Objects**: multi-object interaction and synchronization patterns

This structure makes the benchmark reproducible. Each question is generated from a mathematical graph template rather than written freely by hand.