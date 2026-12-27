# qyro-collaboration

Q1 collaboration hub: roadmap, task claims, contributors, and test-resource support.

Code and precision evidence live in [qyro-ascend](https://atomgit.com/GewisLab/qyro-ascend) ([GitHub mirror](https://github.com/GewisLab/qyro-ascend)). No-Docker one-command environment provisioning lives in [qyro-env](https://atomgit.com/GewisLab/qyro-env) ([GitHub mirror](https://github.com/GewisLab/qyro-env), renamed from `q1-docker`). The federated engineering loop kernel and skills live in [qyro-ascend-loop](https://atomgit.com/GewisLab/qyro-ascend-loop) ([GitHub mirror](https://github.com/GewisLab/qyro-ascend-loop)). This repository does not duplicate training code, weights, or official assets.

- Primary repository (commits): [AtomGit / GewisLab/qyro-collaboration](https://atomgit.com/GewisLab/qyro-collaboration)
- Mirror (issues and discussion): [GitHub / GewisLab/qyro-collaboration](https://github.com/GewisLab/qyro-collaboration)
- Maintainer: GewisLab · [@hackerjackL](https://github.com/hackerjackL)

## Goals

- Reproducible GPU/NPU benchmarks and replayable precision logs;
- NPU policy, PPO, ONNX, and rigid-body dynamics operators;
- A staged path from operator parity to hybrid physics and end-to-end validation;
- Small upstream PRs for generic capabilities.

Operator results are not full NPU physics. Warp CPU replay is not NPU dynamics. Mass Matrix is currently slower than MuJoCo CPU.

## Tasks

| Task | Type | Status |
|---|---|---|
| Dynamics input contracts and invalid-input tests | CPU / Python | Open |
| Operator parity on non-reset golden trajectory states | CPU / MuJoCo | Open |
| Separate kernel, API, allocation, and transfer timings | Python / Profiling | Open |
| Contact-free hybrid step: FK → RNEA → integration → obs/reward | NPU / Physics | Discussion |
| Paired GPU/NPU evaluation with identical checkpoints and actions | GPU + NPU | Needs resources |
| Small upstream PRs for device abstraction, benchmark schema, and parity tools | Upstream | Discussion |

Open an issue with the task, available time, and required hardware. External contributors (Windows / CPU / pure GPU / pure NPU) only need AtomGit access — PRs relay across hardware tiers via `qyro-ascend-loop`, with important binary artifacts tracked in-repo via Git LFS. Code review, reproduction, and documentation are equally welcome.

## Collaboration and support

We welcome short-term GPU/NPU time, CPU runners, model API credits, and institutional research collaboration. Please do not post credentials in public issues.

See the [collaboration guide](docs/COLLABORATION.md), [roadmap](ROADMAP.md), and [maintenance notes](MAINTENANCE.md).

## License

Original documentation is [Apache-2.0](LICENSE). Referenced projects retain their licenses. Official Q1 assets are not redistributed here.
