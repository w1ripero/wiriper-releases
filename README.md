# WIRIPER Releases

Official release artifacts and **signed update manifests** for the WIRIPER
ecosystem.

## How updates work

- Each product checks a signed JSON manifest from this repository, e.g.
  `download-engine-update-manifest.json` for WIRIPER Download Engine:
  `https://raw.githubusercontent.com/w1ripero/wiriper-releases/main/download-engine-update-manifest.json`
- Manifests are signed with ECDSA P-256. The app embeds only the public key
  and refuses any manifest whose signature does not verify, and any package
  whose size or SHA-256 does not match the signed manifest.
- Download Engine update-signing public-key fingerprint (SHA-256 of DER
  SubjectPublicKeyInfo):
  `7e8148876e1e9b076e59297ffeac7bd73c9cff30725a590fd0cce830e9c827f8`
- Packages are attached to GitHub Releases (tags like
  `download-engine-v0.18.0`). Installers are currently unsigned, so Windows
  SmartScreen may warn until a code-signing certificate exists; the signed
  manifest + SHA-256 still protect update integrity.

Never trust a manifest or package from anywhere else.
