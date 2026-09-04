# Device Removal

Starting in v0.2.0, you can remove a Kidde device from Home Assistant's device page.

- **If Kidde no longer reports the device** (removed from the Kidde app, replaced, etc.) — removal is allowed.
- **If Kidde still actively reports the device** — removal is refused, with "Failed to remove device entry, rejected by integration." This is intentional: a still-active device would just get recreated automatically on the next refresh anyway.

## Known cosmetic issue (not a bug in this integration)

After a successful removal, Home Assistant may show a "Device / service not found" error toast. This is a known, generic Home Assistant frontend bug — it happens because the UI redirects you back to the page of the device you just deleted. The same thing happens with other integrations (e.g. MQTT). The deletion itself completes successfully despite the error message.
