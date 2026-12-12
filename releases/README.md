# Release records

Each accepted release receives a versioned directory containing only distribution metadata:

- `release-manifest.json`
- `SHA256SUMS` and its Minisign signature
- signed manifest
- CycloneDX SBOM
- in-toto SLSA provenance
- architecture target matrix

Large source archives and packages are attached as SHA-256-prefixed assets to the fixed GitHub Release tag `distribution`. The TUF targets metadata references those exact immutable asset names.

No product release is currently published.
