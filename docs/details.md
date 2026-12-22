# Details

[Dethrace](https://github.com/dethrace-labs/dethrace) is the code of Carmageddon, rebuilt from the original program. [armac911/Carmageddon-Android-Port](https://github.com/armac911/Carmageddon-Android-Port) builds it for 64-bit ARM. `carmageddon-build` takes a fixed commit of that port, applies `android/port.patch`, adds the save backup and packs your data files. It runs as native code, without a translator.

## Data files

`carmageddon-build` takes the folder that holds one or both of these files:

| File                             | Game        |
|----------------------------------|-------------|
| `carmageddon-original-data.zip`  | Carmageddon |
| `carmageddon-splatpack-data.zip` | Splat Pack  |

`carmageddon-pack-data` makes them. It keeps the folders `DATA` and `MUSIC` and leaves the DOS programs out. When one game is not in the APK, its start opens the page of the port that imports a ZIP or a GOG installer.

## Options

| Variable           | Default                      | Use                                             |
|--------------------|------------------------------|-------------------------------------------------|
| `ANDROID_HOME`     | none                         | the Android SDK                                 |
| `ANDROID_NDK_HOME` | the one in the SDK           | the Android NDK                                 |
| `WORK`             | `~/.cache/carmageddon-tools` | the build folder                                |
| `JOBS`             | one for each processor       | compiler jobs                                   |
| `KEYSTORE`         | made on first use            | the signing key; `none` leaves the APK unsigned |
| `KEY_ALIAS`        | `port`                       | the name of the key in the keystore             |
| `KEY_PASS_FILE`    | none                         | a file with the password of your keystore       |
| `EDITION_VERSION`  | newest release               | the version after `MattFor Edition` in the app  |

The key is in `~/.local/share/carmageddon-tools/key.jks`. Keep it: Android installs an update only when it has the same signature. Without the key you must remove the app, and that deletes its progress.

## What the patch changes

- The icon starts the game. On the first start it unpacks the data and shows the progress.
- The settings page of the port moved to the menu of the icon. It shows `MattFor Edition` and its version.
- The picture fills the screen, and the limit is 120 frames per second. You can change both in the settings.
- The menus of the game fill the height of the screen.
- Buttons, counters and dials keep a distance from the screen edges: 44 dp at the sides, or the camera cutout when it is wider, and 14 dp at the top and bottom. The dials and the power-up icons move off the touch controls.
- A touch at the very edge still reaches the control beside it.
- Damage, the camera and the map work above 100 frames per second.
- A quick tap in a menu is not lost.
- Some faults in the drawing, sound and memory code are fixed.
- Saves are in a folder of their own, so a backup holds no game data.

## An older installation

The app has its own package name, `com.dethrace.carmageddon`. It installs beside the app of the port and does not see its saves.

## Run the build in a sandbox

The build runs the Gradle scripts of another project. To run it in a sandbox, make the repository, the data folder and `WORK` visible there, and set `KEYSTORE=none`. Then sign the APK outside with `apksigner`.

## Licences

| Part                               | Licence                                        |
|------------------------------------|------------------------------------------------|
| scripts, save backup, documents    | MIT, [LICENSE](../LICENSE)                     |
| `android/port.patch`               | GPL-3.0, [android/LICENSE](../android/LICENSE) |
| Carmageddon Android Port, Dethrace | GPL-3.0                                        |
| SDL 2                              | zlib                                           |

The patch holds lines of the port as context, so it has the licence of the port. The README of Dethrace also says that its code is for non-commercial use only. The game data belongs to its owner.
