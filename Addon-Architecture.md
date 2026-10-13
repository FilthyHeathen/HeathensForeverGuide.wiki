# Architecture & Contributing Guide

**Heathen's Forever Guide** is built on a clean, zero-dependency, registry-driven Lua architecture designed for easy maintenance and community extensibility.

---

## Directory & Load Order Architecture

Defined in `HeathensForeverGuide.toc`:

```text
HeathensForeverGuide/
├── HeathensForeverGuide.toc      # Addon manifest, Interface 16001, SavedVariables: HFG_CharDB
├── Engine/
│   ├── Registry.lua              # HFG.Registry tables, Register* APIs, GetCompositeProfile()
│   └── Profile.lua               # HFG:DetectPlayerRoleAndSpec(), race/faction/prof auto-detection
├── Modules/
│   ├── Classes/                  # 9 Multi-Spec Class Modules (Paladin, Warrior, Druid, Priest, Shaman, Mage, Warlock, Rogue, Hunter)
│   ├── Races/
│   │   ├── Horde/                # Undead, Tauren, Orc, Troll, SkyborneHorde
│   │   └── Alliance/             # Human, Dwarf, NightElf, Gnome, SkyborneAlliance
│   ├── Professions/              # Engineering, Blacksmithing, Alchemy, Leatherworking, Tailoring
│   └── Dungeons/
│       └── Encounters.lua        # Universal 1–60 dungeons, role-tagged drops, checklist keys
├── UI.lua                        # Modern BackdropTemplate UI, dropdowns, tabs, scroll renderer
└── Core.lua                      # ADDON_LOADED, event listener, minimap button, /hfg slash commands
```

---

## Core Engine Components

### 1. `Engine/Registry.lua`
Maintains `HFG.Registry` (`Classes`, `Races`, `Professions`, `Dungeons`) and exposes four public registration methods:
* `HFG:RegisterClassModule(classToken, moduleData)`
* `HFG:RegisterRaceModule(raceToken, moduleData)`
* `HFG:RegisterProfModule(profName, moduleData)`
* `HFG:RegisterDungeonData(dungeonTable)`

When the UI requests data via `HFG:GetCompositeProfile(overrideClass, overrideSpec, overrideRace, overrideProf)`, the registry stitches together:
1. The active **Class & Specialization** (`specMod.phaseGuidance[1..4]`, `statPriority`, `role`, `macros`).
2. The active **Race & Faction** (`raceMod.brackets[1..4].zones`, `racials`, `tankTips`, `macros`).
3. The active **Profession** (`profMod.brackets[1..4].milestones`, `shoppingList`, `ahProfits`, `macros`).
4. The universal **Dungeon Checklists** (`dungMod.brackets[1..4].dungeons`).

### 2. `Engine/Profile.lua`
Handles all live World of Warcraft API queries:
* `HFG:GetPlayerClass()` — Queries `UnitClass("player")`.
* `HFG:DetectPlayerRoleAndSpec(classToken)` — Runs the 4-stage Classic heuristic resolver (`AuraUtil`, `GetInventoryItemID` on slots 16 & 17, `GetTalentTabInfo` across tabs 1–3, and low-level tiebreakers).
* `HFG:GetPlayerRace()` — Queries `UnitRace("player")` and `UnitFactionGroup("player")` (automatically routing `SKYBORNE` to `SKYBORNE_HORDE` or `SKYBORNE_ALLIANCE`).
* `HFG:GetPlayerProfession()` — Queries `GetProfessions()` / `GetNumSkillLines()`.

### 3. `UI.lua` (Modern Client Rendering)
* Built for the WoW Forever `Interface: 16001` client using `BackdropTemplate`, `FULLSCREEN_DIALOG` frame strata (level 500), and dedicated `SetColorTexture` background layers so in-game nameplates never bleed through the guide window.
* Dynamically rebuilds the scroll child content whenever the user switches brackets (`1..4`), navigation tabs (`overview`, `profession`, `dungeons`, `macros`), or profile dropdowns.

---

## How to Add or Contribute a New Module

Adding a new specialization, custom race, or profession requires **zero changes** to `UI.lua` or `Core.lua`.

### Example: Registering a Custom Profession Module
1. Create `Modules/Professions/Enchanting.lua` and add its path to `HeathensForeverGuide.toc`.
2. Call `HFG:RegisterProfModule("ENCHANTING", moduleTable)`:

```lua
local ADDON_NAME, HFG = ...

local EnchantingModule = {
    name = "Enchanting",
    token = "ENCHANTING",
    brackets = {
        [1] = {
            range = "Skill 1–125 (Apprentice to Journeyman)",
            milestones = {
                { skill = 1, name = "Runed Copper Rod", mats = "1 Copper Rod, 1 Strange Dust, 1 Lesser Magic Essence", notes = "Required base rod." },
                { skill = 15, name = "Lesser Magic Wand", mats = "1 Simple Wood, 1 Lesser Magic Essence", notes = "Huge early DPS upgrade for Priests/Mages/Warlocks." }
            },
            shoppingList = {
                "20x Strange Dust",
                "10x Lesser Magic Essence"
            }
        },
        [2] = { range = "Skill 125–205", milestones = {}, shoppingList = {} },
        [3] = { range = "Skill 205–265", milestones = {}, shoppingList = {} },
        [4] = {
            range = "Skill 265–300 (Artisan Endgame)",
            milestones = {
                { skill = 300, name = "Enchant Weapon - Crusader", mats = "4 Large Brilliant Shard, 2 Righteous Orb", notes = "Premier melee tank & DPS weapon enchant." }
            },
            shoppingList = { "4x Large Brilliant Shard", "2x Righteous Orb" },
            ahProfits = {
                { item = "Crusader & +15 Agility Enchants", notes = "Consistent tip revenue in Orgrimmar and Stormwind." }
            }
        }
    }
}

HFG:RegisterProfModule("ENCHANTING", EnchantingModule)
```
3. Reload the UI (`/reload`)—`"Enchanting"` will automatically appear in the top **Profession** dropdown!

---

## Automated GitHub Release Packaging

The repository includes `.github/workflows/release.yml`, which automatically runs whenever a `v*` git tag is pushed:
* Packages all addon files inside a clean top-level `HeathensForeverGuide/` directory (excluding `.git`, `.github`, and dev scripts).
* Attaches `HeathensForeverGuide.zip` directly to the GitHub Release so end users never encounter `-main` folder naming errors.
