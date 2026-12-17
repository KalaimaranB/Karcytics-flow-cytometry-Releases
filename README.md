# Karcytics Flow Cytometry — Releases

Public **distribution mirror** for the Karcytics Flow Cytometry analysis module.

This repository exists so the Karcytics Hub can discover, download, and verify
the Flow Cytometry module without the module's source being public. It is
populated by the module's release pipeline — it is **not** a place to file
issues or send pull requests, and its contents are generated, not hand-edited.

## What's here

- **Release ZIPs** — one per platform (macOS `arm64`, Windows `amd64`;
  Python 3.12), each a signed, semi-compiled build of the module. The Hub's
  plugin registry resolves the matching asset for the user's machine.
- **A sanitized `pyproject.toml` at each release tag** — the manifest the Hub
  reads to learn the module's id, version, and release date. It carries no
  dependency pins or build internals.
- **The `tutorial-assets` release** — the Cyto Academy sample FCS files the
  module provisions for its guided courses. Stable, versionless assets kept
  out of the per-version release ZIPs because they rarely change and are large.

## Trust

Every release is Ed25519-signed; the Hub verifies the signature and per-file
hashes against the release's signed `security.json` before loading anything.
See the Karcytics SDK's trust model for details.
