# Agent instructions

Custom Terraform/OpenTofu provider for Kinsta hosting management.

## Org rules

The org engineering rules are the statements in [`blavity/governance`](https://github.com/blavity/governance/tree/main/statements) under `statements/`. Before a change to code, infrastructure, CI, auth, data handling, docs or dependencies, use the `statements` skill to load the domains the change touches. Outside a `blavity/governance` checkout, read the skill and the statement files with `gh`:

```bash
gh api repos/blavity/governance/contents/.claude/skills/statements/SKILL.md -H "Accept: application/vnd.github.raw"
gh api repos/blavity/governance/contents/statements/invariants.yaml -H "Accept: application/vnd.github.raw"
```

If a read fails, say so. Do not act on a rule from memory.

- An `enforced` statement blocks a merge. An `approved` statement is advice. If you depart from one, say why in the pull request.
- Cite a statement id, for example `api.openapi-contract`. ADRs are retired and are history only. Do not cite an ADR as a rule.
- Org rules change only through a pull request to `statements/` in `blavity/governance`. An org rule wins over a repo-local rule (`conventions-and-docs.org-rules-win`).

## Agents

An agent opens pull requests. One human merge is the approval. The session that wrote a change does not merge it. An agent never merges to a protected branch. A proposer is a registered machine identity or an owner-identity session (`invariant.merge-is-the-approval`, `agents.registered-proposer`).

## Invariants

These are copied from `statements/invariants.yaml`, and that file wins on any difference. Every invariant is `enforced`. If a change would break one, stop and say so. A departure is allowed only under an unexpired entry in `statements/exceptions.yaml` that names the invariant and covers the exact scope. Cite the entry id in the pull request.

<!-- invariants:infrastructure:begin -->

- **I1** `invariant.no-standing-infrastructure-credential`. People sign in with Google Workspace, directly or through Cloudflare Access in front of it, and Workspace enforces multi-factor authentication through 2-Step Verification. Agents and runners authenticate with OIDC or workload identity federation, and the sessions, tokens and grants issued to change infrastructure are short-lived. A static credential that can change infrastructure, such as a long-lived key or token, needs a registered exception. Production secret values are read only through a short-lived, scoped grant, or by the Pulumi Deployments run of the stack that holds them.
- **I2** `invariant.oidc-only-cloud-credentials`. Cloud credentials come from OIDC federation only, with no static cloud keys and no service-account keys. There are no IAM users, and the AWS root user has hardware MFA and no access keys. Doppler is the system of record for static secrets. Pulumi ESC brokers credentials and stores none. The one exception is the sealed break-glass credential of I3.
- **I3** `invariant.sealed-break-glass`. The break-glass credential is sealed, operated by a human, time-boxed, and independent of Pulumi Cloud and ESC. The GitHub `break-glass` team has no standing member. No agent or machine identity holds or invokes break-glass. Every read of the break-glass credential pages a human within minutes.
- **I4** `invariant.merge-is-the-approval`. One human merge is the approval. The session that wrote a change does not merge it. Pulumi Deployments runs every preview and every apply, and an apply runs from the merged tree. A merge, a schedule, or a button in the Pulumi portal starts an apply. A pull-request preview runs with the stack's Run-as identity, so only the owner and registered proposers can push branches. A write cloud credential trusts only the update operation of a Deployments run. No apply runs from a laptop, with one exception: a local apply under the break-glass credential during a Pulumi Cloud outage, written up afterward. Review stacks are allowed for stacks that are safe to create and destroy, and never for identity, access, secrets or shared clusters. An agent never merges to a protected branch and never holds an apply credential outside a Deployments run. A registered release App pushes version, changelog and lockfile commits that a merged pull request caused. It never pushes source changes. Dated exception: Atlantis applies OpenTofu stacks from an open pull request until 2027-06-30.
- **I5** `invariant.erasable-keys-off-locked-storage`. Key material that must be erasable never sits on locked storage. The home of a KMS key is settled before its first apply.
- **I6** `invariant.no-cross-application-token`. No org-wide or cross-application token. A new application gets no reach over an existing one. A non-production configuration never holds or references a production credential.
- **I7** `invariant.object-locked-backup-vaults`. Every backup vault bucket uses Object Lock in compliance mode, and each workload has its own bucket and key.
- **I8** `invariant.separate-immutable-audit-logs`. Audit logs are immutable and live in an account separate from the one they record.
- **I12** `invariant.post-quantum-cryptography-floor`. New public-key exchange uses hybrid ML-KEM (TLS 1.3 X25519MLKEM768 or SSH mlkem768x25519-sha256), and new public-key signatures use ML-DSA where the managed provider supports it. NIST P-384 or RSA-3072 is permitted only as a documented stopgap when the provider does not yet issue ML-DSA. Public-key uses present at the 2026-12-09 baseline are exempt until 2027-06-30 and must each carry a tracked, dated exception approved by the owner before then. Any new surface blocked by a provider must carry one from the start.

<!-- invariants:infrastructure:end -->

## Repo-local rules

These bind this repo only. An org rule wins on any conflict.

- - Rule in `AGENTS.md`: the public repo holds no internal names, hosts or identity paths beyond the listed baseline. (was `docs/adr/0001-host-organization-name-baseline.md`).

## Repository conventions

- Package manager: Go modules. `go test ./...` is the check when the module has tests.
- Layout: `docs/`.

## Agent environment

# Agent Guide — terraform-provider-kinsta

## Constitution check is mandatory

**Before making any change**, read the full constitution:

> `.specify/memory/constitution.md`

Every principle applies to every task. There are no exceptions scoped to
"small" or "quick" changes. If you have not read the constitution in this
session, read it now before proceeding.

---

## Repo at a glance

A Terraform provider for managing WordPress hosting via the MyKinsta API
(`api.kinsta.com/v2`). Single provider binary with two resources:

```
internal/
  client/         — HTTP client + types for MyKinsta API
    client.go
    client_test.go
  provider/       — Terraform resource implementations
    provider.go
    wordpress_site_resource.go
    wordpress_environment_resource.go
    (+ _test.go and _unit_test.go for each)

docs/resources/   — Terraform Registry documentation (one .md per resource)
examples/         — Example HCL configurations (one dir per resource)
specs/            — Architecture decisions and phase specs
```

Rules:
- `internal/client` and `internal/provider` MUST NOT import each other
  (provider imports client, never the reverse).
- Schema fields are a public API — see Principle II before touching any schema.
- `docs/resources/*.md` is the Terraform Registry doc surface — keep it in sync
  with the schema.

## Toolchain

| Command | What it does |
|---|---|
| `go vet ./...` | Static analysis |
| `go build ./...` | Compile |
| `go test ./internal/...` | Unit tests (no network required) |
| `golangci-lint run ./...` | Full lint suite (errcheck, staticcheck, gocritic, etc.) |
| `TF_ACC=1 go test ./internal/provider/ -v` | Acceptance tests (requires live credentials) |
| `go mod tidy` | Sync go.sum after dependency changes |

`golangci-lint` is enforced by a pre-commit hook (`.pre-commit-config.yaml`).
Zero issues is required — never add `//nolint` without a reason comment.

**Always run `go vet ./... && go build ./... && go test ./internal/... && golangci-lint run ./...`
before proposing a PR.** Never open a PR that fails CI.

## Commit format

```
type(scope): description
```

Valid scopes: `provider`, `client`, `wordpress-site`, `wordpress-environment`,
`wordpress-domain`, `wordpress-backup`, `wordpress-sftp`, `data-sources`,
`ci`, `docs`.

Commits without a valid scope break release automation.

## Every change requires a pull request

**Never commit directly to `main`.** All changes — including small fixes,
doc updates, and constitution-driven corrections — MUST go through a PR.

Workflow:
1. Create a feature branch: `git checkout -b fix/description` or `feat/description`.
2. Make changes, commit with a scoped conventional commit message.
3. Push and open a PR: `git push -u origin <branch> && gh pr create ...`.
4. Wait for human approval before merging.

There are no exceptions for "quick" or "trivial" changes. A direct push to
`main` is a process violation regardless of change size.

## Before opening a PR

1. `go vet ./... && go build ./... && go test ./internal/... && golangci-lint run ./...` passes cleanly.
2. Compliance Statement in the PR description — list each affected principle
   and confirm compliance or document a justified exception (required, not
   advisory).
3. If you changed schema fields: state the Principle II impact and semver bump.
4. If you added a Go dependency: include a Principle VII justification.
5. The PR description states that changes are agent-generated.
6. `git status` is clean and the branch is pushed.

A human maintainer must approve before merge. You may not self-approve or
dismiss reviews.

## Hard stops — ask before proceeding

Stop and ask the user if you encounter any of the following:

- A task that would remove, rename, or change the type of an existing schema
  field (Principle II — potential breaking change)
- A task that would add `ForceNew: true` to an existing field (Principle II —
  forces resource replacement for all users)
- A task that would add a new direct Go dependency (Principle VII)
- Ambiguous requirements where multiple interpretations are plausible
- A pre-existing CI failure or non-trivial bug
- Anything that would expand scope beyond what was explicitly requested

## What to do with pre-existing issues

- **Trivial** (stale comment, one-line lint fix): fix in the current PR.
- **Non-trivial**: open a GitHub issue with context and root cause, then
  continue. Do not silently work around or ignore (Principle X).

## Sensitive fields

Any schema field that accepts a credential or secret MUST have `Sensitive: true`.
Current sensitive fields: `api_key` (provider), `admin_password`, `admin_email`.
If you add a field that accepts a password, token, or key, `Sensitive: true` is
non-negotiable (Principle IV).

## Acceptance tests

Acceptance tests (`TF_ACC=1`) create real resources in a live Kinsta account
and will incur costs. They are not run in standard CI. When writing or updating
acceptance tests:

- Use `t.Skip` if `TF_ACC` is not set.
- Use `ImportStateVerifyIgnore` for write-only fields not returned by the API.
- Clean up resources in test cleanup functions.

## What this repo does not have

No MkDocs site, no integration test suite beyond acceptance tests, no
observability pipeline, no org-level CI secrets. If a task assumes otherwise,
stop and verify before implementing.

# Claude Code Instructions

## Constitution check is mandatory

**Before making any change**, read the full constitution:

> `.specify/memory/constitution.md`

Every principle applies to every task. There are no exceptions. If you have not
read the constitution in this session, read it now before proceeding.

## Task Master AI Instructions

**Import Task Master's development workflow commands and guidelines, treat as if
import is in the main CLAUDE.md file.**

@./.taskmaster/CLAUDE.md
