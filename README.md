# Zaviro OS Updates

Public distribution repository for **approved release artifacts and update metadata only**.

The source repository, development branches, implementation details, internal documentation, tests, and security-sensitive material remain private in [zaviro-os/Zaviro-OS](https://github.com/zaviro-os/Zaviro-OS).

## Publication boundary

This repository may contain only owner-approved distribution material:

- Versioned release manifests, checksums, signatures, SBOMs, provenance, and architecture target matrices.
- Public source archives and packages attached to the distribution release, never development branches or private project files.
- Authenticated public Minisign keys and TUF metadata. TUF root metadata is not a trust anchor until its bootstrap fingerprint is independently authenticated.
- No credentials, private keys, internal CI logs, unreleased source trees, test fixtures containing secrets, or owner-only records.

The release publisher rejects any path outside its public allowlist. It also checks that `zaviro-os/Zaviro-OS` remains PRIVATE and this repository remains PUBLIC.

## Public update endpoints

Once the owner's offline trust ceremony is complete, the intended endpoints are:

- TUF metadata: [https://zaviro-os.github.io/updates/metadata/](https://zaviro-os.github.io/updates/metadata/)
- TUF targets: [GitHub release assets](https://github.com/zaviro-os/updates/releases)

Target assets will be stored in the fixed `distribution` release, created with the first approved product release. Each uploaded asset is SHA-256-prefixed, matching TUF consistent-snapshot naming. Versioned release manifests, checksums, signatures, SBOM, provenance, and architecture matrix are kept under `releases/<version>/`.

The metadata endpoint is not operational until a valid, signed production `root.json` and all required metadata roles have been provisioned. Do not create placeholder roots.

## Release verification

A release is not trusted merely because it appears here. Verify the Minisign signature using the independently authenticated public-key fingerprint, verify SHA-256 checksums, validate the manifest, CycloneDX SBOM, SLSA in-toto provenance, and verify TUF metadata against the bootstrap root pinned by the installer.

## Architecture compatibility

The published source distribution declares these targets:

| Target | CPU | Current status |
|---|---|---|
| linux-amd64 | x86_64 | Source-compatible; binary not built |
| linux-i386 | i686 | Legacy source-compatible; binary not built |
| linux-arm64 | aarch64 | Source-compatible; binary not built |
| linux-armhf | armv7l | Legacy source-compatible; binary not built |

A source archive is not proof of binary, desktop, AI-runtime, boot, or installer support. Architecture-specific packages are blocked until native or emulated test matrices and owner acceptance pass.

## Update status

**Automatic installation and automatic operating-system updates are not enabled.** The TUF client remains staging-only until production trust roots, hosting, installer integration, transactional update and rollback, platform acceptance, and independent security review are complete.

No product release or production TUF trust root is published yet. An empty metadata directory or placeholder trust root must never be treated as a release.

## Governance

Publication follows the approved ZOS-REL-001 release policy. A public repository does not make a candidate approved, signed, supported, or safe to install.
