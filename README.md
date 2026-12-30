# pulse Visual 1.0

Fabric client project for Minecraft 1.21.11 / Java 21.

- Right Shift opens the blue GUI.
- Branding: `by: cattemahedragrief` and `d1.volte.cloud:25597`.
- Local settings are saved to `.minecraft/pulse-visual/config.json`.
- The mod creates `.minecraft/pulse-visual/profiles/` and `.minecraft/pulse-visual/cosmetics/`.
- The GUI contains the requested category and module names.

Build with Gradle: `gradle build`. The JAR will be in `build/libs/`.

**Status:** this ZIP is a starter implementation: the menu, category navigation, toggles, and local JSON persistence are implemented. The listed module entries are currently UI toggles, not all finished in-game effects/automations. Online friends, cloud configs, and music player are excluded as requested. No combat automation or anti-cheat bypass is included.
