# Welcome to Heathen's Forever Guide (v1.3.0)

**Heathen's Forever Guide** (`HFG`) is an all-in-one, in-game progression, leveling, dungeon, specialization, and profession assistant built specifically for **World of Warcraft: Forever** (`Interface: 16001`).

Designed and maintained by **FilthyHeathen**, this addon bridges **Classic 1–60 gameplay mechanics** with the **Modern WoW widget & client architecture**, delivering zero-bleed-through high-contrast UI panels, real-time character heuristic detection, race-accurate quest routing, role-tagged dungeon loot checklists, and one-click macro injection.

### Official Download Mirrors
* **CurseForge:** [https://www.curseforge.com/wow/addons/heathens-forever-guide](https://www.curseforge.com/wow/addons/heathens-forever-guide)
* **Wago.io:** [https://addons.wago.io/addons/heathensforeverguide](https://addons.wago.io/addons/heathensforeverguide)
* **GitHub Releases (`.zip`):** [https://github.com/FilthyHeathen/HeathensForeverGuide/releases/latest](https://github.com/FilthyHeathen/HeathensForeverGuide/releases/latest)

---

## Core Vision

World of Warcraft: Forever expands classic Azeroth with custom class specializations (such as **Paladin Taunt/Holy Strike**, **Shaman Way of Earth Tanking**, **Warlock Metamorphosis Tanking**, and **Rogue Blade Dance Tanking**) alongside the new cross-faction **Skyborne** race.

**Heathen's Forever Guide** gives every player—whether **Tank**, **Healer**, or **DPS**—an immediate, context-aware tactical reference right inside the game client without alt-tabbing to external spreadsheets.

---

## What's New in v1.3.0

* **Complete Rebrand to Heathen's Forever Guide (`HFG`):** Standardized around `HeathensForeverGuide.toc`, the `HFG` global namespace, `HFG_CharDB` per-character saved variables, and `/hfg` slash commands.
* **All-Role & Multi-Spec Engine (9 Classes, 26 Specializations):** Full support for `[TANK]`, `[HEAL]`, and `[DPS]` roles across Paladin, Warrior, Druid, Priest, Shaman, Mage, Warlock, Rogue, and Hunter.
* **Classic Heuristic Role & Spec Resolver (`HFG:DetectPlayerRoleAndSpec`):** Automatically detects your active role and specialization by inspecting your equipped Main-Hand/Off-Hand gear (2H Weapons vs. Shields), active class buffs (`AuraUtil`), and talent tree point distribution (`GetTalentTabInfo`).
* **Cross-Faction Skyborne Integration:** Dedicated Horde and Alliance modules for the **Skyborne** race, including starting sanctuary/aerie quest routes, class availability matrices, aerial racials (*Aerial Glide*, *Gale Gust*), and disengage macros.
* **Dynamic Race- & Faction-Based Quest Routing:** Leveling and farming zone recommendations dynamically populate across all 4 brackets (1–20, 20–40, 40–52, 52–60) based strictly on your character's Race and Faction.
* **Modern Client UI Architecture (`Interface: 16001`):** Uses `FULLSCREEN_DIALOG` frame strata (level 500) to prevent modern nameplate occlusion, `BackdropTemplate` nine-slice borders, and 100% opaque dark slate background textures (`SetColorTexture`).

---

## Supported Class, Role & Specialization Matrix

| Class | Tank Spec(s) `[TANK]` | Healer Spec(s) `[HEAL]` | DPS Spec(s) `[DPS]` |
| :--- | :--- | :--- | :--- |
| **Paladin** | Protection (Tank) | Holy (Healer) | Retribution (2H Melee DPS) |
| **Warrior** | Protection (Tank) | — | Arms (2H Melee DPS), Fury (Dual-Wield DPS) |
| **Druid** | Feral Bear (Tank) | Restoration (Healer) | Feral Cat (Melee DPS), Balance (Moonkin DPS) |
| **Shaman** | Enhancement (Way of Earth Tank) | Restoration (Healer) | Enhancement (Melee DPS), Elemental (Caster DPS) |
| **Priest** | — | Holy / Discipline (Healer) | Shadow (Caster DPS) |
| **Warlock** | Metamorphosis (Demon Tank) | — | Affliction (Drain/DoT DPS), Destruction (Ruin DPS) |
| **Rogue** | Blade Dance (Avoidance Tank) | — | Combat (Swords/Daggers DPS), Assassination (Seal Fate) |
| **Hunter** | — | — | Beast Mastery, Marksmanship, Survival |
| **Mage** | — | — | Frost (Control/AoE), Fire (Ignite), Arcane (Burst) |

---

## Quick Links

* **[Getting Started & Installation](Installation-and-Setup)** — Install via GitHub Releases, CurseForge, or Wago.io.
* **[Slash Commands & Controls](Commands-and-Controls)** — Learn `/hfg` commands, minimap controls, and the Profile Sandbox Switcher.
* **[Heuristic Role & Spec Resolver](Role-and-Spec-Resolver)** — How the addon automatically detects your spec and role in Classic.
* **[Race & Quest Routing Engine](Quest-Routing-Engine)** — Full 1–60 zone routes for all races, including **Skyborne (Horde & Alliance)**.
* **[Dungeon Checklists & Pre-BiS](Dungeon-Checklists)** — Interactive dungeon & loot tracking from Ragefire Chasm to UBRS.
* **[Profession Progression](Professions-Guide)** — 1–300 crafting roadmaps, shopping lists, and gold-making tips.
* **[The Macro Vault](Macro-Vault)** — Copy or one-click inject Tank, Healer, DPS, Racial, and Engineering macros.
* **[Architecture & Contributing](Addon-Architecture)** — Technical deep-dive into `Engine/Registry.lua` and `Engine/Profile.lua`.
