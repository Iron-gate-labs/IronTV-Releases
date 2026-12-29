# IronTV 1.3.1 system requirements

## Linux x86_64

Verified on CachyOS x86_64.

The portable folder bundles Qt 6.12.1, VLC 3.0.24, TagLib, SDL2, libsmb2, and the libraries those plugins load. Host glibc, the dynamic loader, and graphics drivers stay outside the bundle. The highest glibc symbol required by the bundled libraries is 2.44. Older distributions have not been verified.

The standalone executable uses the host Qt, VLC, TagLib, and other installed libraries. Keep `libsmb2.so.1` beside that executable.

Root is not required. Portable mode keeps the profile in a `data` folder next to the program.

## Windows x86_64

Intended for Windows 10 version 1809 or later.

The ZIP is portable. Extract it to a folder your user can write, then open `irontv.exe`. No installer and no administrator privileges are required.

This package was cross-built on Linux with MinGW. Desktop and Lounge started in disposable Wine profiles. Wine verification is not native Windows acceptance.

## macOS Intel, 10.15 Catalina or later

The ZIP contains `IronTV.app` for Intel x86_64. It was cross-built and statically checked on Linux. It has not been run on a Mac.

The application is signed ad hoc and is not notarized. If macOS refuses to open it, Control-click the app, choose Open, then Open again. The package README describes the quarantine mark and the first-start steps.

## Network and storage

IronTV needs a writable profile folder. Recording and downloads also need free space in the configured destination. IronTV keeps at least 256 MiB free and limits each recording to 20 GiB.

SMB 2 and 3 are built in. SMB 1, NFS, and SFTP are not. A mounted folder works like any local folder.
