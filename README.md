# PisoPulse Release Repository

This repository is the Stable release metadata source for PisoPulse. GitHub Release assets carry package binaries; the branch roots carry signed update metadata and pointers.

- `release/server`: signed Server OTA manifest and Stable Server metadata.
- `release/client`: signed Stable pointer, signed full-profile Client manifest, and small immutable metadata.
- `release/installers`: signed installer index and checksum metadata.

This bootstrap commit contains no packages, signatures, Stable feed pointers, or release assets. They require exact-source CI, production signing, and the authorized publication workflow. The Server and Client update clients verify the trusted production signature and package SHA-256 before installation.
