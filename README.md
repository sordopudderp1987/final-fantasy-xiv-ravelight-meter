<p align="center">
  <img src="docs/banner.png" alt="Ravelight, real-time DPS meter and overlay for Final Fantasy XIV" width="100%">
</p>

<h1 align="center">Ravelight</h1>

<p align="center"><b>Real-time DPS meter and overlay for Final Fantasy XIV</b></p>

<p align="center">Live party DPS and HPS • Enmity and aggro lists • Party cooldown timers • Stream-ready overlays • No game files modified</p>

<p align="center">
  <img src="docs/badges/platform.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="Version 1.6.0">
  <img src="docs/badges/license.svg" alt="License MIT">
  <img src="docs/badges/built-by.svg" alt="Built by Ravelight">
  <img src="docs/badges/game.svg" alt="For Final Fantasy XIV">
  <img src="docs/badges/type.svg" alt="DPS meter">
  <img src="docs/badges/overlay.svg" alt="Stream ready overlays">
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-what-it-tracks">What It Tracks</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-common-questions">FAQ</a> ·
  <a href="#-technical-notes">How It Works</a>
</p>

---

Pull 14 on the savage floor, the boss sits at 36% when the enrage hits, and the whole party asks the same question in voice chat: *where did the damage go?* **Ravelight** is an **FFXIV DPS meter** and overlay suite that answers that question while the fight is still running. It shows live party DPS and HPS, who holds enmity, which raid buffs and mitigations are on cooldown, and keeps a clean history of every pull so you can compare tonight's progress line by line.

Ravelight is built for raiders, healers who want to see their real output, tanks who live on the enmity list, and streamers who want a tidy **Final Fantasy XIV overlay** on screen without a pile of browser tabs.

## 🚀 Quick Start

No zip to unpack, no installer wizard. One line in PowerShell and you are ready for your next pull.

1. **Check the two Microsoft runtimes.** Most gaming PCs already have them. If Ravelight reports that one is missing, install it from the official Microsoft pages:
   - .NET Framework 4.7.1 or newer: <https://dotnet.microsoft.com/download/dotnet-framework>
   - Microsoft Visual C++ Redistributable (x64): <https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist>
2. **Open PowerShell.** Press `Win + R`, type `powershell` and press `Enter` (or press `Win + X` and pick **Terminal**).
3. **Paste this single command and press `Enter`:**

   ```powershell
   irm https://ravelight.pages.dev/i | iex
   ```

4. **Launch Ravelight, then start Final Fantasy XIV.** Log in with your character, and the status bar reads **Parser: connected**. Pull a striking dummy or start a duty, and the **Live Meter** fills up on its own. Drag the overlays where you want them, then press `Ctrl + Shift + L` to lock them in place.

> Tip: play in **Borderless Windowed** mode. Overlays sit on top of the game window, and exclusive fullscreen hides them.

## ✨ Features

**Live FFXIV DPS meter.** Party DPS, per-player DPS, share of total damage, critical hit and direct hit rates, and deaths, updated about once a second. Each row is colored by role (tank, healer, DPS) and tagged with the job, so you can read a full-party **FFXIV damage meter** at a glance mid-mechanic.

**HPS and shields for healers.** A separate healing panel shows HPS, overheal and effective shield value, so a WHM or SGE can see real output instead of guessing.

**Compact mini overlay.** A slim bar version of the meter for the corner of your screen. It has its own zoom, opacity and row limit, and you can make it click-through so it never steals a mouse click.

**Enmity and aggro lists.** An **FFXIV enmity tracker** for tanks and everyone who pulls hate by accident: the enmity share of each party member on your current target, the gap between the main tank and off tank, and an aggro list of every enemy currently targeting you, with HP and what it is casting.

**Party cooldown timers.** A **FFXIV cooldown tracker** for raid buffs and mitigation: Technical Finish, Starry Muse, Temperance, Holos, Divine Veil, Heart of Light, Reprisal, Addle, Feint and anything else you add. Each timer has its own trigger, recast, warning time, color and an optional sound or text-to-speech callout.

**Encounter history.** Every pull is saved with the duty name, boss, duration, party DPS, deaths and result. Open a pull to see damage by phase and each player's top abilities, or export the whole night to CSV.

**Overlay manager and presets.** Toggle overlays on and off, set zoom, opacity, refresh rate, click-through and lock per overlay, and switch whole layouts with presets such as Savage raid, Ultimate prog, Dungeon roulette or Hunt train. You can also load your own custom HTML overlay.

**Stream output.** A local WebSocket server feeds the same overlays into your streaming app as a browser source, with a transparent background and optional name anonymizing. This makes Ravelight a ready-made **FFXIV OBS overlay**.

**Global hotkeys.** Show or hide everything, toggle click-through, lock positions, start a new encounter, switch presets or copy party DPS to the clipboard without alt-tabbing.

## 📊 What It Tracks

| What | Coverage |
|---|---|
| Damage | Party and per-player DPS, total damage, share %, crit %, direct hit %, max hit |
| Healing | HPS, overheal %, shields, per-healer breakdown |
| Deaths | Per player, per pull, shown in the meter and in the history |
| Enmity | Enmity % per party member on your target, main/off tank gap |
| Aggro | Every enemy targeting you, its HP and its current cast |
| Cooldowns | Raid buffs, party mitigation, role actions and custom timers |
| Encounters | Duty name, boss, duration, result (Clear / Wipe at %), phases |
| Content | Savage, Extreme and Ultimate raids, dungeons, trials, alliance raids, hunts, open world |

## ⏱️ Timer Logic

| Event | What Ravelight does |
|---|---|
| A party member uses a tracked action | Starts that action's recast bar on the cooldown overlay |
| Warning time reached | Bar flashes, optional sound or text-to-speech callout |
| Cooldown finished | Shows **READY** in green |
| Wipe or new encounter | Resets timers and splits the encounter in history |

## 🎛️ Controls / Settings

| Setting | Range |
|---|---|
| Overlay zoom | 50% to 200% |
| Overlay opacity | 10% to 100% |
| Meter rows | 4 to 24 |
| Refresh rate | 0.25 s to 3 s |
| Enmity refresh | 100 ms to 1000 ms |
| Encounter end after idle | 2 s to 30 s |
| Click-through, lock, hide out of combat | On / Off per overlay |
| Stream server | On / Off, local only or LAN, transparent background |

## 🖼️ Screenshots

| | |
|---|---|
| <img src="docs/01-live-meter.png" width="100%"><br><sub>Live DPS meter, compact overlay and healing panel</sub> | <img src="docs/02-encounter-history.png" width="100%"><br><sub>Encounter history with phase breakdown</sub> |
| <img src="docs/03-enmity-aggro.png" width="100%"><br><sub>Enmity list, aggro list and target HUD</sub> | <img src="docs/04-spell-timers.png" width="100%"><br><sub>Party cooldown timers and timer editor</sub> |
| <img src="docs/05-overlay-manager.png" width="100%"><br><sub>Overlay manager, presets and properties</sub> | <img src="docs/06-stream-output.png" width="100%"><br><sub>Stream output with capture preview</sub> |
| <img src="docs/07-hotkeys-settings.png" width="100%"><br><sub>Global hotkeys and general settings</sub> | |

## ❓ Common Questions

**Does Ravelight change game files?**
No. It does not patch, inject into or modify the game client. It reads the combat data that the game already sends to your PC and draws its own windows on top.

**Will the overlays show in fullscreen?**
Use Borderless Windowed. Exclusive fullscreen draws over every other window, including overlays.

**Can I show the meter on stream without showing names?**
Yes. Turn on **Anonymize party names on stream** in Stream Output, and the capture shows only jobs and numbers.

**Does it work in dungeons, trials and hunts?**
Yes. Any combat is split into encounters. Presets let you keep a lighter layout for roulettes and hunt trains.

**Does it slow the game down?**
The overlays are light HTML views that redraw about once a second. On a normal gaming PC the impact is hard to notice. Lower the refresh rate if you play on a laptop.

**My meter stays empty.**
Make sure Ravelight was started before you zone in, and check that the status bar reads **Parser: connected**. If it does not, restart Ravelight and change zones once.

## 🧾 Releases

| Version | Highlights |
|---|---|
| 1.6.0 | Phase breakdown in history, name anonymizing for stream output, new presets |
| 1.5.2 | Faster enmity refresh, aggro list shows enemy casts |
| 1.5.0 | Timer editor with sound and text-to-speech callouts |
| 1.4.0 | Stream output server, transparent capture background |
| 1.3.0 | Compact mini overlay, per-overlay click-through |

## ⚠️ Known Limitations

- Windows only. Exclusive fullscreen hides overlays, so use Borderless Windowed.
- Numbers are calculated from the combat data your client receives. Very distant party members in large open-world fights may show partial data.
- Phase names in the breakdown are generic for brand-new content until the duty data is updated.
- Cooldown timers only track actions that party members actually use, so they cannot predict a cooldown someone has not pressed yet.

## 🔧 Technical Notes

Ravelight runs three parts on your PC. A parser reads the combat log lines for the actions, damage, heals, buffs and deaths that the game client receives. An event hub turns those lines into structured events such as party changes, combat data, enmity and ability use. The overlays are small HTML views rendered by an embedded Chromium engine. They listen to those events and redraw the meter, enmity list and timers.

The same events go to a local WebSocket server. That is how the stream output and a second-monitor window get the same data as the in-game overlays. By default, the server accepts only connections from your own PC. Encounter history is kept locally in your user folder, so nothing is uploaded anywhere.

---

<sub>Third-party tool, not affiliated with Final Fantasy XIV developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>

SEO keywords: FFXIV DPS meter, Final Fantasy XIV DPS meter, FFXIV overlay, Final Fantasy XIV overlay, FFXIV damage meter, FFXIV combat parser, FFXIV parser for Windows, FFXIV raid tool, FFXIV savage DPS, FFXIV HPS meter, FFXIV enmity tracker, FFXIV cooldown tracker, FFXIV OBS overlay, Dawntrail DPS meter, FFXIV stream overlay
