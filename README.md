# .NET cross-platform validation laboratory (inert)

Replacement laboratory repository. Nothing from the previous laboratory carried over.

## Rules for use

- Inert payloads only. No credentials, no customer data, no unpublished exploit specifics.
- Never put a mechanism, a target or a finding name in a workflow name, commit message, branch
  name or log line. Payloads travel as repository secrets and only ciphertext is printed.
- Short-lived branches. Download evidence locally, then delete the branch, its runs and its
  artifacts.
- Run `aeora-run guard <dir>` before every push.

## Runner images

`ubuntu-latest` and `windows-latest` are x64; `macos-latest` is arm64. SDKs `10.0.404` and
`11.0.100` are preinstalled on all three - do not add a `dotnet-install` step for those versions.
