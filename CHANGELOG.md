# Changelog

## 1.0.5 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.4 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.3

- Replace Rollup node-resolve's vulnerable deepmerge with the published @stackline/deepmerge 1.1.0 through a parent-scoped override and test the actual resolver against prototype poisoning.
- Update supported Node.js security pins and synchronize documentation and install examples with the release version.

## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes to this package are documented here.

## 1.0.0 - 2026-09-06

- Continue the callable `wcwidth@1.0.1` CommonJS API and `.config()` behavior.
- Remove the `defaults` and `clone` production dependency chain.
- Use checksum-pinned Unicode 17.0.0 width and grapheme properties.
- Count fully-qualified emoji, flags, keycaps, presentation sequences, and
  emoji ZWJ sequences by grapheme cluster.
- Add native ESM, first-party TypeScript declarations, browser bundler support,
  reproducible Unicode generation, and a root-only production closure.
- Add exact-artifact GitHub Actions publishing with a first-package token
  bootstrap, npm provenance, registry verification, and Trusted Publisher OIDC
  for later versions.
