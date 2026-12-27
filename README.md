# LopeShake

An American Truck Simulator plugin that makes your truck move the way its engine sounds.

LopeShake listens to your truck's engine and exhaust as they play, and uses the pulses in that sound to rock the cab and chassis and bounce the tachometer needle. A loping big-cam idle shakes the truck. A smooth idle barely moves it.

**[Download LopeShake](../../releases/latest)** | **[Download SPF Framework (required)](https://github.com/TrackAndTruckDevs/SPF-Framework/releases/latest)**

## Features

- **Driven by sound:** there is no preset rhythm, timer or random motion. If the engine sound can't be read, nothing moves.
- **Works with sound mods:** it reads whatever engine sound is playing and has no list of supported trucks or engines.
- **Real cab and chassis movement:** the truck is pushed through the game's own physics, not by shaking the camera.
- **Tachometer bounce:** the needle moves with the lope. The real engine speed and shifting are not changed.
- **Only your truck:** other traffic is left alone.
- **Adjustable while you play:** separate strengths for the cab, chassis and tachometer.

## Compatibility

| | |
|---|---|
| Game | American Truck Simulator, 64-bit, on Windows |
| Tested game version | 1.62.3.2s |
| SPF Framework | 1.2.9 or later |
| Euro Truck Simulator 2 | Not supported |
| Multiplayer | Not supported. Use it in single-player only. |

LopeShake relies on parts of the game's code that an update can change. After a game update, the shake or tachometer bounce may stop working until a new version of LopeShake is released.

You don't need to install the Microsoft Visual C++ Redistributable for LopeShake.

## Install

### Step 1: Install SPF Framework

[SPF Framework](https://github.com/TrackAndTruckDevs/SPF-Framework) is a free plugin manager for American Truck Simulator, made by Track'n'Truck Devs. LopeShake runs inside it and won't work without it. It is a separate download and is not included with LopeShake.

1. Close the game.
2. Go to the [SPF Framework download page](https://github.com/TrackAndTruckDevs/SPF-Framework/releases/latest).
3. Under **Assets**, download the installer. Its name looks like `spf-framework_v1.2.9.exe`.
4. Run it. It finds your game and puts the files in the right place.
5. Start the game and press **Delete**. If the SPF window opens, it is installed.

To install it by hand instead, download the SPF `.zip` and follow the instructions on the same page.

### Step 2: Install LopeShake

1. Close the game.
2. Download the LopeShake `.zip` from the [latest release](../../releases/latest). Don't use the "Source code" downloads. They don't contain the plugin.
3. Open the game's `spfPlugins` folder. On a default Steam install this is:

   ```
   C:\Program Files (x86)\Steam\steamapps\common\American Truck Simulator\bin\win_x64\plugins\spfPlugins
   ```

   If your game is somewhere else, right-click it in Steam and choose **Manage > Browse local files**, then open `bin\win_x64\plugins\spfPlugins`.
4. Copy the `LopeShake` folder from the zip into `spfPlugins`.

It should look like this:

```
plugins\
├── spf-framework.dll
├── spfAssets\
└── spfPlugins\
    └── LopeShake\
        ├── LopeShake.dll
        └── localization\
            └── en.json
```

Don't put `LopeShake.dll` directly in `plugins`. It only works inside `spfPlugins\LopeShake`.

### Step 3: Turn it on

SPF leaves new plugins switched off until you enable them.

1. Start the game and press **Delete** to open SPF.
2. In the **Plugin Manager**, find LopeShake and click **Enable**. You only need to do this once.
3. Get in a truck and start the engine.

The shake is easiest to see with a loping or rough-idle engine sound mod.

### Update or uninstall

- **Update:** close the game and copy the new `LopeShake` folder over the old one. Your settings are kept.
- **Uninstall:** close the game and delete the `LopeShake` folder from `spfPlugins`.

## Keys

| Key | Action |
|---|---|
| F9 | Turn the shake and tachometer bounce on or off |
| F8 | Start or stop a recording |
| Delete | Open the SPF window |

You can change the F8 and F9 keys in SPF's settings.

A recording saves the engine sound level and the truck's movement as CSV files in the `LopeShake\logs` folder. You only need it for troubleshooting.

## Settings

LopeShake creates a settings file named `LopeShake.cfg` in its folder the first time it runs. Open it in Notepad. Changes take effect about a second after you save, even while playing.

| Setting | What it does | Default |
|---|---|---|
| `cab` | How strongly the engine shakes the cab | `42%` |
| `chassis` | How strongly the engine shakes the chassis | `31%` |
| `tach` | How far the tachometer needle bounces | `50%` |

Each one goes from `0%` (off) to `100%`.

- **If the tires bounce, lower `chassis`.** The chassis sits on the wheels' suspension, so shaking it hard also moves the tires.
- **If Windows won't let you save the file,** run Notepad as administrator.

## Troubleshooting

| Problem | What to check |
|---|---|
| Pressing Delete doesn't open SPF | SPF Framework isn't installed correctly. Repeat step 1. |
| LopeShake isn't listed in SPF | Check that the DLL is at `spfPlugins\LopeShake\LopeShake.dll`, with no extra folder in between. |
| SPF says LopeShake needs a newer version | Update SPF Framework. |
| Nothing moves | Make sure LopeShake is enabled in SPF's Plugin Manager. Press F9 in case it is off, and make sure the engine is running. A very smooth engine sound gives little movement. |
| It stopped working after a game update | Check the [releases page](../../releases) for a new version. |
| The chassis moves but the cab doesn't | Some trucks have no separately suspended cab. |
| The tachometer doesn't bounce | Only tachometers with a needle are supported, not digital ones. |
| A setting is ignored | It must be a number from 0 to 100. |
| Windows or antivirus shows a warning | See below. |

LopeShake writes what it is doing, and any problems, to `plugins\spfAssets\logs\framework.log`. Look for lines containing `[LopeShake]`.

### Security warnings

`LopeShake.dll` is not digitally signed, and it changes how the game behaves while it runs. Some security software may warn about files like this. Only download LopeShake from this page.

## Report a problem

Open an [issue](../../issues) and include:

- your game version and SPF Framework version
- the truck and any engine or sound mods
- what you expected and what happened
- your `framework.log` file

## Planned

- Trailer shake
- Extra twist under acceleration, scaled by load
- Engine vibration setting off alarms or horns on nearby vehicles

## Credits and license

Made by Driven to DIY Mitch.

Built with [SPF Framework](https://github.com/TrackAndTruckDevs/SPF-Framework) by Track'n'Truck Devs, licensed under Apache 2.0. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

LopeShake is free to use, but it is not open source. See [LICENSE.txt](LICENSE.txt).

LopeShake is an unofficial fan project. It is not affiliated with or endorsed by SCS Software or Track'n'Truck Devs.
