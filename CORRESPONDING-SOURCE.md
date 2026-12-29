# IronTV 1.3.1 corresponding source

The IronTV packages ship Qt, VLC, SDL2, TagLib, libsmb2, and other libraries under their own licences. Some of those libraries, and some VLC plugins, are under the GPL or LGPL. The corresponding source for the shipped libraries is published with the release.

The original IronTV application source is not part of this bundle.

## Files

GitHub limits each release file to 2 GiB, so the archive is split:

- `IronTV-1.3.1-corresponding-source.tar.part00`
- `IronTV-1.3.1-corresponding-source.tar.part01`

Join the parts, then check the rebuilt archive against `SHA256SUMS`:

```
cat IronTV-1.3.1-corresponding-source.tar.part00 IronTV-1.3.1-corresponding-source.tar.part01 > IronTV-1.3.1-corresponding-source.tar
sha256sum IronTV-1.3.1-corresponding-source.tar
```

The SHA-256 of the joined archive is listed in `SHA256SUMS` as `IronTV-1.3.1-corresponding-source.tar`.

## Contents

- `official/` Qt, VLC, SDL2, TagLib, zlib, utf8cpp and libsmb2 sources for the Windows and Catalina packages.
- `vlc-contrib/` VLC 3.0.24 contrib sources named by that release.
- `linux-packaging/` packaging recipes for the Linux portable libraries.
- `linux-upstream/` upstream sources named by those recipes.

Growl and WiX are Windows VLC build tools. They are not part of the shipped IronTV runtime.
