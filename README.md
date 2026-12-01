# Engineering Standards

Shared pull request checks for repositories using GitHub Actions.

## Engineering policy observation

The reusable workflow runs `actionlint` against the candidate workflow files and reports changes to CI definitions, repository policy and verification inputs in the job summary. It compares the PR merge tree with its base parent. A lint violation fails this check. A change in a listed path asks for review and does not fail it.

Use this from an unconditional `pull_request` workflow with `contents: read` and pin the reusable workflow to a full reviewed commit SHA. Choose a profile by the repository's build stack:

| Profile | Additional review paths |
| --- | --- |
| `windows-dotnet-node` | PowerShell verification, .NET and Node build inputs, contracts and tests |
| `mixed-native-dotnet` | Native/.NET build inputs, container definitions, generators and tests |
| `standards` | This repository's documentation |

Keep the repository's existing required build and test checks. During rollout, the observation check is advisory for merging. A caller PR can edit or omit its workflow, so this check cannot enforce independent review of changes to CI. Use the hosted runner for this check and keep any site-specific SDK, network addresses, exceptions and credentials in the authorized internal environment.

## Review and rollout

Open a pull request for a workflow reference update. Confirm the existing required
checks and the new observation both run against the candidate. Read the observation
job summary for the profile and review counts before merging.

To roll back an adoption, remove the caller in a pull request, then remove the old
workflow reference from the repository's Actions allowlist when the caller is gone.
When upgrading instead, allow the old and new references during the transition.
