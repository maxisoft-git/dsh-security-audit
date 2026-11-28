# Security policy

## Reporting a vulnerability

Report privately through GitHub Security Advisories on
<https://github.com/maxisoft-git/dsh-security-audit/security/advisories/new> — do not open a public issue
for a vulnerability. Include the plugin version, your DSH version, the steps to reproduce,
and what an attacker gains.

Expect an acknowledgement within 7 days. A confirmed vulnerability is fixed in a patch
release and described in `CHANGELOG.md`; reporters are credited unless they ask not to be.

## Supported versions

The latest published version receives security fixes. Older versions are not patched.

## How this bundle affects your profile

Installing it adds two rows (`preset-security-audit`, `tool-subagent-security`) and one
agent preset. The preset's own tools are read-only: file read and search, one skill, no
shell, no browser, no MCP servers. Rows registered at host level by other plugins (browser,
MCP, team tools) are inherited by every preset and are therefore forbidden by the preset's
instructions rather than removed structurally — see
[`SECURITY-AUDIT.md`](SECURITY-AUDIT.md) for the full data-flow and residual-risk record.

## Scope

The auditor reports on code it reads; it is not a sandbox and does not execute the code it
audits. Vulnerabilities in DSH itself belong to the DSH project.
