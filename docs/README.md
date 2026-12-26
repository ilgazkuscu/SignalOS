# SignalOS Documentation

Use this page as the documentation table of contents. The repository contains
working notes and historical audits, but the documents below are the maintained
entry points.

## Understand The System

1. [Architecture](architecture.md)
2. [Repository map](repo-map.md)
3. [Data flow](data-flow.md)
4. [Domain models](domain-models.md)
5. [Scoring model](SCORING_MODEL.md)

## Build And Validate

- [Local development](local-development.md)
- [Configuration and environment](config-and-env.md)
- [Testing guide](testing-guide.md)
- [Validation playbook](validation-playbook.md)
- [Versioning and change control](versioning.md)
- [Agent workflow](agent-workflow.md)

## Operate SignalOS

- [Analyst workflow](ANALYST_WORKFLOW.md)
- [Expert handoff manual](EXPERT_HANDOFF_MANUAL.md)
- [Adapter guide](ADAPTER_GUIDE.md)
- [Known limitations](known-limitations.md)
- [Troubleshooting](troubleshooting.md)

## Model And Evidence

- [Backtesting](backtesting.md)
- [Calibration](calibration.md)
- [Evidence versus inference](geopolitical-thesis/evidence-vs-inference.md)
- [Causal graph](geopolitical-thesis/causal-graph.md)
- [Wording risk](wording-risk.md)

Planning notes and prompts live in [`internal/`](internal/). Desktop launchers live
in `scripts/launch/`.

Documents named as audits, logs, implementation summaries, or task plans are
historical evidence. They explain how decisions were made but do not override
the maintained architecture, module APIs, or versioning contract.
