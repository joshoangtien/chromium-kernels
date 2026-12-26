# XBrowser Chromium kernels

Prebuilt Chromium kernels downloaded by XBrowser, published under the
[`chromium-kernels`](https://github.com/joshoangtien/chromium-kernels/releases/tag/chromium-kernels) release.

| Files | Built by |
|---|---|
| `xbrowser-kernel-*` | XBrowser, from Chromium with the XBrowser patches |
| `moltskin-kernel-*` | [Moltskin](https://github.com/yushui2022/Moltskin-Browser), unmodified copies. Kept for the platforms and versions XBrowser has not built yet, and for older XBrowser releases that download them. |

The XBrowser patches derive from Moltskin (MIT, see [LICENSE](LICENSE)). XBrowser is independent and is not
affiliated with or endorsed by the Moltskin maintainers.

`SHA256SUMS` lists the checksum of every kernel. To add one, upload the file to the release, then push its
checksum. The workflow fails if a published file is missing or differs from its checksum.
