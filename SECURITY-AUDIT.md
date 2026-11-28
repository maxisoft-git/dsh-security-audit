# Security audit — dsh-security-audit

**Version audited:** 1.0.0 · **Date:** 2026-11-28

**Method:** review of the bundle itself — two patch rows, one agent preset, one bundled skill.
The audit role is designed to read untrusted code, so the question is not "does its code do
anything dangerous" (it has none) but "can the role be escaped".

## Data flow

The bundle adds no network, no shell and no filesystem writer. The preset's own tools are
`tool-fs` with `read: true, write: false, edit: false, applyPatch: false`, `tool-fs-search`,
`tool-skill`, `time-context` and a compaction group. The skill pack ships inside the package
(`skills/security-audit`, with OWASP-derived references) and is resolved from the installed
package path, so no machine-specific directory is required.

## Design guarantees

- The skill is visible only to agents composed with the `security-audit` preset: skill providers are layered per preset scope, and this provider sets `includeDefaultRoots: false`.
- Read-only for files is structural (no write/edit/applyPatch tools, no shell), not instructed.
- No shell and no network on purpose: the auditor reads untrusted repository text, so giving it an exfiltration channel would reproduce the "lethal trifecta" it is meant to find.
- Elicitation and delegation: `subagent_security` fixes the child preset (no model-facing choice) and the default depth stops nesting.
- The tool row is mounted at host level because the loader dialect can only append into `group: true` rows; the alternative would shadow the shipped `preset-standard` config and freeze it against upstream updates.

## Residual risk

Tools registered at host level by other plugins (browser, MCP servers, team tools, terminals)
cannot be subtracted per preset. The preset forbids them in its instructions and the skill
reports anything that needed them under "Not covered" — but **instructions are not a sandbox**.
If you need a hard guarantee, run the audit role in a profile that does not install those
plugins.

The role also cannot run external scanners (`semgrep`, `gitleaks`, `osv-scanner`, `npm audit`):
it has no shell. A dependency-vulnerability sweep is therefore out of scope for it and belongs
to CI.
