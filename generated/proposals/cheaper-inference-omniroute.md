# Integration proposal: cheaper-inference/OmniRoute

## Decision

**REVIEW** — quality 78/100; bounded learning adjustment +0.

## Source

- Repository: https://github.com/cheaper-inference/OmniRoute
- Categories: api, memory, plugin, skill, tool, workflow
- License: MIT
- Default branch: `release/v3.8.55`
- Collected via: GitHub REST API GET only

## Ten-control assessment

- provenance: **10/10** — Canonical GitHub identity and retrieval timestamp
- source_authority: **7/10** — Trusted owner or non-fork upstream
- maintenance: **10/10** — Last push 0 days ago
- documentation: **1/10** — README length 0
- license: **10/10** — SPDX MIT
- testing: **10/10** — Test/CI signal in sampled metadata
- security: **3/10** — 0 critical, 4 high findings
- interoperability: **7/10** — Compatibility target matches
- reproducibility: **10/10** — Versioned dependency manifest
- adoption: **10/10** — 92315 stars

## Static security review

- `high` `SEC007` in `package.json`: Package installation lifecycle hook
- `high` `SEC004` in `Dockerfile`: Process execution capability
- `high` `SEC005` in `Dockerfile`: Dynamic code execution
- `high` `SEC006` in `.github/workflows/ci.yml`: Credential or secret access
- `medium` `SEC008` in `.github/workflows/ci.yml`: Elevated execution or privilege

## Generated implementation

A disabled metadata adapter was generated at `generated/adapters/cheaper-inference-omniroute.json`.
It contains normalized MCP/tool/skill metadata and compatibility hints. It cannot install or execute upstream code.

## Activation checklist

- [ ] Confirm maintainer and license provenance.
- [ ] Review every static-security finding.
- [ ] Pin an immutable upstream revision.
- [ ] Run upstream code only in an isolated, disposable sandbox.
- [ ] Add repository-owned adapter tests.
- [ ] Approve least-privilege credentials and network access.
- [ ] Enable the adapter in a separate reviewed pull request.

## Safety invariants

- Upstream code executed during discovery: **no**
- Upstream dependencies installed during discovery: **no**
- Automatic merge: **no**
- Human approval required before activation: **yes**
