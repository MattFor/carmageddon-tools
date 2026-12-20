# Details

Two routes make Carmageddon playable on modern 64-bit-only Android phones.

## Route A: native ARM64 Dethrace (recommended)

[armac911/Carmageddon-Android-Port](https://github.com/armac911/Carmageddon-Android-Port) (GPLv3) builds [dethrace-labs/dethrace](https://github.com/dethrace-labs/dethrace) natively for `arm64-v8a` with 16 KB ELF alignment, widescreen modes, 60–144 FPS support, touch and gamepad controls, OGG music, and separate installs/saves for Carmageddon and Splat Pack.

| Field       | Value                                                              |
|-------------|--------------------------------------------------------------------|
| Package     | `com.androgaming.carma.next` (`0.9.7`, versionCode `32`)           |
| APK SHA-256 | `ca8163b3991a4078b80a3ee0cc74a4dad864a5e6a16967e214b08d7ceee1b3d8` |
| Permissions | `VIBRATE` only (no `INTERNET` or storage permissions)              |

After running `carmageddon-install dethrace`, open Carmageddon Android Port, select Carmageddon (and optionally Splat Pack), tap **Import ZIP or GOG installer**, and pick the pushed ZIP files from `Download/`. You can delete the ZIPs after import succeeds.

## Route B: 2013 Stainless Games mobile remaster via Armbat

The official Android remaster (`com.stainlessgames.carmageddon`, `1.8.507`) is 32-bit `armeabi-v7a` only. It runs in [dima-xd/armbat](https://github.com/dima-xd/armbat) `v0.2.2`+ (including PR #275 fixing FMOD audio on Android 17). When the matching OBB is present, `ParsonsLoader` skips Google Play Licensing and runs offline.

| File                                          | Size             | SHA-256                                                            |
|-----------------------------------------------|------------------|--------------------------------------------------------------------|
| `com.stainlessgames.carmageddon_1.8.507.apk`  | 69,443,467 bytes | `71c449d4a77b2226577908f3864e9d3c0fb14f01b88d155d04269e429c13251b` |
| `main.507.com.stainlessgames.carmageddon.obb` | 78,692,000 bytes | `f35bed98ef82c7c5b316437a3bb5cb89d2c0f917f06a9e07e4718024dc4a59e3` |
