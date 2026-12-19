# Installation

**Requirements:** macOS 13 Ventura or later, Apple silicon (M1–M4) or Intel.

## Download

1. Download the latest release from [Releases](https://github.com/jandiradmin/ExoCommander/releases/latest) and unzip it.
2. Move **ExoCommander** to the Applications folder.
3. Open it. The app is signed with Developer ID and notarized by Apple, so macOS opens it without the “unidentified developer” warning.

## Homebrew

```sh
brew tap jandiradmin/tap
brew trust jandiradmin/tap
brew install --cask exocommander
```

Update with:

```sh
brew upgrade --cask exocommander
```

Since 0.12.2 ExoCommander checks once a day whether there is a newer version and tells you. It only asks GitHub for the latest version number; nothing about you is sent. Check at any time: ExoCommander → Check for Updates…. To turn it off: Settings → Behavior.

## Language

ExoCommander speaks English, Ukrainian and Russian. It follows macOS, or choose the language in **Settings → Behavior** (takes effect after a restart).

Coming to the Mac App Store and Setapp.
