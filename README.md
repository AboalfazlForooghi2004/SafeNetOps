# SafeNetOps

Dynamic Dependency Closure for Freshness-Aware Runtime Verification in Agentic Network Operations

Research by Abolfazl Foroughi.

## Motivation

A network operation may be approved using state that changes before execution. Even with complete modeled event delivery, refreshing only the dependencies of an earlier verification can miss newly relevant stale resources.

SafeNetOps explores demand-driven revalidation: repeat deterministic verification and refresh dirty resources encountered in the current read trace until no unrefreshed dirty resource remains, or observation becomes uncertain.

## Research findings

| Experiment | Reported finding |
| --- | --- |
| E13b | 19,936 synthetic cases per policy; 35 false approvals for the fixed-dependency baseline and zero for closure |
| E13c | 16 controlled Linux trials; four shadow legacy false approvals and zero closure false approvals |
| E14 | 32 scripted hosted-model steps without final probe loss |
| E15 | 16 matched-acquisition states; 172 native queries for closure, 76 for all-dirty and 288 for full refresh |

All-dirty refresh was cheaper overall in E15. Closure reduced collection requests in selected early-rejection cases. These are bounded experimental results, not guarantees of atomic execution, production safety or statistical superiority.

## Repository status

This is the public companion repository for the research preprint. The original implementation, raw logs and reproducibility bundle have not yet been released here. No independent live replication is claimed.

- [Research scope and limitations](docs/research.md)
- [Reproducibility and artifact status](docs/reproducibility.md)
- [Citation metadata](CITATION.cff)

The preprint is intended for Zenodo; its DOI will be added after publication.

## Author

Abolfazl Foroughi

## Licensing and research transparency

The planned manuscript license is CC BY-NC-ND 4.0. Code licensing will be finalized after reviewing the original source and third-party dependencies. AI assistance in research planning, experimental design, writing and development is disclosed in the manuscript. The preprint has not undergone formal peer review.
