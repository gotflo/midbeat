# Midbeat

[![version](https://img.shields.io/github/v/release/gotflo/midbeat?label=version&color=blue)](https://github.com/gotflo/midbeat/releases/latest)

An Android app that reads a Polar H10 strap, a Polar Verity Sense armband, or both: heart rate, heart rate variability (HRV), electrocardiogram (ECG), optical signal and motion. No account, no watch and no Internet connection. The name says what it measures: what happens between one beat and the next.

[Français](README.md)

![Four screens of the app: home, session, signal quality, acquisition for research](docs/images/affiches/affiche_en.webp)

- [See the Midbeat page](https://gotflo.github.io/midbeat/en/), with the tutorial and a video
- [Download the latest release](https://github.com/gotflo/midbeat/releases/latest)

This repository holds the Web page and the releases. The source code of the app is not here.

## Contents
1. Install
2. What the app does
3. Check the file
4. Known limits
5. Report a problem
6. Rights and trademarks

## 1. Install

You need a 64-bit phone (almost all since 2017) with Android 8 or later. A strap or an armband adds heart rate.

1. On the phone, open the [latest release](https://github.com/gotflo/midbeat/releases/latest) and download the `.apk` file.
2. Open it. Android asks you to let the browser install an app: this is normal outside Google Play.
3. Put the strap on with wet electrodes, or turn the armband on, then tap "Add a sensor" in the Sensors tab.

A new version installs over the old one, without losing data. The app has no Internet access, so it cannot tell you about an update. To hear about it, choose Watch, Custom, then Releases on the repository page.

The iPhone version is not offered: it has never been tested on a phone.

## 2. What the app does

![Interval phases, time in zones and analysis of a session](docs/images/affiches/entrainement_en.webp)

| Part | Content |
|---|---|
| Session | Heart rate from each connected sensor, zones, target, laps, distance, voice, vibrations |
| Analysis | Curve of each sensor, zones, route, pace, signal quality, comparison with an earlier session |
| Dashboard | Intensity of each minute, HRV every 2 minutes, accumulated load |
| Lab | Resting HRV measurement, paced breathing, agreement of the two sensors, signal acquisition |
| Widget | HRV of the day, last session, weekly total, next session |
| Your data | Everything stays on the phone. TCX, GPX and CSV import, TCX and CSV export, backup, full erase |

## 3. Check the file

The SHA-256 of `midbeat-1.0.2.apk`:

```
115bdbd77f9bfc8037aa103b9a1d9fafd2dcc58f1c1cb3849e23469d686d8613
```

On Windows, `Get-FileHash midbeat-1.0.2.apk` must give the same string, in capitals. On Linux, `sha256sum midbeat-1.0.2.apk`.

## 4. Known limits
- This is not a medical device.
- Tested on a single phone (Pixel 4 XL, Android 13).
- No map background: the route is a line, without streets or terrain.
- Elevation gain comes from GPS. It is an order of magnitude.
- Agreement: the armband delay is measured once per session and assumed constant, 7 to 11 s in our tests. The thresholds that accept or reject it are our choice. Live and in the replay, the curves stay as received.
- Signal acquisition: the exact offset between the two sensor clocks has not been measured. Their drift, 0.5 to 2.2 ms per minute in our trials, is not corrected. Heart rate and RR intervals are dated when received: in two real trials, 2.2 and 2.6 s after the beat read from the ECG (medians). For the most accurate time of a beat, use `battements_ecg.csv`.
- The H7 and H9 straps and the OH1 armband are recognised, but have never been tried. According to the manufacturer, the H9 sends neither ECG nor acceleration: the app does not offer them with it, nor with the H7.
- Estimated respiratory rate has not been validated with the H10. In one real recording, lying down, it differs by 0.4 per minute on average from chest movement, over only 5 windows and a single person.
- The app draws no conclusion about stress, emotion or drowsiness. We tried: a rule fixed in advance on three public datasets, then judged on a fourth (Stress-Predict, 34 people), tells the task from rest at 0.61, where chance gives 0.50. We required 0.70.
- Rises without motion were tested on a public dataset and by automated tests. In a real session with our sensors, stillness and rest are recognised, but no rise has reached 10 bpm yet.
- The app predicts neither marathon time, nor illness, nor recovery: published methods do not hold with these sensors, or have not been reproduced.
- CSV import: date, time and HR are required. A date that reads two ways, such as 03/04/2026, is refused. Tried on our own exports and on made-up files, not on a real export from another app.
- Acquisitions are not part of the backup: export them.
- Standalone mode: retrieving and erasing a session stored on the strap was checked on the real sensor. With its battery at 10%, the strap refused to start another one; the cause is still to be confirmed with a new battery.
- The iPhone version has never run on a phone. Notification buttons, reminders and the widget are Android only.

## 5. Report a problem

Open an [issue](https://github.com/gotflo/midbeat/issues/new), without your measurements: issues are public. For a vulnerability, read the [Security](SECURITY.md#security) page first.

## 6. Rights and trademarks

A personal project by gotflo, under the [PolyForm Noncommercial 1.0.0](LICENSE.md) licence. You may use and share the app for noncommercial purposes: for yourself, for research, for teaching. For commercial use, please ask first by opening an [issue](https://github.com/gotflo/midbeat/issues/new).

The items below keep their own licence.

The Poppins font is under the OFL licence (`docs/polices/OFL.txt`). RR interval screening and one of the two beat detectors are adapted from NeuroKit2, under the MIT licence (`licences/NeuroKit2.txt`). The link with the sensors uses the Polar BLE SDK, under its own licence (`licences/PolarBleSdk.txt`).

Not affiliated with Polar Electro. Polar, H10 and Verity Sense are trademarks of Polar Electro Oy, named here to say what the app works with.
