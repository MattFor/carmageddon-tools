# Carmageddon Tools

[![CI](https://github.com/MattFor/carmageddon-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/carmageddon-tools/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Data packager and Android installer for Carmageddon and Splat Pack on 64-bit phones (native Dethrace and 2013 mobile).

![Pack the data of a PC copy into a ZIP, the Android port ready to race with it, a race on the phone with touch controls, and a crash in Dethrace on a PC](docs/images/showcase.png)

## Features

- Repackage your own PC Carmageddon or Splat Pack `.7z`, `.zip`, or folder into a clean `DATA/` + `MUSIC/` ZIP with `carmageddon-pack-data`.
- Install the native `arm64-v8a` Dethrace port ([armac911/Carmageddon-Android-Port](https://github.com/armac911/Carmageddon-Android-Port), GPLv3, 16 KB aligned, zero network permissions) and push your data ZIPs with `carmageddon-install dethrace`.
- Optionally stage the authentic 2013 Stainless Games Android remaster (`com.stainlessgames.carmageddon`, 32-bit) and its OBB into `/sdcard/armbat/` for [dima-xd/armbat](https://github.com/dima-xd/armbat) with `carmageddon-install mobile`.
- Verify official SHA-256 digests before touching the device.
- The repository holds no game files.

## Requirements

- Linux with `bash`, `zip`, `unzip`, `sha256sum`, `adb`, and `7z` (for `.7z` archives)
- Your own PC Carmageddon / Splat Pack data (for Dethrace) or Stainless Games APK + OBB (for mobile)

## Install

```sh
git clone https://github.com/MattFor/carmageddon-tools
cd carmageddon-tools
./install
```

`./install` links `carmageddon-pack-data` and `carmageddon-install` into `~/.local/bin`. Keep the clone: the links point into it.

## Usage

```sh
carmageddon-pack-data dethrace.7z carmageddon-original-data.zip
carmageddon-pack-data "dethrace (SplatPack).7z" carmageddon-splatpack-data.zip
carmageddon-install dethrace carmageddon-android-port-0.9.7-arm64.apk carmageddon-original-data.zip carmageddon-splatpack-data.zip
carmageddon-install mobile com.stainlessgames.carmageddon_1.8.507.apk main.507.com.stainlessgames.carmageddon.obb
```

[docs/details.md](docs/details.md) has the audit summary, verified digests, and in-app import steps.

## Removal

```sh
./install --remove
```

This removes the links. Installed games and saves stay on the phone.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
