# 🥷 Ninja Spirit REMASTERDIZED

### Arcade Recompiled — v1.0.1-Rumble.1

Experience the legendary 1988 Irem arcade classic with native PC gameplay and custom controller vibration, bringing a new level of physical feedback to its intense ninja combat.

Based on Irem Arcade Collection Recompiled, this unofficial modification focuses exclusively on enhancing Ninja Spirit with gameplay-specific rumble effects.

---

## 🎮 Custom Rumble Features

### ⚔️ Katana
- Regular sword swing vibration
- Powered-up sword swing vibration
- Enemy defeat feedback

### 🌟 Shuriken
- Regular shuriken throwing vibration
- Enhanced powered-up shuriken vibration
- Enemy defeat feedback

### 💣 Bombs
- Regular and powered-up bomb throwing vibration
- Powerful explosion feedback
- Enemy defeat vibration

### ⛓️ Kusarigama
- Regular and powered-up chain weapon vibration
- Distinct swinging feedback
- Enemy defeat vibration

### 💥 Combat & Boss Battles
- Immediate player death vibration
- Enemy defeat feedback across all four weapons
- Boss damage vibration
- Extended eight-second boss destruction vibration
- Boss explosion priority to prevent smaller rumble effects from interrupting major explosions
- Individually tuned vibration strengths and durations

---

## 🖥️ Native PC Features

Retained from the original recompilation project:

- Native Windows x64 gameplay
- Direct3D 11 compatibility
- Original arcade gameplay and mechanics
- Original arcade graphics and sound
- Fullscreen and windowed modes
- Remappable keyboard and controller controls
- Save states with nine available slots
- Quick save and quick load
- Rewind and fast-forward
- Stage selection
- Infinite lives training mode
- Invulnerability option
- Adjustable arcade difficulty
- Autofire support
- Screen filters
- Achievements and statistics
- Jukebox
- Persistent high scores
- English and French menus
- Original arcade refresh rate of approximately 55 FPS

---

## 🎮 Default Controls

| Action | Xbox Controller | Keyboard |
|---|---|---|
| Movement | D-pad / Left Stick | Arrows / WASD |
| Attack | A | X / J |
| Jump | B | C / K |
| Switch Weapon | X | V / L |
| Autofire | RB | B / M |
| Insert Coin | Back | 5 |
| Start / Pause | Start | Enter |
| Menu | LB + RB | Esc / Tab |
| Rewind | LT | Backspace |
| Fast-forward | Right Stick Right | Space |
| Quick Save | Back + RB | F2 |
| Quick Load | Back + LB | F3 |
| Fullscreen | — | F11 |

Controls can be customized through the in-game options menu.

---

## 📋 Tested Hardware

- Windows 10 x64
- Intel HD Graphics 630
- PlayStation 3 DualShock 3 controller operating in Xbox-compatible mode
- SDL2 Compatibility / SDL3 controller runtime

Other compatible controllers may work but have not been individually tested.

---

## 📦 Source Patch Installation

This release provides the custom rumble modifications as a source patch.

**Base version:** Irem Arcade Collection Recompiled 1.0.1

**Base commit:** `8ad259f40754ba4a24976165baa8d120c2e93e4a`

1. Clone the original repository with its submodules.
2. Check out the specified base commit.
3. Extract the REMASTERDIZED source patch package.
4. Apply `rumble-source.patch` from the original repository root using `git apply --ignore-space-change`.
5. Copy the supplied UCRT64 build script into `irem-m72/port/`.
6. Copy `rebuild-fast.sh` into the repository root.
7. Generate the game code using your own compatible Ninja Spirit ROM set.
8. Follow the original project's build documentation.

The patch has passed forward and reverse application checks. A complete rebuild from the packaged source patch has not yet been independently tested.

---

## 🕹️ ROM Requirements

A compatible **Ninja Spirit (World)** arcade ROM set is required.

Expected ROM archive: `nspirit.zip`

Refer to `ROMS.md` for the required ROM files and CRC32 checksums.

No ROM files or ROM-derived generated game code are included in the source patch release.

---

## 🏆 Credits

**Original Game:** Irem — 1988

**Original Recompilation Project:** ArcRecomp

https://github.com/jnoundu89/irem-arcade-collection-recomp

**REMASTERDIZED Enhancements:**
- Custom controller rumble implementation
- Gameplay event detection
- Weapon-specific vibration tuning
- Boss explosion vibration priority
- Windows UCRT64 build adaptation
- Controller feedback testing

Special thanks to the original recompilation developers and the open-source community for making projects like this possible.

---

## ⚖️ License & Disclaimer

The original repository code is licensed under the BSD 3-Clause License.

Ninja Spirit and its original game code, graphics, music, characters and trademarks belong to their respective rights holders.

This is an unofficial fan modification and is not affiliated with or endorsed by Irem or ArcRecomp.

Users must provide their own compatible ROM files.

Please support the original developers and official game releases.

---

### 🥷 Classic Ninja Action. Native PC Gameplay. Enhanced Controller Feedback.

**NINJA SPIRIT — REMASTERDIZED.**
