# Stats (offline fork)

macOS system monitor in your menu bar

This is an independent offline fork of [exelban/stats](https://github.com/exelban/stats). All cloud features were removed: no telemetry, no analytics, no account system, no auto-updates, no external "phone-home" requests. The app does not contact the original developer's servers at all.

## Installation

### Manual
Download the latest build from the [Releases](../../releases) page (`Stats-macOS-unsigned.dmg` — open it and drag `Stats.app` to Applications, or the plain `Stats-macOS-unsigned.zip`). Newest builds are also available as [Actions artifacts](../../actions) of the `build` workflow on any commit.

> Note: the app is not notarized by the original developer, so macOS Gatekeeper may ask for confirmation on first launch (right-click → Open, or `xattr -dr com.apple.quarantine /Applications/Stats.app`).

### Uninstall
Run the uninstall script bundled with the app (requires administrator privileges to remove the SMC helper):
```bash
sh /Applications/Stats.app/Contents/Resources/Scripts/uninstall.sh
```

## Requirements
Stats is supported on macOS 12 (Monterey) and newer.
Beta versions of macOS are not supported - only stable releases.

## Features
Stats is an application that allows you to monitor your macOS system.

 - CPU utilization
 - GPU utilization
 - Memory usage
 - Disk utilization
 - Network usage
 - Battery level
 - Fan's control (not maintained)
 - Sensors information (Temperature/Voltage/Power)
 - Bluetooth devices
 - Multiple time zone clock

## FAQs

### How do you change the order of the menu bar icons?
macOS decides the order of the menu bar items not `Stats` - it may change after the first reboot after installing Stats.

To change the order of any menu bar icon - macOS Mojave (version 10.14) and up.

1. Hold down ⌘ (command key).
2. Drag the icon to the desired position on the menu bar.
3. Release ⌘ (command key)

### Stats icons do not appear in the menu bar
macOS 26 introduced a new privacy control under System Settings → Menu Bar. Apps must be explicitly allowed there to display menu bar items. If Stats is running with at least one module active and one widget enabled, but none of its icons show up in the menu bar, this is almost certainly the cause.

**Solution:** open **System Settings → Menu Bar** and toggle **Stats** ON.

### Desktop widgets not showing the data
Due to a problem with high data load in the system process (`chronod`) responsible for communication between the app and widgets, communication is disabled by default on the Stats side. To enable it, the `macOS widgets` option must be enabled in the Stats settings.

**Solution:** open **Stats Settings** and toggle **macOS widgets** ON.

### Wi-Fi network name shows Unknown
macOS requires Location Services permission to read the Wi-Fi network name. If access for Stats is disabled, the network name may show as `Unknown` without a permission popup.

**Solution:** open **System Settings → Privacy & Security → Location Services**, make sure Location Services is enabled, and toggle **Stats** ON. Then quit and reopen Stats.

### How to reduce energy impact or CPU usage of Stats?
Stats tries to be efficient as it's possible. But reading some data periodically is not a cheap task. Each module has its own "price". So, if you want to reduce energy impact from the Stats you need to disable some Stats modules. The most inefficient modules are Sensors and Bluetooth. Disabling these modules could reduce CPU usage and power efficiency by up to 50% in some cases.

### Fan control
Fan control is in legacy mode. It does not receive any updates or fixes. It's not dropped from the app just because in the old Macs it works pretty acceptable.

### Sensors show incorrect CPU/GPU core count
CPU/GPU sensors are simply thermal zones (sensors) on the CPU/GPU. They have no relation to the number of cores or specific cores.
For example, a CPU is typically divided into two clusters: efficiency and performance. Each cluster contains multiple temperature sensors, and Stats simply displays these sensors. However, "CPU Efficient Core 1" does not represent the temperature of a single efficient core—it only indicates one of the temperature sensors within the efficiency core cluster.
Additionally, with each new SoC, Apple changes the sensor keys. As a result, it takes time to determine which SMC values correspond to the appropriate sensors.

### External API
This fork does not collect any telemetry or analytics and makes no external requests to the original developer's servers. Update checks, cloud monitoring, remote control and public-IP lookups were all removed.

The only network activity is the optional connectivity check in the Network module (ping/HTTP to a host you configure yourself, default: `1.1.1.1` / `https://captive.apple.com`). It can be disabled in the Network module settings.

## Updates
This fork does not auto-update. Updates are manual: download a new build from the [Releases](../../releases) page or Actions artifacts, or pull the latest changes and build it yourself.

### Making a release

Push a version tag and CI builds the app, packages a DMG + ZIP and publishes a GitHub Release automatically:

```bash
git tag v3.1.7-offline.1
git push --tags
```

## Notes
- This fork keeps the original bundle identifier (`eu.exelban.Stats.*`). Do not install it side by side with the original Stats app — they share UserDefaults domain, Keychain services and the SMC helper label.
- The build is unsigned (no Developer ID / notarization), so the SMC privileged helper (fan control) cannot pass its code-signing anchor check and fan control will not work on this build. All other modules work normally.

## Supported languages
- English
- Polski
- Українська
- Русский
- 中文 (简体)
- Türkçe
- 한국어
- German
- 中文 (繁體)
- Spanish
- Vietnamese
- French
- Italian
- Portuguese (Brazil)
- Norwegian Bokmål
- 日本語
- Portuguese (Portugal)
- Czech
- Magyar
- Bulgarian
- Romanian
- Dutch
- Hrvatski
- Danish
- Catalan
- Indonesian
- Hebrew
- Slovenian
- Greek
- Persian
- Slovenský
- Thai
- Estonian
- Hindi
- Finnish
- Bengali
- Tamil
- Belarusian

You can help by adding a new language or improving the existing translation.

## License
[MIT License](LICENSE)

Original project: [exelban/stats](https://github.com/exelban/stats) by Serhiy Mytrovtsiy.