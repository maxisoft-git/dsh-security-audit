# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] — 2026-11-28

First public release.

- Agent preset `security-audit` (read, search, one skill; no write, no shell, no network).
- Host tool `subagent_security` that always spawns that preset.
- The audit skill ships inside the bundle (`skills/security-audit`), including its OWASP-derived reference library.
