# BariPermanent signed compatibility plans

An independent compatibility project for the MIT-licensed [BariStore](https://github.com/barismd/BariStore), preserving the reviewed BariZContainer changes for a user's local installation. Not an official BariStore project.

**Current reviewed release:** BariStore 1.7.3 + BariZContainer 1.23. The public file `plans/1.7.3.json` is a signed compatibility payload for the exact 1.7.3 source. No future version is claimed compatible until its source is reviewed and tested.

The local BariPermanent 1.1 manager fetches only the exact published stable-version path during the user's normal **Update** action; it never polls or installs updates by itself. It verifies the Ed25519 signature with its pinned public key, checks the exact source and replacement hashes, compiles the staged Python files, then lets BariStore's updater perform its normal atomic swap. Missing or invalid plans leave the current installed release intact. It does not download a standalone installer script, follow redirects, or ask for an Apple ID/GitHub token. Local cached verified plans allow ordinary launch and refresh without contacting this repository.

Public release key (raw Ed25519, hex): `c9ee15c860dc5437f6a651f92414f55251eb96482db9290c66c85fe3b5c6af9e`.

SHA-256 of raw public key: `ba53b5e96bd9058235b3876ccf5cc02913c7511814256381be48a80740334c79`.

## Plan format

The JSON envelope has format=1, a base64 payload and a base64 Ed25519 signature. The signed message is the ASCII bytes `BariPermanent-plan-v1`, one NUL byte, and the exact decoded payload bytes. The payload describes one stable version and exact pristine/modified source-file bytes (zlib compressed, base64 encoded, or null for absence) with SHA-256 hashes. A valid signature alone is insufficient: the source hash and manager's adapter must match, and all replaced Python files must compile. The signing private key is never included in this repository.

## Upstream and license

Upstream code: [BariStore v1.7.3](https://github.com/barismd/BariStore/tree/v1.7.3). The compressed plan contains source code derived from upstream under its MIT license; see LICENSE for the full copyright and license notice and THIRD_PARTY_NOTICES.md for upstream notices. The compatibility changes include the reviewed local zContainer inventory and variant tracking, version dates, existing Direct Connection integration, and transfer improvements. No app IPA, signing certificate, pairing file, account/session data, third-party binary or private signing key is included.
