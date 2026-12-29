libsmb2 6.0.0, unmodified `lib/`, `include/` and CMake files from
https://github.com/sahlberg/libsmb2 (tag v6.0.0).
Archive SHA-256: c65a7a2b7a6e967a4fd5b6168fca4f1f7d0362a3510767700609c770e3ead1e8

Licence: LGPL-2.1-or-later (see LICENCE-LGPL-2.1.txt). Examples, tests and console
platform folders were left out. IronTV links libsmb2 dynamically. Packaged builds
ship the shared library beside the application so it can be replaced. A modified
libsmb2 can also be used by passing `-DIRONTV_SYSTEM_SMB2=ON`. MinGW builds keep
the WinSock compatibility fixes recorded in the IronTV source tree.
