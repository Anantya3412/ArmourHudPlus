# ArmourHud+

Standalone Fabric client mod that renders equipped armor icons with numerical remaining durability. It does not depend on uku's Armor HUD.

## Supported targets

The build workflow produces separate jars for Minecraft 1.21, 1.21.1, 1.21.2, 1.21.3, 1.21.4, 1.21.5, 1.21.6, 1.21.7, 1.21.8, 1.21.9, 1.21.10 and 1.21.11.

## Controls

- HUD is enabled by default.
- The HUD is shown automatically while in a world.
- Values show remaining durability points. Low durability values change to orange/red.

## Build

Run the GitHub Actions workflow named **Build ArmourHud+**. It creates one artifact per Minecraft version. Each artifact contains the matching version-specific jar.

Requires Java 21, Fabric Loader and Fabric API. No other HUD mod is required.
