# Street Fighter II — SNES Arcade Restoration

<p align="center">
  <img src="docs/logo.png" width="424" alt="Street Fighter II: The World Warrior title logo">
</p>

A patch for the SNES **Street Fighter II: The World Warrior** (US) that brings back arcade content the
1992 port left out and fixes some of its bugs. It also backports features from my SNES ports of *Super Street
Fighter II* and *Super Street Fighter II Turbo*. The game itself **stays Street Fighter II**: the same roster, feel,
timing and graphics, with the original SNES assets used wherever they exist.

- **Two builds:** a standard **SPC** build and an **MSU-1** build with CD-quality arcade music.
- **Hardware targets:** SD2SNES / FXPak Pro and MiSTer; developed and tested in Mesen 2.
- **Distributed as a BPS patch only.** No ROMs are included; you need your own clean US ROM.

Also by RichPimp: [*Street Fighter II Turbo* Arcade Restoration](https://github.com/R1chP1mp/sf2t-snes-release) · [*Super Street Fighter II* Arcade Restoration](https://github.com/R1chP1mp/ssf2-snes-release).

---

## Contents

- [Features at a glance](#features-at-a-glance)
- [Features in detail](#features-in-detail)
- [Fixes](#fixes)
- [Considered and left out](#considered-and-left-out)
- [Download and patching](#download-and-patching)
- [Credits](#credits)

---

## Features at a glance

| Area | What's new |
|---|---|
| 🎮 **Game modes** | Champion mode in the options menu, with a mirror match · Star speeds 0–4 |
| 🛢️ **Bonus stages** | Barrel stage added; bonus stages after wins 3 / 6 / 9, as in the arcade |
| 🎬 **Presentation** | Arcade street-scene attract intro · Arcade-style Versus screen · Black continue screen with an arcade-style countdown · SF2 Turbo's redrawn win poses · Restoration credits |
| 🥋 **Animation** | Arcade-correct moves ported from SF2 Turbo / SSF2, on SF2's own timing · Walk-back animations |
| 🤼 **Throws** | SF2 Turbo's extra throws · The shoulder throw's arcade flat step |
| 🎵 **Music** | Arcade heavy-damage ("pinch") songs for all 12 stages · New **MUSIC** option · Heavy songs in the music test |
| 🔊 **Sound** | Fighter sounds no longer cut each other off · Restored intermission voices · SF2 Turbo boss voices · Dhalsim's stage elephants |
| 💿 **MSU-1** | Arcade-behaviour MSU-1 music, including heavy-damage tracks |

---

## Features in detail

### 🎮 Game modes

**Champion mode in OPTION MODE**
- The old hidden button code (Down, R, Up, L, Y, B on the Nintendo screen) is now a **CHAMPION ON / OFF** line in the options menu.
- The menu and the button code are the same setting. Turning it OFF in the menu now cancels the code, which used to need a power cycle.
- With Champion mode on, **fight 8 is a mirror match**, as in the arcade *Champion Edition*. The CPU fighter wears the colours you didn't pick.

**Star speeds (0–4 stars)**
- On **GAME START** in the title menu, press left / right to pick 0–4 stars (SF2 Turbo's Turbo-mode pacing). The stars apply to GAME START and V.S. BATTLE.
- **0 stars plays exactly like the original.** Intros, win poses and the map always run at normal speed.
- Fights run in FastROM, so the faster speeds don't drop frames on SNES hardware.

### 🛢️ Bonus stages

- **Barrel stage**, ported from SNES SF2 Turbo: backgrounds, barrels, counters, scoring and the PERFECT bonus. Rolling barrels knock you down, as they do in the arcade, and close attacks (Ryu's axe kick, close fierce and the rest) work on the barrels as in SF2 Turbo.
- **Arcade schedule:** a bonus stage after wins **3, 6 and 9**:

  | After win | Bonus stage |
  |:-:|---|
  | 3 | Car |
  | 6 | Bricks |
  | 9 | Barrels *(new)* |

### 🎬 Presentation

| Feature | Description |
|---|---|
| **Attract intro** | The arcade's street scene now plays before the title on every attract cycle: two fighters square off, one is knocked away, and the camera pans up to the STREET FIGHTER II sign. The scene comes from the Genesis version, recoloured to the arcade's tones, with the arcade intro song leading in. Press Start to skip it. |
| **Versus screen** | The arcade's layout and timing. The logo uses SF2 Turbo's lettering and the arcade's red veins. |
| **Continue screen** | Black background, as in the arcade, with SF2 Turbo's countdown numbers (closer to the arcade's). |
| **Win poses** | SF2 Turbo's redrawn win poses for Ryu, Ken, Honda, Bison, Balrog and Vega, in the fights and in the ending's group picture (Ken's V-sign). |
| **Credits** | An *Arcade Restoration* credit on the opening screen and a new page at the end of the staff roll. Both use the game's existing fonts. |

### 🥋 Animation

- **Animation audit against the arcade.** Each fighter's animations were compared with the arcade game. Arcade-correct versions were ported from SNES SF2 Turbo and SSF2. This covers missing frames (for example, Guile's and Honda's missing turnarounds) and moves the SNES had replaced (for example, Ryu's strong punch). Other examples: Guile's Flash Kick holds its tuck until he lands, Chun-Li's Lightning Legs, and Sagat's low Tiger Shot wind-up.
- **SF2's own timing.** Every fighter's attacks and hit reactions, the bosses included, play on SF2's own timing with the ported art, so the game plays as SF2.
- **Walk back:** walk-back animations for Ryu, Ken, Blanka, Guile, Chun-Li, Zangief and Dhalsim. Blanka gets an 8-frame cycle, and Balrog walks back as he does in the arcade.
- Bison's Psycho Crusher and cape intro are kept as SF2's own animations.

### 🤼 Throws

- **SF2 Turbo's throws:** Bison's upright grab, Honda's kick hold and Zangief's toward + forward throw.
- **Shoulder throw:** Ryu's and Ken's shoulder throw has the arcade's flat step, with every opponent in place.
- The other throws, the thrown poses and Blanka's bite play on SF2's own frames and timing.

### 🎵 Music

- **Heavy-damage music.** When a fighter drops to a third of their health, the stage theme switches to the arcade's faster "pinch" arrangement, as the arcade does. The original SNES only sped up the theme. All 12 stages are converted from the arcade's music data and played on each stage's own SNES instruments. The switch drops no frames, and sound effects keep playing through it.
- **MUSIC option** (OPTION MODE, SPC build): **ARCADE** (default) plays the heavy-damage songs; **NORMAL** keeps the original SNES speed-up.
- **Music test:** the heavy-damage songs are added as **H** entries (`12H`, …).

<p align="center">
  <img src="docs/options.png" width="520" alt="OPTION MODE before and after: new MUSIC and CHAMPION lines">
  <br><sub>OPTION MODE: original (left), patched (right), with the new <b>MUSIC</b> and <b>CHAMPION</b> lines</sub>
</p>

### 🔊 Sound

- **Voice split** (SF2 Turbo's method): each player's fighter sounds play on their own audio channel, with player 2 slightly detuned. Two Hadokens thrown together now both play in full; before, one cut the other off.
- **Intermission sounds** restored with SF2 Turbo's samples:
  - the continue countdown voice;
  - the plane and country sounds on the world map;
  - the arcade's sound with each boss portrait that appears on the world map (SF2's own effect, unused there before);
  - "You win", "You lose" and "Perfect".
- **Boss voices** from SF2 Turbo: Bison's Psycho Crusher, Balrog's dash grunt and Vega's wall-leap yell.
- **Special-move voices** at one pitch for every punch, as in SF2 Turbo.
- **Dhalsim's stage:** the elephants trumpet at the end of a round, as in SF2 Turbo.

### 💿 MSU-1 build

- The music comes from MSU-1 audio tracks; sound effects still play on the SNES sound chip.
- **The music behaves as in the arcade**, unlike earlier MSU-1 hacks, which let the theme run on through rounds and KOs:
  - every song starts from the top;
  - each round restarts the stage theme;
  - at the end of a round the music fades.
- **Heavy-damage tracks** 50–61 take over at low health. Without them, the stage theme keeps playing.
- **Music tracks:** included in the MSU-1 zip on the [Releases](https://github.com/R1chP1mp/sf2-snes-release/releases/latest) page, or download them from [archive.org](https://archive.org/details/street-fighter-ii-snes-msu).

---

## Fixes

Bugs and gaps in the original SNES release that this patch addresses:

| Original SNES behaviour | Now |
|---|---|
| Two fighters' special-move voices cut each other off | Each player has their own channel; both play in full |
| Block sounds dropped under player 2's voices; only one hit of a trade sounded; stage sounds (statue breaks, fireball clashes) dropped during a KO cry | All of them play |
| Heavy damage only sped up the stage theme | The arcade's own heavy-damage arrangements play |
| No barrel bonus stage | Barrels added; bonus stages after wins 3 / 6 / 9, as in the arcade |
| Champion mode only through a hidden code that a cold boot can wipe | An options-menu setting that can also be turned off |
| Several moves differ from the arcade or are missing frames | Arcade-correct animations ported |
| Intermission screens missing their voices and sounds | Restored |
| No attract-mode street scene | Added before the title |
| The title read STREET FIGHTERII, with no space, in the staff roll | STREET FIGHTER II, with its space (the roll's timing unchanged) |

---

## Considered and left out

An investigation compared the SNES game with the arcade for other missing content. These items were **deliberately not changed**:

| Item | Decision |
|---|---|
| Staff roll shown only at difficulty 5+ | Kept as the SNES has it |
| Burning oil-drum bonus stage | Not ported |
| Vega's stage guitar players | Not added; SNES SF2 Turbo and SSF2 lack them too |
| Character-select attract demo | Not added; SNES SF2 Turbo has none either |

---

## Download and patching

Get the latest version from the **[Releases page](https://github.com/R1chP1mp/sf2-snes-release/releases/latest)**:

| File | For |
|---|---|
| `Street.Fighter.II.Arcade.Restoration.vX.Y.zip` | Standard edition: BPS patch and readme |
| `Street.Fighter.II.Arcade.Restoration.vX.Y.MSU-1.zip` | MSU-1 edition: BPS patch, readme, `.msu` file and the music tracks |
| `Street.Fighter.II.Arcade.Restoration.RHDN.zip` | Both patches and both readmes, without the music tracks |

**ROM to patch** (No-Intro: *Street Fighter II (USA)*): 2,097,152 bytes, no copier header, CRC32 `BC3DCD9D`, SHA-1 `7DDCB96E0D9FEA94D9370635262AC7C28DA85214`.

**How to patch:** open [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), pick your clean ROM and the `.bps` file, apply, and save the result as `.sfc`. [Floating IPS (Flips)](https://github.com/Alcaro/Flips) works offline. BPS checks the source ROM, so if patching fails, your ROM is not the one listed above. The patched ROM is 4 MB (32 Mbit). The `readme.txt` in each zip has the full steps, and the MSU-1 setup.

No ROMs are included or distributed here.

---

## Credits

<p align="center">
  <img src="docs/opening.png" width="384" alt="Opening screen with the Arcade Restoration credit">
</p>

- **Arcade restoration:** RichPimp, © 2026
- *Street Fighter II* © Capcom. This is an unofficial fan patch, not affiliated with or endorsed by Capcom or Nintendo.
