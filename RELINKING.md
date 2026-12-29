# Relinking and library replacement

Packaged IronTV builds use shared libraries for Qt, LibVLC, TagLib, and libsmb2. A recipient can replace those libraries with a compatible modified build.

## Linux portable folder

The libraries are in `lib/`. Keep the folder layout, replace the shared library, and start IronTV with the included `IronTV` launcher so the bundled libraries stay first on the library path.

The standalone Linux executable uses host Qt, VLC, and TagLib. Keep `libsmb2.so.1` beside that executable.

## Windows

Qt, VLC, SDL2, TagLib, and libsmb2 are separate DLLs beside `irontv.exe`. Replace a DLL with a compatible build of the same ABI and start IronTV again.

## macOS Catalina

Qt, VLC, SDL2, TagLib, and libsmb2 are separate files inside `IronTV.app`. After replacing one of them, seal the application again with an ad-hoc signature:

```
codesign --force --deep --sign - IronTV.app
```

## Corresponding source

The source needed to rebuild the shipped libraries is described in [CORRESPONDING-SOURCE.md](CORRESPONDING-SOURCE.md). Licence texts are in `LICENSES/`. Notices are in `THIRD_PARTY_NOTICES.md`.
