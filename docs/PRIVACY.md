# IronTV privacy

IronTV has no account, no telemetry, and no Iron Gate Labs server.

Your playlists, guides, library, favorites, history, recordings, and downloads stay on your computer, or in the portable `data` folder if you use portable mode.

Playlist and server passwords go to the system credential store when one is available: libsecret on Linux, Windows Credential Manager, or the macOS keychain. If no credential store is available, IronTV warns you and keeps those secrets in a file only your user can read.

Stream addresses inside an M3U file can contain a provider's tokens. Those stay in the private database. Keep database backups private. Playlist-list exports leave sign-ins out.

Online metadata lookup is off by default. If you turn it on, IronTV sends a title and year, or a public id, to TVmaze or TMDB. It does not send file names, folders, servers, home videos, photos, or private sources.

Diagnostic reports copied from Downloads or recording remove credentials, tokens, passwords, and authenticated URLs.

IronTV does not provide IPTV subscriptions or bundled copyrighted television content. You add only sources you are authorized to use.
