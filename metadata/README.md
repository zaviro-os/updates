# TUF metadata

This directory is reserved for valid, signed TUF repository metadata.

Expected files include the pinned bootstrap `root.json`, sequential versioned root metadata, versioned targets and snapshot metadata, and the current timestamp metadata. Previous root versions must be retained so clients can verify every root rotation in sequence.

No production root metadata is present yet. Do not add placeholder or unsigned metadata. The bootstrap root fingerprint must be authenticated independently and pinned by the installer before this endpoint is trusted.

The metadata publisher verifies root-chain signatures, role thresholds, expiration, snapshot/targets hashes and lengths before publishing.
