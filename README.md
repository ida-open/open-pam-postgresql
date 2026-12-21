# Open PAM PostgreSQL Adapter

**Language:** [Deutsch](README.de.md)

## What is Open PAM PostgreSQL Adapter?

The Open PAM PostgreSQL Adapter is intended to become an independently
publishable library for granting, reconciling, and revoking time-limited
privileged rights in PostgreSQL. Open PAM approves privileged access
(`AccessGrant`) and defines the desired state, approvals, adoption, and
verification; the adapter is intended to implement the product-independent
target contract for rights targets without its own runtime or database and
without changes to the core. It manages role memberships and object privileges
within the approved cluster scope; credential issuance, session termination,
DDL, and rights of the `PUBLIC` role are outside its scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open PAM PostgreSQL Adapter?

PostgreSQL privileges have no built-in expiry, and rights can be inherited
through role memberships. This adapter is intended to manage exactly the
approved GRANT/REVOKE assignments within the positive-list scope without using
superuser rights or arbitrary SQL statements. A hard time limit is promised
only when its enforcement is proven; otherwise, the grant is refused rather
than weakened.

## Core principle

Open PAM remains authoritative for approval, desired state, and verification;
the adapter implements only the approved target specification. A catalog
comment is intended as the ownership marker for managed roles; assignments are
identified by recipient, privilege, and object, so matching names alone never
result in the takeover of rights owned by others.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.
