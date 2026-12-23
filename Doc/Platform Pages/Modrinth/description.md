<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server_&_Client-success?style=for-the-badge" alt="Server & Client">
  <img src="https://img.shields.io/badge/Language-Java_17_to_25-orange?style=for-the-badge&logo=java" alt="Java 17 to 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-1.20.1_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.3">
</p>

# Creative Fly Speed

> **"Server-authoritative permille controls for Creative and Spectator flight speeds."**

Vanilla Creative flight speed is fixed (`0.05 blocks/tick`), which can feel slow across large terrain surveys yet floaty when detailing tight interiors.

**Creative Fly Speed** provides independent **Creative** and **Spectator** speed multipliers expressed in permille (`1000 = 1.0x`), configurable via `/cfs` commands, GameRules, or an optional ModMenu + YACL client screen.

Part of the **Vanilla Outsider Collection** — mods designed to refine vanilla gameplay mechanics.

> [!IMPORTANT]
> **1 Jar 1 Version Policy & Architecture:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (`1.20.1`, `1.21.1`, `1.21.11`, `26.1.2`, `26.2`, `26.3`). Download the build matching your Minecraft installation.
> - **Required Dependencies:** Requires **[Fabric API](https://modrinth.com/mod/fabric-api)** and **[Dasik Library](https://modrinth.com/mod/dasik-library)** (`>=1.4.0` on `1.20.1`–`1.21.11`, `>=1.9.0` on `26.1.2`–`26.3`).
> - **Server-Authoritative:** Install on your server and vanilla clients can fly at calibrated speeds without any client mod required.

---

## Features

### Granular Permille Speed Calibration
- **Permille Scale (`1000 = 1.0x`):** Scales vanilla flight (`0.05 blocks/tick`) linearly using primitive arithmetic, where `200` gives `0.2x` fine-building speed and `2500` gives `2.5x` rapid travel.
- **Dirty-Check Ability Sync:** Only dispatches `onUpdateAbilities()` when the computed speed differs from the player's current speed (`> 1e-6f`).

### Independent Creative, Spectator & Survival Isolation
- **Separate GameRules:** Tunes Creative building and Spectator camera movement independently without mixing speeds.
- **Survival Reset:** Automatically resets flight speed back to vanilla `0.05f` when switching into Survival or Adventure mode.

### Brigadier Command Suite & Optional YACL GUI
- **Commands:** `/cfs` (`/creativeflyspeed`) provides read-only inspection (`help`, `status`, `get`) for all players and OP Level `2` controls (`set`, `reset`).
- **Optional Client GUI (`1.21.1`–`26.3`):** When **[ModMenu](https://modrinth.com/mod/modmenu)** and **[YetAnotherConfigLib (YACL v3)](https://modrinth.com/mod/yacl)** are installed, exposes `100–20000` permille sliders (`step 100`) synced to live singleplayer GameRules and written to `config/creative_fly_speed.json`. *(Note: `1.20.1` is published at `1.1.0+1.20.1` prior to GUI integration; in worlds with active rules, live `/gamerule` / `/cfs` commands remain authoritative.)*

---

## Feature Comparison Matrix

| Capability | Vanilla Minecraft | Creative Fly Speed |
| :--- | :--- | :--- |
| **Flight Calibration** | Fixed `0.05 blocks/tick` | Permille multiplier (`1000 = 1.0x`) |
| **Micro-Building Slowdown** | Not supported | Supported (e.g. `200 = 0.2x`) |
| **Spectator Independence** | Shared speed | Separate `spectator_fly_speed` GameRule |
| **In-Game Commands** | `/gamerule` only | Dedicated `/cfs` (`1–100000`) |
| **Client Config GUI** | None | Optional ModMenu + YACL sliders (`100–20000` on `1.21.1+`) |
| **Server Compatibility** | Standard | Server-authoritative; vanilla clients can join |

---

## In-Game Commands (`/cfs`, `/creativeflyspeed`)

| Command | Permission | Description |
| :--- | :---: | :--- |
| `/cfs help` | All Players | Displays available commands and syntax. |
| `/cfs status` | All Players | Displays active Creative and Spectator speeds. |
| `/cfs get creative` | All Players | Shows the Creative flight permille multiplier. |
| `/cfs get spectator` | All Players | Shows the Spectator flight permille multiplier. |
| `/cfs set creative <permille>` | OP (Level 2) | Sets Creative speed (`1` to `100000`; `1000 = 1.0x`). |
| `/cfs set spectator <permille>` | OP (Level 2) | Sets Spectator speed (`1` to `100000`; `1000 = 1.0x`). |
| `/cfs reset` | OP (Level 2) | Resets both speeds back to `1000`. |

Example commands:

```text
/cfs set creative 2500
/cfs set spectator 5000
/cfs reset
```

---

## Native GameRules (`1–100000`)

> [!IMPORTANT]
> **Config vs. In-Game GameRules:** Creative Fly Speed reads speed settings live from per-world GameRules (`Edit Game Rules`, `/gamerule`, or `/cfs set`). In singleplayer, adjusting YACL sliders syncs live GameRules and writes `config/creative_fly_speed.json`.

| GameRule Key | Default | Meaning | Permitted Range |
| :--- | :---: | :--- | :---: |
| `vo_creative_fly_speed:creative_fly_speed` | `1000` | `1000 = 1.0x` (`0.05 blocks/tick`) | `1 – 100000` |
| `vo_creative_fly_speed:spectator_fly_speed` | `1000` | `1000 = 1.0x` (`0.05 blocks/tick`) | `1 – 100000` |

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Role | Author / Link |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Vanilla Outsider Collection |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/vanilla-outsider-creative-fly-speed/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Vanilla Outsider Collection</em><br>
  <em>Last updated: December 9, 2026</em><br>
  <em>Description last updated: December 9, 2026</em>
</p>
