# Dimlight

**Stock AOD for the Galaxy A17 5G: a KernelSU module that brings Samsung's native Always On Display to the SM-A176B on One UI 9.**

Dimlight overlays Samsung's own AODService on the stock system and fixes the conflicts that causes, so you get the original AOD with a basic clock and an AOD wallpaper, and no third-party fullscreen AOD app.

> **Status: open beta (v1.1 r8).** The lock screen clock, the AOD settings page, AOD with wallpaper and the clock all work on the tested phone. A few limitations and bugs remain (see [Known issues](#known-issues)). A newer build is in [closed beta](#closed-beta-r82) and testers are welcome. If a change in the AOD settings page seems to do nothing, see [Applying changes to AOD settings](#applying-changes-to-aod-settings).

---

## Tested on

| | |
|---|---|
| Device | Galaxy A17 5G (SM-A176B) |
| Android / UI | Android 17, One UI 9 |
| Firmware | `A176BXXU8DZJ5` |
| Root | KernelSU with the [`meta-overlayfsx`](https://github.com/RipperHybrid/Meta-Overlayfsx) metamodule |
| Module version | `8.9.66.1-r8` (versionCode `896601006`) |

Other Samsung phone models are untested, and the outcome is unexpected. Proceed with caution. The public r8 installer refuses anything that isn't `SM-A176*`. Other models are only supported by the [closed beta (r8.2)](#closed-beta-r82), and only if you opt in on purpose.

## What it does

1. **Adds Samsung's AODService** (version 8.9.66.1) as a system_ext priv-app, with its permission XMLs.
2. **Fixes the missing lock screen clock.** Stock firmware already includes `com.samsung.android.app.clockpack`, which registers four SystemUI plugins. AODService registers the same four with identical class names, so SystemUI sees duplicates and drops the clock. `service.sh` disables AODService's four copies after boot:
   - `PluginKeyguardStatusViewImpl`
   - `UfClockProvider`
   - `LockItemPluginService`
   - `PluginViewCoverImpl`

   The AOD plugin (`PluginAODImpl`) stays enabled.
3. **Fixes the AOD settings crash and enables the AOD wallpaper.** AODService's database code adds its settings table only when the `CLOCKPACK_ITEM` floating feature does not contain `clockpackversion`. On this firmware it does, so the table was skipped and the app crashed on start. The module changes `/system/etc/floating_feature.xml` in three ways: it adds an `AOD_ITEM` line, removes the `CLOCKPACK_ITEM` line, and sets `SEC_FLOATING_FEATURE_LCD_CONFIG_AOD_FULLSCREEN` to `1`, which turns on the AOD wallpaper. Do not add `clockpackversion` back, or the crash returns. (The public r8 ships a full copy of the A17's edited file. From r8.2 the installer edits the phone's own file instead, see [Closed beta](#closed-beta-r82).)
4. **Turns AOD on once.** On the first boot after the first install, `service.sh` sets `aod_mode=1`. After that your own setting is left alone, until you re-install or update the module (see [Known issues](#known-issues)).
5. **Compiles AODService.** About 45 seconds after boot, `service.sh` compiles the AODService package with `speed` if it isn't already. Otherwise the package runs uncompiled (`run-from-apk`) and its plugin loads slower when the screen turns off. This is done once and survives reboots. It is redone after a module update, because the APK is replaced.

## Requirements

- Galaxy A17 5G (SM-A176B), rooted with KernelSU
- A metamodule that mounts module files (tested with [`meta-overlayfsx`](https://github.com/RipperHybrid/Meta-Overlayfsx))
- adb (optional, for logs and rollback)

## Download

The completed, ready-to-flash module zip (`DimLight_V1_1_r8.zip`, release **v1.1 r8 open beta**) is in the [Releases](../../releases) section. There's nothing to build. It already includes Samsung's AODService 8.9.66.1 APK, the permission XMLs, `service.sh`, and the modified `floating_feature.xml`.

## Closed beta (r8.2)

The public release is **v1.1 r8**. A newer build, **r8.2**, is in closed beta while the major bugs listed under [Known issues](#known-issues) are being worked on. It is not in the Releases section; testers get it directly. Please don't share the zip outside the beta channel.

What r8.2 changes so far:

- **Installs on other Samsung models (opt-in).** The installer now edits the phone's own `floating_feature.xml` with the three changes described above, instead of shipping the A17's whole file, which would overwrite another model's file. It checks the result and refuses to continue if it's wrong. On the A17 it produces the same lines as r8.1.
- **The installer refuses to install on:**
  - phones that aren't Samsung;
  - Android older than 15;
  - phones that already have Samsung's own AODService, because Dimlight would conflict with it.
- **On any model other than SM-A176B, the installer stops** unless you opt in on purpose, before flashing:

  ```
  adb shell "touch /data/local/tmp/dimlight_allow_other_models"
  ```
- Carried over from r8.1: re-installing or updating the module no longer switches AOD on again (the "forced once" marker is kept outside the module folder), and only one copy of `service.sh` runs at a time, so a manual run can't collide with the boot-time compile.

**Warning for other models:** r8.2 has only run on the A17. It was tested against stubbed install scenarios (including a corrupt source file, a CRLF file and an update over an existing install), but not on any other real phone. The AODService APK was built for Android 17, so One UI 8 phones are a real risk. **Other models can bootloop.** If that happens, boot into KernelSU safe mode (which disables modules), then remove the module. See [Rolling back](#rolling-back).

Not fixed yet, and the main reason for the closed beta: changes in the AOD settings page not applying until SystemUI restarts, notifications not showing on the AOD, the clock not moving, and the missing battery icon. Notifications, the clock and the battery icon appear to depend on SystemUI's own code, which is being investigated next.

**Want to join?** You need any Samsung A series phone that doesn't have AOD, with KernelSU, on one of these versions:

- **One UI 9:** the version Dimlight is built and tested on.
- **One UI 8.5:** I would love to have some users on One UI 8.5 to test the lock screen to AOD transition, to see whether it has no black gap in between.
- **One UI 8:** might not work.

You should be comfortable using adb and sending logs or settings dumps. Closed beta builds can be unstable and can change between versions. **Do not flash the public r8 zip on a different model.** Its installer refuses anything that isn't an SM-A176* and its files are made for the A17.

To ask for access, message me on **TikTok** ([liff.flac](https://www.tiktok.com/@liff.flac)) or [My Discord server!](https://discord.gg/44Sns65HaG). Tell me your phone model, your firmware version, your KernelSU version and metamodule, and which Dimlight version you run now.

## Installing

1. Flash the zip in KernelSU Manager.
2. Do a **full reboot** (not a soft reboot), so the module files get mounted.
3. Make sure no older AODService module is installed alongside this one. The module id is unchanged between revisions, so a new flash updates in place.
4. Do not use this together with the [GueRapii AODFullScreen-Enabler](https://github.com/GueRapii/AODFullScreen-Enabler). Both overlay `floating_feature.xml` and will conflict.
5. Open **Settings > Lock screen > Always On Display** and set it up. If a change doesn't seem to apply, restart SystemUI (see [Known issues](#known-issues)).

**Updating the module:** with the public r8, every re-install or update sets `aod_mode=1` once more, because the marker that remembers it lives in the module folder, which is replaced on update. If you don't want that, create the file `no_force_aod` (see [Options](#options)) after flashing and before rebooting. The closed beta (r8.1 and later) no longer does this.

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

If the phone **bootloops**, boot into KernelSU safe mode, which disables modules, then remove or disable the module.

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

Closed beta r8.2 also uses one file outside the module folder: `/data/local/tmp/dimlight_allow_other_models`, which you create **before flashing** to allow installing on a model other than SM-A176B.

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
- **The clock does not move for burn-in protection.** Only the charging info moves, about 2×3 px per minute. The clock stayed at the same position in 96 log readings. *(Interpretation: in the fullscreen layout the AOD draws the lock screen clock, which has no self-move. The clock's own mover is only created when a face-widget model exists, and only the charging info moves in the logs.)* The only self-move property found, `debug.aod.live_clock.selfmove_internal`, is read only on `eng` or `userdebug` builds, so it does nothing on a normal phone. No setting changes this, and it does not look fixable from a module.
- **Changes in the AOD settings page don't apply until SystemUI restarts.** The page shows the new value, but the system keeps using the old one. This affects switching AOD on or off, the display mode and, very likely, the AOD wallpaper toggle. Confirmed by two users. **Workaround:** soft restart the phone, or force-stop SystemUI as root:

  ```
  adb shell "su -c 'for p in $(pidof com.android.systemui); do kill $p; done'"
  ```

  *(Interpretation: the settings page writes a value that SystemUI only reads when it starts.)* The cause is not yet confirmed.
- **Black gap of about 0.8 s when pressing the power button.** Panel off, DozeService start, AOD plugin load, AOD UI build, panel in doze. About 220 ms of the system part and about 200 ms of the panel switch can't be changed by a module. The compile step shortened plugin loading in one sample (about 0.67 s total). That is a single measurement, not a guarantee.
- **AOD to lock screen: the clock and "now bar" don't animate**, only the wallpaper does. Same in r7 and r8. *(Interpretation: SystemUI behavior.)*
- **"Erase background" stays grayed out** in the AOD wallpaper settings.
- **`AOD_ITEM=aodversion=7`: the key is confirmed, the value is not.** AODService reads the `aodversion` key (it is in the APK). Adding the `AOD_ITEM` line makes the settings table get created and stops the settings crash. Nothing shows what the number 7 means or whether other values would behave differently, and no other value was tested.
- **Notifications don't show on the AOD.** Confirmed on two phones. The AOD itself (clock, wallpaper) works, but notification icons never appear. Notifications reach the AOD through `PluginAODNotificationManager`, an interface that SystemUI supplies. No setting or feature flag was found in the plugin to change this, so it appears to depend on SystemUI's own code. *(Interpretation, not proven.)*
- **The battery icon isn't shown on the AOD.** *(Interpretation: it may be tied to the plugin's "informative" layouts. Not traced yet.)*
- **Re-installing or updating re-forces `aod_mode=1` once (public r8 only).** The "forced once" marker is stored in the module folder, which is replaced on update. Workaround: create `no_force_aod` after flashing and before rebooting. Fixed in the [closed beta](#closed-beta-r82).
- **Other models are untested.** r8.2 can install on other Samsung models with an opt-in, but it has not run on any of them. Other models may bootloop, and the APK was built for Android 17.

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
- For notifications: a log captured while a test notification is posted with the screen off:
  1. `adb logcat -b all -c`
  2. Turn the screen off so the AOD shows.
  3. `adb shell "cmd notification post -t Test tag Hello"`
  4. Wait 15 seconds, then `adb logcat -b all -d > aod_noti.txt`
- Closed beta testers on a model other than the A17: whether the install worked, whether the phone booted, and whether the AOD shows. Please give your exact model and firmware either way.

## Licensing

The scripts and documentation written for this module (`service.sh`, `customize.sh`, `uninstall.sh` and this README) are released under the MIT License. See `LICENSE`.

Samsung's AODService APK and the stock `floating_feature.xml` (which this module edits) remain Samsung's software and are **not** covered by that license. This project is not affiliated with Samsung.

## Credits

## Made with love by **Liff** (More for Claude less for codex because it CRASHED my phone like 10 times [thats why i moved to claude btw]) <3

- **Liff**: project owner, device testing and logs.
- **Codex**: the original AODService module (`AODService_A176B_v2`) this is based on.
- **Claude** (Anthropic): debugging, module fixes and documentation. Credited as a co-author on commits.

## Disclaimer

This modifies system files and package state on a rooted device. **Use it at your own risk.** I will not be held accountable if your device bootloops, softbricks, hardbricks, or anything else happens. You decided to install this module, not me. Keep a way to disable the module (KernelSU Manager, or the rollback command above) before you flash.
