# IronTV 1.3.1 corresponding source

The IronTV packages ship Qt, VLC, SDL2, TagLib, libsmb2, and other libraries under their own licences. Some of those libraries, and some VLC plugins, are under the GPL or LGPL. The corresponding source for the shipped libraries is published with the release.

The original IronTV application source is not part of this bundle.

This file describes the corrected corresponding-source archive published for IronTV 1.3.1. The application packages and their hashes are unchanged. The application version remains 1.3.1.

## File

- `IronTV-1.3.1-corresponding-source.tar`

Check it against `SHA256SUMS`. The archive is a single file and does not need to be joined from parts.

## Contents

- `official/` Qt, VLC, SDL2, TagLib, zlib, utf8cpp and libsmb2 sources for the Windows and Catalina packages. Linux uses the same Qt 6.12.1, VLC, SDL2 and TagLib archives.
- `vlc-contrib/` sources for libraries linked into the shipped VLC 3.0.24 Windows and Catalina plugins, including statically linked components such as Qt 5.6.3.
- `linux-packaging/` packaging recipes for the Linux portable libraries.
- `linux-upstream/` upstream sources named by those recipes.
- `windows-runtime/` GCC 16.2.0 source and build materials for `libgcc_s_seh-1.dll` and `libstdc++-6.dll`.
- `patches/libsmb2/` the MinGW compatibility changes applied to libsmb2 6.0.0.
- `MANIFEST.tsv`, `MAPPING.tsv`, `SHA256SUMS`, `RELINKING.md` and `README.md`.

The Windows package ships `libwinpthread-1.dll` from mingw-w64 14.0.0. That source is `vlc-contrib/mingw64-mingw-w64-v14.0.0.tar.bz2`.

## Correction

The earlier 1.3.1 corresponding-source archive was larger than GitHub's 2 GiB asset limit, so it was published in two parts. That archive also omitted the modified libsmb2 files and the MinGW GCC 16.2.0 source for the shipped Windows runtime DLLs.

The corrected archive removes byte-identical duplicate sources, standalone test-data and documentation archives, a WiX binary SDK, an HTML placeholder, and sources or recipes for components that are not shipped. It adds the libsmb2 modifications and the Windows runtime corresponding source. Tests and documentation that belong inside an official upstream source archive were left in that archive.
