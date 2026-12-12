# Public verification keys

Only authenticated public verification material belongs here.

- `release-minisign.pub`: owner-approved public key for release manifest and checksum signatures.
- `release-minisign.sha256`: SHA-256 fingerprint of that public key.
- `tuf-root-v1.sha256`: independently authenticated SHA-256 fingerprint of the initial TUF bootstrap root.

No private keys belong in this repository. Minisign release signing keys and TUF role keys are distinct. Key replacement requires an explicit rotation ceremony; the publisher refuses silent key changes.

The files are intentionally absent until the owner completes offline key provisioning and independently confirms the fingerprints.
