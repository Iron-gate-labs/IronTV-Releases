# IronTV 1.3.1

IronTV 1.3.1 is the first public release of IronTV. It is a native player and personal media manager for sources you provide and are authorized to use. IronTV does not include channels, IPTV subscriptions, or copyrighted television content.

Your television. Your media. Your rules.

## What 1.3.1 changes

- Live recording is more reliable on clear HTTP and HTTPS MPEG-TS streams, including addresses with no file extension, and on clear HLS live playlists whose segments are transport streams.
- Interrupted live streams reconnect. Encrypted or DRM-protected HLS is refused.
- Compatible live viewing and recording can share one upstream connection through the timeshift buffer.
- VOD downloads and live capture start with the same client identity LibVLC uses and follow bounded HTTP(S) redirects, including a provider HTTPS-to-HTTP redirect. Sign-in headers are not forwarded to a different origin.
- Direct media files and authorized, non-DRM HLS VOD titles can be downloaded. Unsupported formats are reported instead of failing silently.
- Downloads and recordings keep a human-readable failure reason, including HTTP status when the server provides one.
- Downloads and the recording panel can copy a sanitized diagnostic report. Credentials, tokens, passwords, and authenticated URLs are removed.
- Completed downloads and recordings can be imported into the existing library. Metadata lookup failures do not block that import.
- Packaged builds link libsmb2 and TagLib dynamically so those libraries can be replaced.

## Interfaces

- Desktop Mode and IronTV Lounge.
- Five Lounge layouts: Original, Cinema, Media Center Classic, Smart TV, Cable Classic.
- Fifteen themes.

## Packages

| File | Purpose |
| --- | --- |
| `IronTV-1.3.1-linux-x86_64` | Linux executable. Uses host Qt, VLC, and TagLib. Keep `libsmb2.so.1` beside it. |
| `IronTV-1.3.1-linux-x86_64.tar.gz` | Portable Linux folder with bundled runtime libraries. |
| `IronTV-1.3.1-Windows-x86_64.zip` | Portable Windows folder. No installer and no administrator rights. |
| `IronTV-1.3.1-macOS-Catalina-x86_64.zip` | Intel Mac application for macOS 10.15 or later. |
| `IronTV-1.3.1-corresponding-source.tar` | Corresponding source for the libraries shipped in those packages. |
| `SHA256SUMS-1.3.1` | SHA-256 checksums. |

## Corresponding-source correction

The first 1.3.1 publication split the corresponding-source archive into two parts because that archive exceeded GitHub's 2 GiB asset limit. The corrected archive is a single file. It removes duplicate and unshipped material, and it adds the modified libsmb2 files and the MinGW GCC 16.2.0 source used for the Windows runtime DLLs. The application packages and their SHA-256 hashes are unchanged. The version remains 1.3.1.

## Known limitations

- Linux runtime was verified on CachyOS x86_64. The portable folder needs glibc 2.44 or later. Older distributions have not been verified.
- The Windows package was cross-built on Linux and started in Wine. Native Windows testing is still required.
- The macOS package was cross-built and checked on Linux. It has not been run on a Mac. It is signed ad hoc and is not notarized.
- On Linux, live playback, timeshift, live recording, simultaneous playback and recording, and one authorized video-on-demand download with library import and metadata retrieval were retested with an authorized provider configuration. Use only sources you are authorized to access.
- Encrypted HLS, DRM, and MPEG-DASH are not recorded or downloaded.
- Scheduled recordings need IronTV running and the computer awake.
- Catch-up information is read but not used.
