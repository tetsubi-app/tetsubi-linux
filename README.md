# Tetsubi for Linux

Tetsubi is a music player for your own [Jellyfin](https://jellyfin.org/) server, built around listening to whole albums. This page is where the Linux app is released. It's free; if you enjoy it, you can [support it on Ko-fi](https://ko-fi.com/jake74).

![Tetsubi on Linux, showing Home with an album released on this day and favourite albums](images/home.png)

Website and support: [tetsubi.app](https://tetsubi.app). Tetsubi is made by DEKIRU Ltd and isn't affiliated with the Jellyfin project.

## Install

### Flatpak (recommended)

Works on any distribution with Flatpak, and updates itself through your software centre (Discover, GNOME Software) or `flatpak update`:

```bash
flatpak install --user https://tetsubi-app.github.io/tetsubi-linux/tetsubi.flatpakref
```

Then open Tetsubi from your app menu, or run `flatpak run gg.dekiru.musicplayer`. Playback is built in, so there's nothing else to install. The runtime comes from Flathub, which is added automatically if you don't have it.

To install a single release without updates, download `Tetsubi-<version>-x86_64.flatpak` from the [latest release](https://github.com/tetsubi-app/tetsubi-linux/releases/latest) and run:

```bash
flatpak install --user Tetsubi-<version>-x86_64.flatpak
```

### Other packages

`.deb` (Debian, Ubuntu), `.rpm` (Fedora, openSUSE) and an `.AppImage` are on the [latest release](https://github.com/tetsubi-app/tetsubi-linux/releases/latest), next to the Flatpak. These play through mpv: the `.deb` installs it for you; with the `.rpm` or AppImage, install `mpv` (on Fedora, `mpv-libs`). They tell you when a newer version is out; the Flatpak updates through Flatpak instead.

The Android APK is there too.

Only x86-64 Linux builds are made for now.

## Get release emails

Choose **Watch ▸ Custom ▸ Releases** at the top of this page to get an email when a new version comes out.

## Uninstall

```bash
flatpak uninstall --user gg.dekiru.musicplayer
```

Add `--delete-data` to remove your login, settings and downloaded albums as well.

## Problems and ideas

Please open an issue [here](https://github.com/tetsubi-app/tetsubi-linux/issues), or get in touch through [tetsubi.app](https://tetsubi.app).
