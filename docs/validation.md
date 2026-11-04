# Validation

## Current update — 2026-11-04

- Standalone package: **125 tests passed**, zero failures, errors, or skips.
- Coverage includes interview detection from original material, required question drafts, atomic knowledge/question/catalog saves, duplicate rejection, stale merge hashes, personal-content preservation, and rollback on write failure.
- The full suite also covers routing, collection parsing, cache integrity, attachments, review logs, installation, and module origins.
- Earlier development runs exposed incomplete test fixtures and a test imported from a separate author-listing package. Those runs are not reported as passes. Fixtures now follow the five-tag contract; unrelated external-package tests are not shipped.
- Tests used Python 3.12.14 and temporary vaults. This update did not perform a live Douyin import or a fresh dependency installation.

## Reproduce

Create a Python 3.12 virtual environment, install the locked dependencies, and run:

```sh
python -m pip install -r requirements.lock.txt
python -m pip check
python -B -m unittest discover -s tests -v
```

Tests use synthetic material and explicit substitutes for external interfaces. Only this repository's scripts are loaded. The package maintains its own current vault index and import log, preserves historical source cells, and does not rebuild unrelated legacy catalogs.

Offline tests do not establish current Douyin API availability, account permissions, cookie validity, or recognition quality for arbitrary media. Doctor checks local configuration and dependency discovery. Installation, online access, and real imports require their own observations.

Current business-script checksums are recorded in [core-source-sha256.json](core-source-sha256.json). A commit on main does not change previously published release archives.
