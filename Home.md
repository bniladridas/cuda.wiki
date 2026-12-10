# CUDA Repository Workflows

This wiki documents the GitHub Actions workflows and repository automation in [`bniladridas/cuda`](https://github.com/bniladridas/cuda).

Workflow YAML and source code remain the source of truth. This page is an overview.

## Repository

- [Repository](https://github.com/bniladridas/cuda)
- [README](https://github.com/bniladridas/cuda/blob/main/README.md)
- [GitHub Actions](https://github.com/bniladridas/cuda/actions)
- [Workflow definitions](https://github.com/bniladridas/cuda/tree/main/.github/workflows)
- [Documentation](https://github.com/bniladridas/cuda/tree/main/docs)

## 1. CI and validation

| Workflow | Purpose |
|---|---|
| `ci` | CPU build, reference tests, formatting, static analysis, automation tests. |
| `cuda-compile` | Compiles CUDA kernels and GPU test executables without a physical GPU. |
| `gpu` | GPU correctness tests and benchmarks on a self-hosted NVIDIA runner. |
| `codeql` | Scheduled C/C++ static analysis. |

The GPU workflow is gated by `CUDA_CI_ENABLED`. It is not evidence of runtime validation until it runs on a working NVIDIA device.

## 2. Pull request automation

| Workflow | Purpose |
|---|---|
| `confidence` | Advisory confidence summary from configured checks. |
| `scopeguard` | Compares declared scope with changed files. |
| `format` | Reports formatting issues; supports approval-gated commits. |
| `squash` | Guarded squash-merge after explicit maintainer approval. |
| `rebase` | Updates an eligible PR branch after maintainer approval. |
| `codex` | Requests a Codex review when the configured label is applied. |
| `lock` | Locks a PR conversation only after merge. |

## 3. Issue and repository maintenance

- **Label review:** evaluates issue labels via the reusable engine in [`labels/`](https://github.com/bniladridas/cuda/tree/main/labels).
- **Issue landing:** generates reports for issues linked to merged PRs. Closure is a separate, gated operation.

## Operating principles

- Review before action: advisory checks do not approve or merge PRs.
- Explicit approval: PR-modifying operations require their own approval.
- Limited permissions: workflows use only needed permissions.
- Human oversight: automation does not replace maintainer review or branch protection.
- Verifiable results: reports describe what was actually tested or changed.

## CUDA validation levels

| Check | Establishes |
|---|---|
| CPU build and tests | Host-side compilation and CPU reference correctness. |
| CUDA compilation | CUDA source and device-code compilation. |
| GPU correctness tests | Runtime behavior on an actual NVIDIA device. |
| GPU benchmarks | Measured performance on recorded hardware and software. |

CUDA compilation is not GPU runtime validation.

## Supporting documentation

- [Hardware and GPU runner setup](https://github.com/bniladridas/cuda/blob/main/docs/hardware.md)
- [Benchmark methodology](https://github.com/bniladridas/cuda/blob/main/docs/methodology.md)
- [Public API and error handling](https://github.com/bniladridas/cuda/blob/main/docs/api.md)
- [PR Confidence](https://github.com/bniladridas/cuda/blob/main/docs/confidence.md)
- [Formatting repair](https://github.com/bniladridas/cuda/blob/main/docs/format.md)
- [Squash-merge policy](https://github.com/bniladridas/cuda/blob/main/docs/squash.md)
- [Codex review setup](https://github.com/bniladridas/cuda/blob/main/docs/codex.md)
- [Language roadmap](https://github.com/bniladridas/cuda/blob/main/docs/language-roadmap.md)

## Source code

- [`confidence/`](https://github.com/bniladridas/cuda/tree/main/confidence)
- [`scopeguard/`](https://github.com/bniladridas/cuda/tree/main/scopeguard)
- [`format/`](https://github.com/bniladridas/cuda/tree/main/format)
- [`squash/`](https://github.com/bniladridas/cuda/tree/main/squash)
- [`rebase/`](https://github.com/bniladridas/cuda/tree/main/rebase)
- [`labels/`](https://github.com/bniladridas/cuda/tree/main/labels)
- [`landing/`](https://github.com/bniladridas/cuda/tree/main/landing)

Workflow configuration lives in [`.github/workflows/`](https://github.com/bniladridas/cuda/tree/main/.github/workflows).

## Keeping this wiki accurate

When a workflow changes, update its documentation if purpose, trigger, permissions, approvals, or behavior change. Refer to current workflow YAML and source code rather than relying solely on this overview.
