# TVZap Mobile

This fork retains the Jellyfin Android client and its licenses. The default server
is `https://147.15.15.28/tvzap-jellyfin`; credentials are managed on that server.

Application ID: `br.com.tvzap.mobile` (debug builds append `.debug`).

TVZap channels/radios are imported through Jellyfin's M3U tuner. Saimo movies
are referenced through STRM/NFO files; videos are not copied into the library.
BingeBang iframe sources cannot be played by the native player and are not
imported as playable files. The official mobile client includes Jellyfin Web;
this does not embed the TVZap website or replace the Jellyfin UI.

Build: JDK 21, Android SDK 36, `./gradlew :app:assembleLibreDebug`.
The `TVZap APK` workflow publishes a test APK artifact. Release signing must use
your own protected signing key; do not commit passwords or server tokens.
