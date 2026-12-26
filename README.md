# Engineering Standards

[한국어](README.ko.md) · **English**

> Shared pull request checks for repositories using GitHub Actions: a reusable "engineering policy observation" workflow.

![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF)
![Reusable workflow](https://img.shields.io/badge/workflow-reusable-lightgrey)
![Linter](https://img.shields.io/badge/lint-actionlint-informational)

## What it does

The reusable workflow `.github/workflows/policy-observation.yml` runs `actionlint` on added or modified candidate workflow files with a clean configuration, and reports changes to CI definitions, repository policy and verification inputs in the job summary. It compares the PR merge tree with its base parent.

- A lint violation **fails** the check.
- A change in a listed review path asks for review but does **not** fail it.

## Architecture

```mermaid
flowchart LR
  pr[Pull request in a consumer repo] --> caller[Caller workflow<br/>pull_request · contents: read]
  caller -- "uses: ...policy-observation.yml@pinned-SHA<br/>with: profile" --> wf[Reusable workflow<br/>this repository]
  wf --> lint[actionlint on changed workflows]
  wf --> paths[Review-path classification by profile]
  lint --> summary[Job summary]
  paths --> summary
```

## Usage

Call it from an unconditional `pull_request` workflow with `contents: read`, and pin the reusable workflow to a full, reviewed commit SHA. Choose a profile by the repository's build stack:

| Profile | Additional review paths |
| --- | --- |
| `windows-dotnet-node` | PowerShell verification, .NET and Node build inputs, contracts and tests |
| `mixed-native-dotnet` | Native/.NET build inputs, container definitions, generators and tests |
| `dds-contract` | DDS schemas, generated interfaces, SDK build definitions and tests |
| `offline-packaging` | Build, manifest, package verification and container definitions |
| `standard` | Common dependency, build, configuration and test inputs |
| `standards` | This repository's documentation |

Keep the repository's existing required build and test checks; each repository decides whether this check is required for merging. For private repositories with selected Actions, a byte-for-byte local copy at `.github/workflows/engineering-policy.yml` can be called without widening the Actions allowlist.

## Review and rollout

Open a pull request for a workflow reference update, confirm the existing required checks and the new observation both run against the candidate, and read the job summary for the profile and review counts before merging. To roll back, remove the caller in a pull request, then remove the old workflow reference from the Actions allowlist once the caller is gone. When upgrading, allow the old and new references during the transition.

## Requirements

A GitHub repository with Actions enabled. No local tooling is needed; `actionlint` runs inside the workflow.

## License

No license file is present in this repository, so all rights are reserved by the owner by default.
