# Changelog

Notable changes to Pinna are documented here. Entries are grouped by type:
**Added**, **Changed**, **Fixed** and **Removed**.

## 1.12.5.3

### Fixed

- Failed connection attempts for battery-only picks no longer switch the app to *Earbuds are not connected*. Pinna remains in battery-only mode and keeps searching for a separate control connection.
- The connection banner and settings warning now distinguish available battery broadcasts from an unavailable control connection.

## 1.12.5.2

### Fixed

- Failed connections to alternate Galaxy Buds identities are now retried after a short cooldown instead of being left pending indefinitely.

## 1.12.5.1

### Fixed

- Battery-only connections are now reported as connected to widgets, so broadcast battery levels can be displayed.

## 1.12.5

### Changed

- More LE Audio services are checked when looking for earbuds connected to the iPhone.
- In *Battery only*, Pinna now tries connectable broadcasts of the same model nearby. This helps find Galaxy Buds3 FE in pairing mode, where the broadcast key may differ.

### Added

- Connectable earbud broadcasts and their services are logged to help determine whether pairing-mode earbuds can be controlled from an iPhone.

## 1.12.4

### Fixed

- *Forget earbuds* now stays disconnected instead of immediately reconnecting to earbuds already connected to the iPhone.

### Added

- *Battery only* earbuds are also checked through the iPhone's audio connection. Their available services are written to *Device → Diagnostics*.
- Pairing-mode connections are tried after an audio connection is found.

## 1.12.3

### Fixed

- Picking a different pair now clears the previous pair's battery, broadcast key, model, saved identities and battery history.
- Late replies from discarded connection attempts can no longer make Pinna use the wrong control connection.
- Connections without Samsung's data channel are closed when a better connection succeeds.

### Changed

- Earbuds picked from their broadcast no longer stay indefinitely at *Connecting…*. Pinna shows *Battery only* and continues looking for a control connection through the iPhone's audio link, other earbud identities and pairing mode.
- *Battery only* connections without Samsung's data channel continue looking for a control connection instead of becoming a dead end.

## 1.12.2

### Added

- Earbuds that only broadcast now appear in *Choose your earbuds*. Samsung's advertisement identifies the model, and earbuds connected to the iPhone can also be found through their audio and device-info services.
- *Device → Diagnostics → Log* lists devices seen by the picker and why they were included.

## 1.12.1

### Added

- Galaxy Buds3 FE (SM-R420) gesture support for blade controls, including a **Swipe** volume switch. The guided test under *Device → Diagnostics* now checks swipe.

## 1.12.0

### Added

- Russian translation for the app, widgets, Shortcuts and Bluetooth prompt, contributed from the [Pinna-Buds-FE](https://github.com/Bilazzzz/Pinna-Buds-FE) fork.

### Fixed

- Reconnect and automatic retry now wait until iOS has dropped the previous connection, preventing a late disconnect from cancelling the new attempt.

## 1.11.0

### Added

- **Test earbuds** under *Device → Diagnostics* to test model features, mark results and submit them to GitHub. Models confirmed this way can be marked as verified.

### Changed

- Earbuds without a model number, such as Galaxy Buds Core, are now recognized by name so their settings are available.

## 1.10.3

### Fixed

- Gesture controls can be turned off again on Galaxy Buds3 Pro. Pinna now disables pinch, double pinch, triple pinch and swipe the way Samsung's *Media controls* does.

### Removed

- The temporary *Gesture test*.

## 1.10.2

### Changed

- The Galaxy Buds3 Pro *Gesture test* now sends Samsung's initial handshake, the official *Media controls* off message, the newer 12-byte layout and the pinch-and-hold setting.

## 1.10.1

### Added

- A temporary Galaxy Buds3 Pro *Gesture test* under *Device → Diagnostics* to investigate the broken *Gestures on* switch.

## 1.10.0

### Added

- Battery history charts for the left earbud, right earbud and case, covering the last 24 hours or 7 days.
- Battery time-left estimates based on recent drain, plus per-earbud drain rates and full-charge estimates.

### Changed

- Battery history is stored on the iPhone for 14 days and is cleared by *Clear history* or *Forget earbuds*.

## 1.9.4

### Fixed

- Fixed layouts extending beyond iPhone screen edges after the background glow change in 1.9.3.

## 1.9.3

### Changed

- Nearby Bluetooth devices are tracked only while the device picker is open, reducing unnecessary screen updates.
- The animated background glow uses gradients instead of a large blur.
- On iOS 16, cards use a solid style without shadows to improve scrolling performance.

## 1.9.2

### Fixed

- Fixed lag on older iPhones by keeping the animated background and status dot still on iOS 16 and when Reduce Motion is enabled.

## 1.9.1

### Fixed

- Bluetooth advertisements no longer redraw the entire app for every packet; only meaningful changes update the screen.

## 1.9.0

### Added

- Battery Live Activity on the Lock Screen and Dynamic Island (iOS 16.2+), with left, right and case levels.
- Optional low-battery notifications when either earbud reaches 15% or less.
- Battery widgets show how long ago the battery last changed.
- *Diagnostics → Report on GitHub* opens an issue with the diagnostics log filled in for review.

## 1.8.3

### Fixed

- Case battery now uses the most recently changed value, so a fresh case reading is not overwritten by an older value reported by an earbud.

## 1.8.2

### Fixed

- Battery levels no longer get stuck when earbuds fail to report changes. Pinna rereads battery on launch and periodically while open, and widgets follow the refreshed values.

## 1.8.1

### Fixed

- The small round Lock Screen battery widget now shows both earbuds instead of only the lower one.

### Changed

- Left/right labels in widgets now follow the phone's language.

## 1.8.0

### Added

- Editable Home screen cards: reorder, hide or add cards, including an Equalizer card with one-tap presets. **Reset** restores the default layout.

## 1.7.2

### Fixed

- The app now listens for the left earbud's occasional LE Audio announcement in the background and can learn and connect to it. (1.7.1 was published without this fix.)

## 1.7.0

### Added

- Support for connecting with only the left earbud. Pinna recognizes and remembers its separate Bluetooth LE identity and waits for either earbud to connect.

## 1.6.1

### Fixed

- Single-earbud connections are no longer cancelled and restarted every 30 seconds; attempts now run for up to 150 seconds before renewal.

### Added

- Pinna remembers each earbud identity that connects and waits for all known identities.
- Diagnostics logs include a short device ID for each connection and disconnection.

## 1.6.0

### Added

- Home Screen and Lock Screen widgets for battery, noise control and combined battery/noise control.
- iOS 18 Control Center controls for noise cancelling, Ambient, Off and Adaptive.
- Widgets and controls are optional and can be added individually.

### Changed

- The widget extension uses one additional App ID when sideloading with a free Apple ID.

## 1.5.0

### Added

- **Toggle noise cancelling** and **Set noise control** actions for Control Center, Action button, Siri and Shortcuts.
- *More features* explains how to add and use these actions.

## 1.4.0

### Changed

- Pinna keeps the Bluetooth link active in the background using state restoration, so controls are ready sooner after opening the app.

## 1.3.0

### Added

- Custom equalizer with nine adjustable bands (63 Hz–16 kHz, −10 to +10) and a reset button. Available on Galaxy Buds3, Buds3 Pro, Buds3 FE, Buds4 and Buds4 Pro.

## 1.2.0

### Added

- Separate pinch-and-hold noise-mode choices for each earbud, with at least two modes kept selected.

## 1.1.0

### Added

- Support for iOS 16, including compatible animations and the frosted-material design.

## 1.0.3

### Fixed

- Fixed connections being dropped after they succeeded. Pinna no longer cancels an active link or retries on every broadcast, and renews only attempts stuck for 30 seconds.

## 1.0.2

### Fixed

- Fixed connections failing in 1.0.1 because the iOS auto-reconnect option was rejected by Galaxy Buds Pro. Failed attempts now wait three seconds before retrying.

## 1.0.1

### Added

- Reconnection after Bluetooth is toggled or the case is reopened, including when iOS restores the link automatically.
- A pairing-mode suggestion when earbuds cannot connect.

## 1.0.0

### Added

- First release: control Samsung Galaxy Buds from iPhone over Bluetooth LE, including noise control, equalizer, balance, gestures, voice detect and Find My Earbuds.
- Live battery for both earbuds and the case, plus live volume controls.
- Automatic connection and a device picker that supports renamed earbuds.
- Profiles for 13 Galaxy Buds models; verified on Galaxy Buds3 Pro, with other models experimental.
- Liquid Glass interface on iOS 26 with a material fallback on iOS 17–18.
- 11 languages.
