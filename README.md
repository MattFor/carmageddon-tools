# Carmageddon Tools

[![CI](https://github.com/MattFor/carmageddon-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/carmageddon-tools/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Build Carmageddon and its Splat Pack from your own PC copy as one app for 64-bit Android phones.

![Four views of the game at the shape of a phone screen: the start of a race, a crash, the cockpit and a race in Splat Pack](docs/images/showcase.png)

The game is by Stainless Games. [Dethrace](https://github.com/dethrace-labs/dethrace) rebuilt its code, and [Carmageddon Android Port](https://github.com/armac911/Carmageddon-Android-Port) by armac911 brought that to Android. This recipe adds a patch to the port and puts your game data in the APK.

## Features

- Tap the icon and the game starts. There is no import and no start menu before it.
- Hold the icon for **Splat Pack**, **Settings**, **Back up save** and **Restore save**.
- The picture fills the whole screen, at up to 120 frames per second.
- The Back key opens the pause menu. The game also pauses when you leave it.
- The app asks for no network permission.
- `carmageddon-pack-data` makes the data files from a folder, a `.zip` or a `.7z` archive.

## Requirements

- Your own PC copy of Carmageddon, Splat Pack or both
- An ARM64 phone with Android 10 or newer
- Linux with `git`, `curl`, `zip`, `unzip`, JDK 17, and `7z` for `.7z` archives
- Android SDK: platform 35, build-tools 36.0.0, CMake 3.22.1 and NDK 27.2.12479018

## Install

```sh
git clone https://github.com/MattFor/carmageddon-tools
cd carmageddon-tools
./install
```

`./install` links `carmageddon-pack-data` and `carmageddon-build` into `~/.local/bin`. Keep the clone: the links point into it.

## Usage

```sh
carmageddon-pack-data carmageddon.7z data/carmageddon-original-data.zip
carmageddon-pack-data splat-pack.7z data/carmageddon-splatpack-data.zip
export ANDROID_HOME=~/Android/Sdk
carmageddon-build data carmageddon.apk
adb install -r carmageddon.apk
```

The APK holds the game, so keep it for yourself. [docs/details.md](docs/details.md) has the options and what the patch changes.

## Removal

```sh
./install --remove
```

This removes the links. The signing key stays in `~/.local/share/carmageddon-tools`, and the build folder in `~/.cache/carmageddon-tools`.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).

`android/port.patch` changes a GPL-3.0 project and is under the GPL-3.0, see [android/LICENSE](android/LICENSE).
