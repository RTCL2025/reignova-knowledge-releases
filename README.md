# ReignovaKnowledge — Customer Releases

Official, signed releases of **ReignovaKnowledge** for customer-managed Docker deployments.
This repository contains no source code: each [release](../../releases) provides the
deployment bundle, and the container images are published to GitHub Container Registry.

> **Licence required.** ReignovaKnowledge is proprietary software of Reignova Technologies.
> Running it requires a valid ReignovaKnowledge Licence Key issued by Reignova Technologies,
> and all use is governed by your licence agreement with Reignova Technologies. Downloading
> a release grants no rights to use it without that agreement. For licensing terms, contact
> [info@reignovatechnologies.com](mailto:info@reignovatechnologies.com).

## What a release contains

| Asset | Purpose |
|---|---|
| `reignovaknowledge-deployment-vX.Y.Z.tar.gz` | Docker Compose bundle: Compose files, scripts, configuration templates, guides |
| `*.sigstore.json` | Reignova signatures for the bundle and `SHA256SUMS` |
| `SHA256SUMS-vX.Y.Z.txt` | Checksums of every asset |
| `release-pins-vX.Y.Z.env` | The release version and its signed image digests (also inside the bundle) |
| `sbom-{backend,frontend}-vX.Y.Z.spdx.json` | Software bills of materials |
| `cosign.pub` | Reignova's release-signing public key (also below) |

Images (linux/amd64 and linux/arm64, public, no login needed):

```
ghcr.io/rtcl2025/reignova-knowledge-backend:<version>
ghcr.io/rtcl2025/reignova-knowledge-frontend:<version>
```

## Install

1. Download the bundle, its `.sigstore.json` and `cosign.pub` from the latest release.
2. Verify the bundle (cosign runs in Docker; nothing to install):

   ```bash
   docker run --rm -v "$PWD":/w -w /w ghcr.io/sigstore/cosign/cosign:v3.1.4 \
     verify-blob --key cosign.pub --insecure-ignore-tlog=true \
     --bundle reignovaknowledge-deployment-vX.Y.Z.tar.gz.sigstore.json \
     reignovaknowledge-deployment-vX.Y.Z.tar.gz
   ```

   It must print `Verified OK`. Reignova signs with its own key and no public
   transparency log, so the key below is what you trust. Check that its SHA-256
   fingerprint matches the one Reignova gave you.
3. Extract it and follow the bundle's `README.md`. `scripts/install.sh` verifies both
   image signatures before pulling anything.

You will also need your **Licence Key** and the **product ID** that Reignova sends with it.

## Upgrade

Extract the new bundle over your installation directory (bundles never contain `.env`,
secrets or backups), then run `scripts/upgrade.sh`. See `docs/upgrade-guide.md` in the bundle.

## Release-signing public key

This key signs releases only. It is unrelated to the key Reignova Pay uses to sign licences.

```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEx1dkpc5J1p3lOG07n7y5LVqD26HU
pl3OED5sIuVGkeSgafN8MIyOZkkcxIbdqKr+jqXHZaeB3qlTUHITI0Letw==
-----END PUBLIC KEY-----
```

SHA-256 fingerprint of `cosign.pub`: `bbc03414d00bd190a8a8427f3f666572b0a92d9e6d562ee8e5890a3c64b96ef2`

## Support

Reignova Technologies

- Email: [info@reignovatechnologies.com](mailto:info@reignovatechnologies.com)
- Website: [reignovatechnologies.com](https://reignovatechnologies.com)

When reporting an issue, include your ReignovaKnowledge version and the diagnostics bundle
from `scripts/diagnostics.sh` (it contains no secrets or customer content). Never send your
Licence Key, `.env` or `secrets/` files.
