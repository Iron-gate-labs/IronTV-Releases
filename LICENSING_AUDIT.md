# IronTV 1.3.1 licensing audit

IronTV's own application source stays under the existing MIT notice in `LICENSE`.
No new application license has been assigned. Public packages may keep that
source private, provided every bundled library's license is satisfied by the
binaries, notices, replacement path and corresponding source Iron Gate Labs
actually ships.

## What changed for 1.3.1

- libsmb2 6.0.0 is linked dynamically on Linux, Windows and macOS Catalina.
  Each package ships the shared library beside the program so a recipient can
  replace it. The MinGW WinSock fixes remain in the vendored tree.
- TagLib 2.3.2 is linked dynamically on every packaged platform. Linux uses the
  host or bundled `libtag.so.2`. Windows ships `libtag.dll`. Catalina ships
  `libtag.2.dylib`.
- Qt, QtSvg, LibVLC, VLC plugins and SDL2 remain separate shared libraries.
- zlib stays statically linked under the zlib license.
- The application icons are the original IronTV SVG from the 1.0 tree, with
  PNG, ICO and ICNS exports of that same drawing. No third-party artwork is
  packaged.

## Package inventory

| Platform | What the package ships |
| --- | --- |
| Linux x86_64 | IronTV, shared libsmb2, and a portable folder of CachyOS x86_64_v3 Qt 6.12.1, VLC 3.0.24, TagLib, SDL2 and the transitive libraries those plugins load. Host glibc, the loader and graphics drivers stay outside the bundle. |
| Windows x86_64 | Portable MinGW build with Qt 6.8.3, VLC 3.0.24, SDL2 2.32.10, shared TagLib and shared libsmb2. |
| macOS Catalina Intel | Ad-hoc signed app with Qt 6.4.3, VLC 3.0.24, SDL2, shared TagLib and shared libsmb2. VLC plugin timestamps are preserved so the plugin cache stays valid. |

VLC plugin sets include GPL modules such as x264, x265, a52, DVD and Blu-ray
access. Those modules stay in the packages so local playback is unchanged.
They are separate plugin files. Their corresponding source is part of the
release source bundle.

## Corresponding source

Iron Gate Labs keeps the corresponding source for the shipped libraries under
its own control and publishes that bundle with the release:

- Official Qt, VLC, SDL2, TagLib, zlib, utf8cpp and libsmb2 sources for the
  Windows and Catalina packages, plus the MinGW compatibility changes applied
  to libsmb2 6.0.0.
- VLC 3.0.24 contrib sources for the libraries linked into the shipped Windows
  and Catalina plugins, including statically linked components.
- For the Linux portable folder, the packaging sources and upstream tarballs
  for the CachyOS package versions that were bundled, including the CachyOS
  rebuild recipes where the Arch tag no longer matches the installed pkgrel.
- GCC 16.2.1 sources for the bundled Linux `libgcc`, `libstdc++` and `libgomp`
  runtime libraries. Those libraries are also covered by the GCC Runtime
  Library Exception.
- GCC 16.2.0 sources and packaging materials for the Windows
  `libgcc_s_seh-1.dll` and `libstdc++-6.dll` runtime libraries, and mingw-w64
  14.0.0 source for `libwinpthread-1.dll`.

The corresponding-source archive published with 1.3.1 was later corrected.
The application packages were not rebuilt.

A recipient can replace a shared library and, on Catalina, re-seal the app
with `codesign --force --deep --sign - IronTV.app`. Static relink kits are no
longer required for libsmb2 or TagLib.

The Linux portable folder redistributes CachyOS x86_64_v3 libraries and needs
glibc 2.44 or later. Older distributions have not been verified.

## Artwork

`resources/icons/irontv.svg` is original IronTV artwork committed with 1.0.
The PNG, ICO and ICNS files are exports of that drawing.

## Publication

The earlier HOLD items were the corresponding-source arrangement, LGPL
replacement for static libraries, VLC plugin licensing, artwork provenance,
and whether the original IronTV source can stay private. Those items are
addressed by dynamic linking, original artwork, notices, and the corresponding
source bundle kept with the release.

The founder authorized a public IronTV-Releases repository for binaries,
documentation, checksums, notices, corresponding source and relinking
instructions. The original IronTV application source stays private. A separate
release repository does not waive GPL or LGPL terms. Those terms are met by
the notices and license texts in each package, the shared libraries a
recipient can replace, and the corresponding source published with the
binaries.
