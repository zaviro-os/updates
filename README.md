# Zaviro OS Updates

Public distribution repository for **release artifacts and update metadata only**.

The source repository, development branches, internal documentation, implementation details, tests, and security-sensitive material remain private in [`zaviro-os/Zaviro-OS`](https://github.com/zaviro-os/Zaviro-OS).

## Publication boundary

This repository may contain only owner-approved distribution material:

- Versioned release artifacts and source archives explicitly approved for public distribution.
- Release manifests with version, channel, commit identifier, target profile, file size, and SHA-256 digest.
- `SHA256SUMS` and detached release signatures.
- CycloneDX SBOMs and in-toto provenance statements for the published artifacts.
- Public verification instructions and authenticated public signing keys.
- TUF repository metadata and targets, only after production trust roots, signing roles, hosting, and rotation procedures have been established.

Never publish credentials, private keys, internal CI logs, private project documents, unreleased source trees, development branches, test fixtures containing secrets, or owner-only records.

## Release verification

A release is not trusted merely because it appears in this repository. Verify the release signature against an independently authenticated public key, verify all SHA-256 digests, and inspect the corresponding manifest, SBOM, and provenance before use.

## Update status

**Automatic installation and automatic operating-system updates are not enabled.** The TUF client remains experimental/staging-only until production metadata, hosting, installer integration, transactional update and rollback, platform acceptance, and independent security review are complete.

No product release or production TUF trust root is published yet. An empty release directory or placeholder trust root must not be treated as a release.

## Directory convention

When the release process is approved, published content will use versioned paths, for example:

```text
releases/<version>/
  manifest.json
  SHA256SUMS
  SHA256SUMS.minisig
  *.tar.*
  sbom.cdx.json
  provenance.intoto.jsonl

metadata/
  root.json
  timestamp.json
  snapshot.json
  targets.json
```

The TUF metadata directory must be populated only with valid, correctly signed production metadata. This example is a layout convention, not a claim that those files currently exist.

## Governance

Publication follows the approved ZOS-REL-001 release policy. A public repository does not make a candidate approved, signed, supported, or safe to install.
