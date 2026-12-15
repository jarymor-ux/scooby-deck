# Scooby Deck for Launcher on T-Deck Plus

Use the app binary from `pio run -e LilyGo_TDeck_companion_radio_touch` via SD Install. Keep the microSD inserted and back up the shared data partition before switching.

If the test slot identifies a Launcher layout, the firmware does not auto-format an unreadable SPIFFS volume. It uses SD storage or stops with a serial warning. Insert the card before starting. The separate internal tiles partition is optional. Shared NVS, SD files and manual factory resets remain outside the protection of this change.

The on-device firmware updater is blocked when a Launcher test slot exists, since the next OTA slot may contain another program. Use Launcher to switch or install builds.
