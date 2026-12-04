# About LocAlarm

LocAlarm is an Android utility designed for commuters, travelers, and anyone who wants dependable proximity-based reminders without constantly checking a map.

## Core Features

- **Interactive Map Picker & Search**: Search destinations or long-press/drag the pin directly on Google Maps to set exact coordinates.
- **Flexible Alert Radius**: Pick quick presets (`250 m`, `500 m`, `1 km`, `2 km`, `5 km`) or fine-tune a custom radius (`100 m` – `10 km` in the map picker; `100 m` – `5 km` in alarm settings).
- **Arrival & Departure Triggers**: Alert **On Arrival** when entering a boundary or **On Departure** when leaving it, with optional **Auto-Rearm (Recurring)** mode.
- **Full-Screen Ringing & Quick Actions**: Rings with custom alarm sound and vibration (`AlarmRingingService` + lock-screen `AlarmRingingActivity`), with Dismiss, Snooze (5 min), and Complete controls.
- **Live Distance & Overview Map**: View real-time distance to active alarms in list view or inspect all active and paused geofences on the overview map.
- **Themes & Tactile Polish**: Choose between `System`, `Light`, `Dark`, `Deep Ocean Blue`, and `Deep Forest Green`, paired with curated typography and semantic haptics.

## Required Permissions

- **Fine & Coarse Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`)**: Pinpoint your destination and detect proximity accurately.
- **Background Location (`ACCESS_BACKGROUND_LOCATION`)**: Monitor active geofences even when the screen is off or you are using other apps.
- **Notifications (`POST_NOTIFICATIONS`) & Full-Screen Intent (`USE_FULL_SCREEN_INTENT`)**: Display arrival alerts and lock-screen wake-up alarms reliably.
- **Boot Completed (`RECEIVE_BOOT_COMPLETED`)**: Re-register active geofences automatically after your device restarts.

## Radius & Battery Tips

- **Recommended Radius**: Use `1000 m – 5000 m` for fast trains or highway travel, and `250 m – 500 m` for walking or city buses.
- **Battery Optimization**: Set LocAlarm to **Unrestricted** battery usage on devices with aggressive background killers (such as Samsung, Xiaomi, OnePlus, or Huawei) so geofence triggers arrive on time.

## Related Documents

- [Home](index.md)
- [Privacy Policy](privacy-policy.md)
- [Terms of Service](terms.md)

Questions or suggestions? Reach us at **lovelytingy+localarm@gmail.com**.
