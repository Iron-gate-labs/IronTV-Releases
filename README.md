# IronTV

Your television. Your media. Your rules.

IronTV is a native player and personal media manager for Linux, Windows, and Intel Macs. You bring your own playlists, accounts, guides, and video folders. IronTV does not include channels, IPTV subscriptions, or copyrighted television content.

This repository holds IronTV release binaries, documentation, checksums, third-party notices, corresponding source for bundled libraries, and relinking instructions. The original IronTV application source is not published here.

Project page: https://irongatelabs.net/projects/irontv/

## Downloads

Release files are attached to [GitHub Releases](https://github.com/Iron-gate-labs/IronTV-Releases/releases).

| File | Purpose |
| --- | --- |
| `IronTV-1.3.1-linux-x86_64` | Linux executable. Uses host Qt, VLC, and TagLib. Keep `libsmb2.so.1` beside it. |
| `IronTV-1.3.1-linux-x86_64.tar.gz` | Portable Linux folder with bundled runtime libraries. |
| `IronTV-1.3.1-Windows-x86_64.zip` | Portable Windows folder. |
| `IronTV-1.3.1-macOS-Catalina-x86_64.zip` | Intel Mac application for macOS 10.15 or later. |
| `IronTV-1.3.1-corresponding-source.tar.part00` and `.part01` | Corresponding source for the bundled libraries. |
| `SHA256SUMS` | SHA-256 checksums. |

Verify a download with `sha256sum -c SHA256SUMS`.

## Runtime verification

- Linux x86_64 was verified on CachyOS. The portable folder needs glibc 2.44 or later. Older distributions have not been verified.
- The Windows package was cross-built on Linux and started in Wine. Native Windows testing is still required.
- The macOS package was cross-built and checked on Linux. It has not been run on a Mac. It is signed ad hoc and is not notarized.

## Documentation

- [Release notes](docs/RELEASE-NOTES.md)
- [System requirements](docs/SYSTEM-REQUIREMENTS.md)
- [Privacy](docs/PRIVACY.md)
- [Linux package](docs/LINUX.txt)
- [Windows package](docs/WINDOWS.txt)
- [macOS package](docs/MACOS.txt)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [Licensing audit](LICENSING_AUDIT.md)
- [Corresponding source](CORRESPONDING-SOURCE.md)
- [Relinking and library replacement](RELINKING.md)

## Licence

IronTV's own application code remains under the existing MIT notice in `LICENSE`. Bundled libraries keep their own terms. See `THIRD_PARTY_NOTICES.md` and `LICENSES/`.

A separate release repository does not waive GPL or LGPL requirements. Corresponding source and replacement instructions are published with the binaries.

## Issues

Use this repository's issue tracker for IronTV release problems. Do not paste playlist passwords, authenticated URLs, or subscription details.
