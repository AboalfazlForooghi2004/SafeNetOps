# Research scope

The verifier operates on a bounded forwarding projection: a fixed graph, exact-prefix route candidates, modeled links and two endpoints.

## Verification procedure

1. Bind the baseline certificate to the cached projection and observation checkpoint.
2. Identify dirty resources using observer counters and conservative invalidation.
3. Reuse an unaffected valid certificate, or evaluate with read tracing.
4. Refresh newly encountered dirty resources and repeat.
5. Reject on observed instability or uncertainty.
6. For admitted dirty operations, materialize and recheck the complete projected recovery preimage before applying the bounded change.

Conditional equivalence to full evaluation depends on deterministic verification, conservative invalidation and stable current reads. The worker's cooperative concurrency control does not serialize independent kernel writers.

## Limitations

The model excludes general policy routing, ECMP, longest-prefix matching and routing convergence. Observation gaps may remain undetected. Compensation is conditional, not atomic rollback. Live tests are controlled single-host experiments; 24-node E15 cases are simulated. No claim of general forwarding safety or statistically established speedup is made.
