# Dimlight

**Stock AOD for the Galaxy A17 5G: a KernelSU module that brings Samsung's native Always On Display to the SM-A176B on One UI 9.**

Dimlight overlays Samsung's own AODService on the stock system and fixes the conflicts that causes, so you get the original AOD with a basic clock and an AOD wallpaper, and no third-party fullscreen AOD app.

> **Status: open beta (v1.1 r8).** The lock screen clock, the AOD settings page, AOD with wallpaper and the clock all work on the tested phone. A few limitations and bugs remain (see [Known issues](#known-issues)). A newer build is in [closed beta](#closed-beta-r81) and testers are welcome. If a change in the AOD settings page seems to do nothing, see [Applying changes to AOD settings](#applying-changes-to-aod-settings).

---

## Tested on

| | |
|---|---|
| Device | Galaxy A17 5G (SM-A176B) |
| Android / UI | Android 17, One UI 9 |
| Firmware | `A176BXXU8DZJ5` |
| Root | KernelSU with the [`meta-overlayfsx`](https://github.com/RipperHybrid/Meta-Overlayfsx) metamodule |
| Module version | `8.9.66.1-r8` (versionCode `896601006`) |

Other Samsung phone models are untested, and the outcome is unexpected. Proceed with caution. Note that the installer's model check (in `customize.sh`) currently refuses anything that isn't `SM-A176*`, so you would have to edit it out first.

## What it does

1. **Adds Samsung's AODService** (version 8.9.66.1) as a system_ext priv-app, with its permission XMLs.
2. **Fixes the missing lock screen clock.** Stock firmware already includes `com.samsung.android.app.clockpack`, which registers four SystemUI plugins. AODService registers the same four with identical class names, so SystemUI sees duplicates and drops the clock. `service.sh` disables AODService's four copies after boot:
   - `PluginKeyguardStatusViewImpl`
   - `UfClockProvider`
   - `LockItemPluginService`
   - `PluginViewCoverImpl`

   The AOD plugin (`PluginAODImpl`) stays enabled.
3. **Fixes the AOD settings crash and enables the AOD wallpaper.** AODService's database code adds its settings table only when the `CLOCKPACK_ITEM` floating feature does not contain `clockpackversion`. On this firmware it does, so the table was skipped and the app crashed on start. The module ships its own copy of `/system/etc/floating_feature.xml` (your stock file plus edits): it adds an `AOD_ITEM` line, removes the `CLOCKPACK_ITEM` line, and sets `SEC_FLOATING_FEATURE_LCD_CONFIG_AOD_FULLSCREEN` to `1`, which turns on the AOD wallpaper. Do not add `clockpackversion` back, or the crash returns.
4. **Turns AOD on once.** On the first boot after the first install, `service.sh` sets `aod_mode=1`. After that your own setting is left alone, until you re-install or update the module (see [Known issues](#known-issues)).
5. **Compiles AODService.** About 45 seconds after boot, `service.sh` compiles the AODService package with `speed` if it isn't already. Otherwise the package runs uncompiled (`run-from-apk`) and its plugin loads slower when the screen turns off. This is done once and survives reboots. It is redone after a module update, because the APK is replaced.

## Requirements

- Galaxy A17 5G (SM-A176B), rooted with KernelSU
- A metamodule that mounts module files (tested with [`meta-overlayfsx`](https://github.com/RipperHybrid/Meta-Overlayfsx))
- adb (optional, for logs and rollback)

## Download

The completed, ready-to-flash module zip (`DimLight_V1_1_r8.zip`, release **v1.1 r8 open beta**) is in the [Releases](../../releases) section. There's nothing to build. It already includes Samsung's AODService 8.9.66.1 APK, the permission XMLs, `service.sh`, and the modified `floating_feature.xml`.

## Closed beta (r8.1)

The public release is **v1.1 r8**. A newer build, **r8.1**, is in closed beta while the major bugs listed under [Known issues](#known-issues) are being worked on. It is not in the Releases section; testers get it directly.

What r8.1 changes so far:

- Re-installing or updating the module no longer switches AOD on again. The "forced once" marker is kept outside the module folder.
- Only one copy of `service.sh` runs at a time, so a manual run can't collide with the boot-time compile.

Not fixed yet, and the main reason for the closed beta: changes in the AOD settings page not applying until SystemUI restarts, and notifications not showing on the AOD.

**Want to join?** You need a Galaxy A17 5G (SM-A176B), or another A1x series phone, with KernelSU and one of these versions:

- **One UI 9:** the version Dimlight is built and tested on.
- **One UI 8.5:** I would love to have some users on One UI 8.5 to test the lock screen to AOD transition, to see whether it has no black gap in between.
- **One UI 8:** might not work.

You should be comfortable using adb and sending logs or settings dumps. Closed beta builds can be unstable and can change between versions. **Do not flash the public zip on a different model.** The installer refuses anything that isn't an SM-A176* and the files are made for the A17, so other models get a separate test build from me.

To ask for access, message me on **TikTok** ([liff.flac](https://www.tiktok.com/@liff.flac)) or **Discord** (`liff_09`). Tell me your phone model, your firmware version, your KernelSU version and metamodule, and which Dimlight version you run now.

## Installing

1. Flash the zip in KernelSU Manager.
2. Do a **full reboot** (not a soft reboot), so the module files get mounted.
3. Make sure no older AODService module is installed alongside this one. The module id is unchanged between revisions, so a new flash updates in place.
4. Do not use this together with the [GueRapii AODFullScreen-Enabler](https://github.com/GueRapii/AODFullScreen-Enabler). Both overlay `floating_feature.xml` and will conflict.
5. Open **Settings > Lock screen > Always On Display** and set it up. If a change doesn't seem to apply, restart SystemUI (see [Known issues](#known-issues)).

**Updating the module:** every re-install or update sets `aod_mode=1` once more, because the marker that remembers it lives in the module folder, which is replaced on update. If you don't want that, create the file `no_force_aod` (see [Options](#options)) after flashing and before rebooting.

## Applying changes to AOD settings

The AOD settings page can show a new value that the system does not use yet. Switching AOD on or off, the display mode and the wallpaper toggle may only apply after **SystemUI restarts**. Either soft restart the phone, or restart SystemUI as root.

Windows (`cmd` or PowerShell):

```
adb shell "su -c 'for p in $(pidof com.android.systemui); do kill $p; done'"
```

Linux or macOS (the `$` is escaped so your own shell doesn't run `pidof`):

```
adb shell "su -c 'for p in \$(pidof com.android.systemui); do kill $p; done'"
```

The screen may blink briefly. This is a workaround, and the underlying cause is not yet confirmed (see [Known issues](#known-issues)).

## Rolling back

Disable the module in KernelSU Manager and reboot, or from a shell:

```
adb shell "su -c 'touch /data/adb/modules/aodservice_a176b_v2/disable'"
```

Then do a full reboot. This turns off all of the module's changes. Removing the module also deletes its log.

The compile step needs no undoing: the compiled code belongs to the AODService package, which goes away with the module. (`cmd package compile --reset` did not clear the compiled state in testing; `cmd package compile -m verify -f com.samsung.android.app.aodservice` does.)

## Options

Create an empty file in `/data/adb/modules/aodservice_a176b_v2/` and reboot to change behavior:

| File | Effect |
|---|---|
| `no_force_aod` | Don't set `aod_mode=1` |
| `no_compile` | Skip the `speed` compile of AODService |
| `allow_lock_plugins` | Test switch: re-enable AODService's four lock-screen plugins (the lock clock is expected to vanish again) |

Delete the file and reboot to go back. Example:

```
adb shell "su -c 'touch /data/adb/modules/aodservice_a176b_v2/no_compile'"
```

## Logs

- `/data/local/tmp/aodservice_a176b.log` (and `.log.prev` from the previous boot): what `service.sh` did, the compile result, and which plugins SystemUI can still discover. It also records the AOD settings before and after the script runs.

  ```
  adb shell "su -c 'cat /data/local/tmp/aodservice_a176b.log'"
  ```
- Compile status of AODService (look for the `aodservice` entry and `status=speed`):

  ```
  adb shell "su -c 'dumpsys package dexopt'" > dexopt.txt
  ```
- To capture an AOD session: clear the log, turn the screen off for about 15 seconds, wake it, then save `logcat`.

On Windows `cmd`, avoid `|` inside nested quotes. Redirect output to a file instead.

## Known issues

These are observed behavior on one phone. Explanations marked *(interpretation)* are not proven.

- **The AOD clock may not show if AOD is switched off.** In an earlier capture where it was missing, SystemUI treated AOD as disabled:

  ```
  AODPreventBurnInMonitor: start skipped by not AODEnabled
  AlwaysOnDisplayEx: startAOD: ... mIsEnabled = false, mReason = AOD OFF
  ```

  The plugin loaded and the clock data was read, but nothing rendered. `aod_mode` was `0` at the time. The module now sets it to `1` once (r7 and later), which is the intended fix. On one boot `aod_mode` and `aod_show_lockscreen_wallpaper` were `0` again before the script ran, and the cause is unknown (a manual change, power saving mode, or something else).
- **The clock does not move for burn-in protection.** Only the charging info moves, about 2×3 px per minute. The clock stayed at the same position in 96 log readings. *(Interpretation: in the fullscreen layout the AOD draws the lock screen clock, which has no self-move.)* No setting changes this, and it does not look fixable from a module.
- **Changes in the AOD settings page don't apply until SystemUI restarts.** The page shows the new value, but the system keeps using the old one. This affects switching AOD on or off, the display mode and, very likely, the AOD wallpaper toggle. Confirmed by two users. **Workaround:** soft restart the phone, or force-stop SystemUI as root:

  ```
  adb shell "su -c 'for p in $(pidof com.android.systemui); do kill $p; done'"
  ```

  *(Interpretation: the settings page writes a value that SystemUI only reads when it starts.)* The cause is not yet confirmed.
- **Black gap of about 0.8 s when pressing the power button.** Panel off, DozeService start, AOD plugin load, AOD UI build, panel in doze. About 220 ms of the system part and about 200 ms of the panel switch can't be changed by a module. The compile step shortened plugin loading in one sample (about 0.67 s total). That is a single measurement, not a guarantee.
- **AOD to lock screen: the clock and "now bar" don't animate**, only the wallpaper does. Same in r7 and r8. *(Interpretation: SystemUI behavior.)*
- **"Erase background" stays grayed out** in the AOD wallpaper settings.
- **`AOD_ITEM=aodversion=7`: the key is confirmed, the value is not.** AODService reads the `aodversion` key (it is in the APK). Adding the `AOD_ITEM` line makes the settings table get created and stops the settings crash. Nothing shows what the number 7 means or whether other values would behave differently, and no other value was tested.

- **Re-installing or updating re-forces `aod_mode=1` once.** The "forced once" marker is stored in the module folder, which is replaced on update. Workaround: create `no_force_aod` after flashing and before rebooting. A fix is in the [closed beta](#closed-beta-r81).
- **Notifications don't show on the AOD.** Confirmed on two phones. The AOD itself (clock, wallpaper) works, but notification icons never appear. The cause is not known yet and it is being investigated.

**Reported, not yet investigated or confirmed:**

- With AOD switched off completely, the AOD is reported to still show for about a minute before the screen turns off. *(Likely the SystemUI restart issue above; not retested.)*
- After the AOD wallpaper has been enabled once and then disabled, the AOD is reported to never go fully black again. *(Likely the same SystemUI restart issue; not retested.)*
- Choosing "Always On Display" is reported to behave like "Tap to show". *(Likely the same SystemUI restart issue; not retested.)*

## Help wanted

If you can test, the most useful information is a before and after settings dump around the problem you see. Take one before you change an AOD setting:

```
adb shell "settings list system" > before_system.txt
adb shell "settings list secure" > before_secure.txt
```

Change the setting in the AOD settings page, then take another:

```
adb shell "settings list system" > after_system.txt
adb shell "settings list secure" > after_secure.txt
```

Attach all four files. They show which values the settings page actually changes. Please also say:

- Which module version you have (shown in KernelSU Manager).
- Whether the problem goes away after restarting SystemUI.
- Whether "Always On Display" and "Tap to show" behave differently after restarting SystemUI.

Logs from a boot where the AOD clock is missing, and from one where it works, are also helpful. Also useful:

- The `AOD_ITEM` lines from `/system/etc/floating_feature.xml` on a Samsung phone that ships native AOD, to check whether the value 7 is the one Samsung uses.
- Ideas for moving the AOD clock for burn-in, for making the clock and now bar animate on wake, or for shortening the black gap on screen-off.

## Licensing

The scripts and documentation written for this module (`service.sh`, `customize.sh`, `uninstall.sh` and this README) are released under the MIT License. See `LICENSE`.

Samsung's AODService APK and the stock `floating_feature.xml` (which this module edits) remain Samsung's software and are **not** covered by that license. This project is not affiliated with Samsung.

## Credits

Made with love by **Liff** <3

- **Liff**: project owner, device testing and logs.
- **Codex**: the original AODService module (`AODService_A176B_v2`) this is based on.
- **Claude** (Anthropic): debugging, module fixes and documentation. Credited as a co-author on commits.

## Disclaimer

This modifies system files and package state on a rooted device. Use it at your own risk. Keep a way to disable the module (KernelSU Manager, or the rollback command above) before you flash.
