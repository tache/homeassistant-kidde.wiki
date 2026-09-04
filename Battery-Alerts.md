# Battery Alerts

As of v0.2.0, the battery-low binary sensor correctly recognizes `Good` and `Normal` as healthy battery states, not just `ok`. Previously, any `battery_state` value other than the literal string `"ok"` triggered a false low-battery alert.

If you built an automation around that binary sensor, it may stop firing for devices that were false-positiving before — that's the fix working as intended, not a regression.

## EssWFAC and `batt_volt`

Devices reporting `model: "EssWFAC"` (seen on 20SAR-W and 30CUAR-W units) always report `batt_volt: 0`. This isn't a bug — it appears this device model doesn't report a numeric voltage reading at all, only the qualitative `battery_state` field, which is what the integration uses for it. See [issue #29](https://github.com/tache/homeassistant-kidde/issues/29) for the underlying device data.
