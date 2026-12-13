# CLAUDE.md — Qompass/Blobs

Read `AGENTS.md` in this repo first — it is the primary instruction file.
This file only adds Claude Code notes specific to this repository.

## What this repo is

Blobs is Qompass AI's blob-bootstrapping repo: `scripts/` (including the
`quickstart.sh` the README installs with), `assets/`, a hash manifest in
`hashes.jsonc`, and ClamAV configuration at the root (`clamd.conf`,
`freshclam.conf`) — blobs are fetched, hash-checked, and scanned.

## Claude Code notes

- The trust chain is the point of this repo: if you add or change a blob
  under `assets/`, update `hashes.jsonc` in the same change, and never
  weaken or bypass the hash check or the ClamAV configs to make a fetch
  pass.
- The README's install line pipes a remote script into `sh`. Do not run it
  that way from here; read `scripts/quickstart.sh` in the tree first and
  work from the local copy.
- `.ai/memory/current.md` records this as a hygiene-programme mirror repo:
  not actively developed, synced periodically. Do not push code changes
  without the Owner's explicit direction.
- Licence is Apache-2.0 (SPDX); keep `LICENSE` byte-identical to the
  canonical text except the filled copyright line. The Python repo is the
  licence normalisation pilot pattern.
- This repo also carries a `.jj` directory alongside `.git` — check which
  VCS the Owner wants used before any history operation.
