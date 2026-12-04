# Changelog

All notable changes to Duo Volume Link are listed here. Each version's section is also used as the notes for its GitHub release.

## v0.2.5

### Fixed

- **Linked mode lagging one step behind in some apps on the lower screen.** In apps that play audio through a low-latency path, such as the watermelonDS emulator, a volume key press in Linked mode did nothing the first time, and each later press applied the previous press instead (so pressing down could make it louder). Linked mode now saves the lower-screen volume first and changes the primary volume only after that, so the firmware picks up the new level straight away. Apps like Chrome and YouTube were not affected. This applies to both the Lite and Standard editions.

### Known limitation

- With **Follow primary automatically** turned on, a primary volume change made by Android or another app is still followed by the lower screen afterwards, so those apps can lag one step in that case. Changes made with the hardware volume keys are not affected.

Thanks to the Reddit user who reported the issue and tested the fix.

## v0.2.4

- Adapted for the Retroid Pocket Duo on Android 15 and 16, with Lite confirmed working on Android 16.
