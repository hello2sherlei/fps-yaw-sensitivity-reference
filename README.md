# FPS Mouse Sensitivity Yaw Reference (`m_yaw`, `cm/360°`, `eDPI` & FOV Formulas)

An open, verified reference table of horizontal yaw constants (`deg/count`), physical `cm/360°` equations, `eDPI` benchmarks, and Field of View (`FOV`) projection formulas across 26 competitive FPS games.

Built as a public engineering companion to **[SensBridge](https://sensbridge.online/)** — a free, zero-paywall, client-side FPS sensitivity converter and mouse hardware analyzer.

---

## Core Mathematical Formulas

### 1. Physical Turn Distance (`cm/360°` & `in/360°`)
Every FPS engine rotates the camera by $\text{yaw}$ degrees per mouse count multiplied by the in-game sensitivity scalar:

```text
degrees_per_count = in_game_sens * game_yaw
counts_per_360    = 360 / (in_game_sens * game_yaw)
in_per_360        = counts_per_360 / mouse_dpi
cm_per_360        = in_per_360 * 2.54 = (360 * 2.54) / (mouse_dpi * in_game_sens * game_yaw)
```

### 2. Cross-Game Sensitivity Conversion
To keep your exact physical `cm/360°` identical between **Game A** and **Game B** (even when changing mouse DPI):

```text
sens_B = sens_A * (yaw_A / yaw_B) * (dpi_A / dpi_B)
```

### 3. Effective DPI (`eDPI`)
```text
eDPI = mouse_dpi * in_game_sens
```
> **Note:** `eDPI` is only comparable **within the same yaw family** (e.g., CS2 `0.022` vs Apex `0.022`). Always use `cm/360°` when comparing across different engines (e.g., Valorant `0.07` vs Overwatch 2 `0.0066`).

### 4. Real Sensor CPI / DPI Deviation Correction
Mouse sensors frequently deviate 2%–8% from their nominal DPI setting. Measure actual physical travel $d_{\text{cm}}$ against raw cursor counts $N_{\text{counts}}$:

```text
true_dpi       = N_counts / (d_cm / 2.54)
effective_sens = target_sens * (nominal_dpi / true_dpi)
```

### 5. Horizontal / Vertical / 4:3 FOV Projection (`16:9` aspect ratio)
```text
vFOV          = 2 * atan(tan(hFOV_16_9 / 2) * (9 / 16))
hFOV_16_9     = 2 * atan(tan(vFOV / 2) * (16 / 9))
hFOV_16_9_43  = 2 * atan(tan(hFOV_4_3 / 2) * (16 / 9) / (4 / 3))
```

---

## Verified 26-Game Yaw Table (`deg/count`)

| Game | Engine | Yaw (`deg/count`) | FOV System | Typical Pro `cm/360°` | Interactive Converter |
|---|---|---:|---|---|---|
| **WARDOGS** | Unreal Engine | `0.022` | 16:9 Horizontal | 26–45 cm | [WARDOGS Converter](https://sensbridge.online/wardogs-sensitivity-converter/) |
| **Valorant** | Unreal Engine | `0.07` | 103° Fixed 16:9 | 35–55 cm | [Valorant Converter](https://sensbridge.online/valorant-sensitivity-converter/) |
| **Counter-Strike 2 (CS2)** | Source 2 | `0.022` | 90° 4:3 Base (106.26° 16:9) | 38–60 cm | [CS2 Converter](https://sensbridge.online/cs2-sensitivity-converter/) |
| **Battlefield 6** | Frostbite | `0.00222` | Vertical vFOV (55–105°) | 28–45 cm | [Battlefield 6 Converter](https://sensbridge.online/battlefield-6-sensitivity-converter/) |
| **Marvel Rivals** | Unreal 5 | `0.0175` | Third-Person Horizontal | 28–40 cm | [Marvel Rivals Converter](https://sensbridge.online/marvel-rivals-sensitivity-converter/) |
| **ARC Raiders** | Unreal 5 | `0.022` | Third-Person Shoulder FOV | 30–46 cm | [ARC Raiders Converter](https://sensbridge.online/arc-raiders-sensitivity-converter/) |
| **Deadlock** | Source 2 | `0.022` | Third-Person Vertical Arena | 28–42 cm | [Deadlock Converter](https://sensbridge.online/deadlock-sensitivity-converter/) |
| **Apex Legends** | Source Mod | `0.022` | 4:3 Base (110 = 123.3° 16:9) | 28–44 cm | [Apex Legends Converter](https://sensbridge.online/apex-legends-sensitivity-converter/) |
| **Overwatch 2** | Proprietary | `0.0066` | 103° 16:9 Horizontal | 26–44 cm | [Overwatch 2 Converter](https://sensbridge.online/overwatch-2-sensitivity-converter/) |
| **Fortnite (%)** | Unreal 5 | `0.005555` | 80° Fixed 16:9 | 22–38 cm | [Fortnite Converter](https://sensbridge.online/fortnite-sensitivity-converter/) |
| **Call of Duty: Warzone / BO6** | IW Engine | `0.0066` | 16:9 Horizontal (Up to 120°) | 26–42 cm | [Warzone Converter](https://sensbridge.online/warzone-sensitivity-converter/) |
| **Rainbow Six Siege** | Anvil | `0.005729578` | Vertical vFOV (60–90°) | 35–55 cm | [R6 Siege Converter](https://sensbridge.online/rainbow-six-siege-sensitivity-converter/) |
| **PUBG: Battlegrounds** | Unreal 4 | `0.002222` | FPP 16:9 Horizontal (80–103°) | 32–50 cm | [PUBG Converter](https://sensbridge.online/pubg-sensitivity-converter/) |
| **Rust** | Unity | `0.1125` | Vertical vFOV (70–90°) | 30–48 cm | [Rust Converter](https://sensbridge.online/rust-sensitivity-converter/) |
| **Escape from Tarkov** | Unity | `0.125` | Vertical vFOV (50–75°) | 34–52 cm | [Tarkov Converter](https://sensbridge.online/escape-from-tarkov-sensitivity-converter/) |
| **The Finals** | Unreal 5 | `0.001` | Vertical vFOV (71–100°) | 24–42 cm | [The Finals Converter](https://sensbridge.online/the-finals-sensitivity-converter/) |
| **Delta Force** | Unreal 5 | `0.022` | 16:9 Horizontal (Up to 120°) | 30–46 cm | [Delta Force Converter](https://sensbridge.online/delta-force-sensitivity-converter/) |
| **FragPunk** | Unreal 5 | `0.07` | 16:9 Horizontal | 34–52 cm | [FragPunk Converter](https://sensbridge.online/fragpunk-sensitivity-converter/) |
| **Splitgate 2** | Unreal 5 | `0.007` | 16:9 Horizontal | 25–40 cm | [Splitgate 2 Converter](https://sensbridge.online/splitgate-2-sensitivity-converter/) |
| **Destiny 2** | Tiger Engine | `0.0066` | 16:9 Horizontal (85–105°) | 28–44 cm | [Destiny 2 Converter](https://sensbridge.online/destiny-2-sensitivity-converter/) |
| **Halo Infinite** | Slipspace | `0.022` | 16:9 Horizontal (78–120°) | 28–42 cm | [Halo Infinite Converter](https://sensbridge.online/halo-infinite-sensitivity-converter/) |
| **Quake Champions / Live** | id Tech / Saber | `0.022` | 4:3 Base Horizontal | 22–38 cm | [Quake Converter](https://sensbridge.online/quake-sensitivity-converter/) |
| **Team Fortress 2** | Source | `0.022` | 4:3 Base (75–90°) | 24–42 cm | [TF2 Converter](https://sensbridge.online/tf2-sensitivity-converter/) |
| **Aimlabs (Valorant Profile)** | Unity | `0.07` | Matches Active Game Profile | 28–52 cm | [Aimlabs Converter](https://sensbridge.online/aimlabs-sensitivity-converter/) |
| **KovaaK's (Quake/Source)** | Unreal 4 | `0.022` | Configurable (Quake/Source) | 28–52 cm | [KovaaK's Converter](https://sensbridge.online/kovaaks-sensitivity-converter/) |
| **Roblox (Camera Sens)** | Roblox Engine | `0.36` | 70° Vertical vFOV | 25–45 cm | [Roblox Converter](https://sensbridge.online/roblox-sensitivity-converter/) |

---

## Companion Browser Tools (100% Free, Zero Paywall)

All calculators run locally in the browser on **[SensBridge.online](https://sensbridge.online/)**:

- **[Universal Sensitivity Converter](https://sensbridge.online/)** — instant 26-game yaw & `cm/360°` matching
- **[Reverse `cm/360°` Calculator](https://sensbridge.online/cm-360-calculator/)** — enter a target `cm/360°` and get exact sensitivities for all 26 games at once
- **[Universal eDPI Calculator](https://sensbridge.online/edpi-calculator/)** — plus dedicated pro benchmarks for [Valorant](https://sensbridge.online/valorant-edpi-calculator/), [CS2](https://sensbridge.online/cs2-edpi-calculator/), [WARDOGS](https://sensbridge.online/wardogs-edpi-calculator/), [Apex Legends](https://sensbridge.online/apex-edpi-calculator/), and [Battlefield 6](https://sensbridge.online/battlefield-6-edpi-calculator/)
- **[FOV Converter (16:9 / 4:3 / vFOV)](https://sensbridge.online/fov-calculator/)** — convert horizontal, vertical, and Source 4:3 FOV values cleanly
- **[Real Mouse DPI Deviation Analyzer](https://sensbridge.online/dpi-analyzer/)** — measure actual sensor CPI with a ruler and feed it straight into conversion
- **[7-Step PSA Method Finder](https://sensbridge.online/psa-method-calculator/)** — iterative binary-search sensitivity tuning
- **[Live Mouse Polling Rate Test (125Hz–8000Hz)](https://sensbridge.online/mouse-polling-rate-test/)** — test real USB report rate via `PointerEvent.getCoalescedEvents()`

## Technical Guides

- [What Is Yaw (`m_yaw`) in Mouse Sensitivity?](https://sensbridge.online/guides/what-is-yaw-in-mouse-sensitivity/)
- [How to Convert Sensitivity When Changing DPI (800 vs 1600 DPI)](https://sensbridge.online/guides/how-to-convert-sensitivity-when-changing-dpi/)
- [Best `cm/360°` and `eDPI` Pro Benchmarks (2026)](https://sensbridge.online/guides/best-cm-360-and-edpi-pro-benchmarks/)
- [Does 4000Hz / 8000Hz Polling Rate Actually Improve Aim?](https://sensbridge.online/guides/does-4000hz-8000hz-polling-rate-improve-aim/)

---

## Contributing

Found a yaw update after a game patch or want a new 2026 FPS title added? Open an Issue or Pull Request with the game name, engine, FOV basis, and verified `deg/count` yaw measurement.
