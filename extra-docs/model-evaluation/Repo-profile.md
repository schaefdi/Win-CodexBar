# Repository profile: Win-CodexBar

- Repository: Win-CodexBar
- Agent entry file: none
- Profile written: 2026-12-23
- Verify commands confirmed: not yet

## What this repository is

A public repository that is a fork. GitHub names Rust as its main language. Its description on GitHub reads: "Show usage stats for OpenAI Codex and Claude Code, without having to login. But for Window-Native".

This profile was written on 2026-12-23 by the rollout tool of the `model_evaluation` repository, from the names and the contents of the files here. Nothing was built or run to write it. Correct whatever it got wrong.

## Agent entry file

None. This repository is a fork, and the files outside this folder are left as they are upstream, so that merges from upstream stay clean. No agent instruction file points to this folder.

The fork has `AGENTS.md` at the root.

To add the pointer, copy the block below into the agent instruction file and name that file on the line "Agent entry file" above.

```markdown
<!-- model-evaluation:begin -->
## Model evaluation protocol

Report work as done only together with evidence from running it: the commands and what they printed, or "inconclusive" with the check that could not run.

Read `extra-docs/model-evaluation/README.md` in these situations, and not before every task:

- A model, a model version or an effort setting that has not been used in this repository is about to do work here.
- Agent instructions, skills, prompts or harness settings in this repository are about to change.
- Verify commands are missing, or an agent is about to run unattended.

Check the folder with `python extra-docs/model-evaluation/verify.py`.
<!-- model-evaluation:end -->
```

## Verify commands

The commands below were detected from the files of the repository. They were not run when this profile was written. Run each one, correct the table, and then put the date on the line "Verify commands confirmed" above.

| Purpose | Command | Detected from |
| --- | --- | --- |
| Test | `cargo test` | `Cargo.toml` |
| Formatting | `cargo fmt --check` | `Cargo.toml` |
| Pipeline step | `cargo audit --file Cargo.lock` | `.github/workflows/ci.yml` |
| Pipeline step | `pnpm --dir apps/desktop-tauri audit --prod --audit-level high` | `.github/workflows/ci.yml` |
| Pipeline step | `cargo fmt --manifest-path rust/Cargo.toml --all --check` | `.github/workflows/ci.yml` |
| Pipeline step | `cargo clippy --manifest-path rust/Cargo.toml --all-targets --target x86_64-unknown-linux-gnu -- -D warnings` | `.github/workflows/ci.yml` |
| Pipeline step | `cargo test --manifest-path rust/Cargo.toml --target x86_64-unknown-linux-gnu` | `.github/workflows/ci.yml` |
| Pipeline step | `cargo test --manifest-path apps/desktop-tauri/src-tauri/Cargo.toml --target x86_64-unknown-linux-gnu` | `.github/workflows/ci.yml` |
| Pipeline step | `pnpm --dir apps/desktop-tauri run build` | `.github/workflows/ci.yml` |
| Pipeline step | `cargo clippy --manifest-path rust/Cargo.toml --all-targets --target x86_64-pc-windows-msvc -- -D warnings` | `.github/workflows/ci.yml` |

3 more candidates were found and left out to keep the table short.

## Actions that cannot be undone

Not listed yet. Until this section names each such action and the mechanism that gates it, every action that cannot be taken back needs the owner's approval: publishing, deploying, deleting data, rewriting history and spending money.

These files suggest where such actions happen, and are a starting point for the list:

- `.github/workflows/release-cli.yml`, a pipeline that releases, deploys or pushes
- `.github/workflows/release-windows.yml`, a pipeline that releases, deploys or pushes

## Existing product documents

No intent, decision or requirement documents for the product itself were found outside this folder.

## Evaluations

No evaluation has been recorded in this repository yet.
