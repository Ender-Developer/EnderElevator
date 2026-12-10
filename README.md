# EnderElevator

![Version](https://img.shields.io/badge/Version-1.1.7-blue) ![Hytale](https://img.shields.io/badge/Hytale-0.9.0--pre.1-orange)

**EnderElevator** is a Hytale mod that introduces a dynamic elevator system, allowing for practical and fluid vertical transportation between floors.

Version 1.1.7 targets Hytale Update 9 pre-release (`0.9.0-pre.1`). The plugin and
asset pack loaded in a fresh test world. Player tests for upward travel,
downward travel, and blocked destinations are pending.

## 🚀 Features

* **Seamless Vertical Travel:** Teleport instantly between floors, or enable short smooth vertical travel in config.
* **Simple Controls:**
    * **Jump (Space):** Teleport to the next elevator block directly **above** you.
    * **Crouch (Ctrl):** Teleport to the next elevator block directly **below** you.
* **Safety Mechanics:** The system checks if there is sufficient space (2 blocks high) at the destination before teleporting the player, preventing suffocation or getting stuck.
* **Distance:** As long as the blocks are aligned on the same X and Z coordinates, the distance between floors does not matter.
* **Look Preservation:** Teleports preserve the player's pitch and yaw, so looking up or down before activation does not reset the camera.
* **Sound Feedback:** Optional teleport sound using Hytale's `SFX_Portal_Neutral_Teleport_Local` event.

## ⚙️ Configuration

`config.json` is managed through Hytale's config system:

```json
{
  "MaxSearchDistance": 320,
  "CooldownMs": 500,
  "EnableSound": false,
  "EnableSmoothMovement": false,
  "SmoothingDurationMs": 320
}
```

`SmoothingDurationMs` is clamped between `180` and `650` milliseconds to keep travel responsive.

## 🛠️ Crafting

All Ender Elevator variants are crafted using the **Furniture Bench** (Textiles category).

### Base Elevator
**Recipe:**
* **8x** White Wool
* **1x** Life Essence

### Colored Variations
To create a specific color, combine **1x Ender Elevator** with the corresponding item:

* **Yellow:** Ender Elevator + Petals Yellow
* **Purple:** Ender Elevator + Petals Purple
* **Red:** Ender Elevator + Petals Red
* **Orange:** Ender Elevator + Petals Yellow + Petals Red
* **Cyan:** Ender Elevator + Petals Cyan
* **Violet:** Ender Elevator + Petals Purple + Petals Blue
* **Brown:** Ender Elevator + Petals Red + Petals Green
* **Pink:** Ender Elevator + Petals Pink
* **Green:** Ender Elevator + Petals Green
* **Black:** Ender Elevator + Petals Red + Petals Blue + Petals Yellow
* **Blue:** Ender Elevator + Petals Blue

## 📦 Installation

1.  Download the latest release of `EnderElevator`.
2.  Place the mod files into your Hytale server's `mods` folder

## 🧰 Development

For Hytale Update 9 pre-release, use JDK 27 and select the pre-release channel in
the launcher. Run `./gradlew printHytaleInstall` to verify the selected server
JAR before running `./gradlew clean build`. The launcher's `patchline.json`
takes precedence over `-Ppatchline`. The mod still emits Java 25 bytecode.

Upward searches stop at Y=318 and downward searches stop at Y=1, subject to
`MaxSearchDistance`. Place both floors between those elevations with two blocks
of air above each landing. The limits stay fixed in cubic worlds.

To refresh browsable Hytale server sources from the installed game, run:

```powershell
./gradlew refreshHytaleSources
```

The task reads the installed patchline from Hytale's `patchline.json`, decompiles the local `HytaleServer.jar` with `tools/vineflower.jar`, and writes sources to:

```text
.generated/hytale-server-sources
```

The generated folder is ignored by Git. In IntelliJ, mark or open `.generated/hytale-server-sources` as a source root when you want full-text navigation through the decompiled Hytale server code.

## 🤝 Contributing

We welcome contributions! Please feel free to verify the `manifest.json` for dependency details.

### Authors
* **Nykoo** - [GitHub](https://github.com/Nxkoo)
* **MrJoao** - [GitHub](https://github.com/joaoalberis)

[Download at Curseforge](https://www.curseforge.com/hytale/mods/enderelevator)

---
