# عَ التابلوه | Tabloh Components

Official binary-only distribution for optional Android components. This is not the application source repository. No source code, signing keys, or account credentials are distributed here.

## Current mirror

[1.2.8 — build 1020800](https://github.com/drkarimelshenawy/Tabloh-Components/releases/tag/v1020800)

These signed splits require the matching official base application (`com.altabloh.app`). They are not standalone APKs. Install through the app's Download Center; the already-installed 1.2.8 app continues to use its existing Cloudflare service.

| Component | Asset prefix |
|---|---|
| Smart Home + Smart Drive | `tabloh_smart` |
| Receipt OCR | `receipt_ocr` |
| Navigation ARM64 | `navigation-arm64-v8a` |
| Navigation ARM32 | `navigation-armeabi-v7a` |
| Navigation Intel x86 | `navigation-x86` |
| Navigation Intel x86-64 | `navigation-x86_64` |

Each prefix has three release assets: `.catalog.json`, `.catalog.sig`, and `.apk`. The signed catalog is preserved byte-for-byte from the official distribution even when the HTTP asset filename differs from its internal file field.

Downloads are pinned to an exact **Android versionCode** release tag (for example, `v1020800`), never a generic latest tag. Clients must verify the signed catalog, package, build code, module, ABI, size, SHA-256 digest, and APK signing certificate before installing any split. No user authentication is needed to download a public release asset.

The automatically generated GitHub "Source code" archives contain this distribution repository's documentation, not the application source. Publication of the distribution files does not grant an open-source license for the application.
