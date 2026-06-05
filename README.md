<div align="center">

# ✦ Nexus

**The open, extensible TTRPG character companion.**

[![License: MIT](https://img.shields.io/badge/License-MIT-violet.svg)](https://opensource.org/licenses/MIT)
[![Built with Tauri](https://img.shields.io/badge/Built%20with-Tauri%202-blue?logo=tauri)](https://tauri.app)
[![Vue 3](https://img.shields.io/badge/UI-Vue%203-42b883?logo=vue.js)](https://vuejs.org)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20Android-lightgrey)](#)
[![Status](https://img.shields.io/badge/Status-Early%20Development-orange)](#)

</div>

---

## What is Nexus?

Nexus is a **free, open-source desktop application** for managing TTRPG characters — built for players and game masters who want a lightweight, offline-first tool that doesn't lock them behind paywalls or require a server to run.

It is the spiritual successor to **Aurora Builder**, expanding on its character creation philosophy with mid-session management, real-time party sharing, and a powerful homebrew extension system.

> **Nexus is not affiliated with Wizards of the Coast, Aurora Builder, or any TTRPG publisher.**  
> It ships with only freely available SRD content. All other content can be added via homebrew packs.

---

## Features

### ✦ Character Creation & Management
- Build characters following official SRD rules
- Full support for stats, skills, saving throws, proficiencies, and derived values
- Automatic calculation of modifiers, spell save DCs, attack bonuses, and more
- Level-up guidance with class feature tracking

### ✦ Mid-Session Tools
- Dice roller with context-aware rolls (attack, skill check, saving throw, damage)
- HP tracker with temporary HP, death saves, and conditions
- Spell slot management with short/long rest support
- Initiative tracker
- Turn planner — organize your actions, bonus actions, and reactions before your turn

### ✦ Inventory & Economy
- Full inventory management with weight tracking
- Built-in shop system — manage custom gear, buy and sell equipment, all configurable
- Quick-create consumables, weapons, armor, and custom items
- Currency management (cp / sp / ep / gp / pp)

### ✦ Homebrew Extension System
- Create and distribute **homebrew packs** (`.pack` files)
- Add custom classes, subclasses, races, spells, feats, items, and rules
- Conflicts are prevented with namespaced IDs between packs
- Pack manifest with versioning and dependency declarations
- A content builder UI to create packs without editing JSON manually

### ✦ Character Sharing
- Export characters as a single lightweight `.char` file
- Missing homebrew packs are detected on import with helpful prompts

### ✦ Real-Time Party Sync *(planned)*
- **LAN mode** — automatic session discovery on local network, no IP required
- **P2P mode** — connect over the internet without a dedicated server
- Game Master view — see all party members' sheets live
- Sync HP changes, spell slots, and inventory in real time

### ✦ Multi-System Support *(architecture-ready)*
- Game system definitions are external JSON files — not hardcoded
- Switch between game systems with a built-in selector
- Community-created system definitions can be installed as extensions
- Designed to support D&D 5e and other (non-official) game systems

---

## Why Nexus?

| | Nexus | Aurora Builder | Foundry VTT | D&D Beyond |
|---|---|---|---|---|
| Free to use | ✅ | ✅ | ❌ (~45€ + rulebooks) | Partial |
| Offline / no account | ✅ | ✅ | ✅ | ❌ |
| Mid-session tools | ✅ | ❌ | ✅ | Partial |
| Homebrew support | ✅ Full | ✅ | ✅ | Limited |
| Real-time party sync | ✅ Planned | ❌ | ✅ | ❌ |
| Open format | ✅ | ❌ | ❌ | ❌ |
| Multi-system | ✅ Planned | ❌ | ✅ | ❌ |
| Linux support | ✅ | ❌ | ✅ | Web only |
| Android support | ✅ Planned | ❌ | ❌ | ✅ |

---

## File Formats

Nexus uses an **open, documented format** — any application can implement support for it.

### `.char` — Character File
A renamed ZIP archive containing:
```
character.char
├── character.json       Character data (stats, choices, equipment)
├── manifest.json        Format version, system, app version
├── portrait.webp        Optional portrait image (max 500 KB)
├── homebrew-refs.json   List of required homebrew packs
└── embedded/
    └── custom-items.json  Player-created items embedded directly
```

Typical size: **[IN TESTING]** — easily shared via Discord or any messenger.

### `.pack` — Homebrew Pack
A renamed ZIP containing JSON content files and a manifest declaring the pack's ID, version, game system, and dependencies.

Full format specification: [`docs/format-spec.md`](docs/format-spec.md)

---

## Homebrew System

Nexus's homebrew system works similarly to mods in games like Minecraft — packs can add entirely new content.

**Example pack structure:**
```
my-homebrew.pack
├── pack.json             Manifest (id, version, dependencies)
├── classes/
│   └── blood-mage.json
├── spells/
│   └── shadow-spells.json
└── items/
    └── cursed-relics.json
```

**Namespacing** prevents conflicts between packs:
```
dnd5e:spell:fireball          Official SRD spell
myhomebrew:spell:shadowbolt   Your custom spell
othercreator:spell:shadowbolt Different creator, no conflict
```

The built-in **Content Builder** lets you create packs through a UI — no manual JSON editing required. [NOT CURRENTLY DONE]

---

## License

Nexus is released under the **[MIT License](LICENSE)**.

The open character format (`.char` / `.pack` specification) is released under **[CC0 1.0 Universal](docs/FORMAT-LICENSE)** — fully public domain, free for anyone to implement without restriction.

---

## Acknowledgements

- **[Aurora Builder](https://aurorabuilder.com)** — the original inspiration for this project
- **[Tauri](https://tauri.app)** — making lightweight cross-platform desktop apps possible
- The D&D 5e **System Reference Document** — freely available under the Creative Commons CC-BY-4.0 license

---

<div align="center">

*Built for players, so that anyone can have fun*

</div>
