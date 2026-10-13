# Slash Commands & Controls

**Heathen's Forever Guide** provides fast slash commands, a draggable minimap button, and an interactive **Profile Sandbox Switcher** so you can inspect any build in the game.

---

## Slash Commands

Type any of the following commands into your in-game chat box:

| Command | Action |
| :--- | :--- |
| `/hfg` | **Primary Command:** Toggles the **Heathen's Forever Guide** main window open or closed. |
| `/heathen` | **Alias:** Toggles the main guide window open or closed. |
| `/foreverguide` | **Alias:** Toggles the main guide window open or closed. |
| `/hfg reset` | Resets the guide window position back to the center of your screen (`CENTER, UIParent, 0, 20`). |
| `/hfg help` | Prints the help reminder: `"Type /hfg to toggle Heathen's Forever Guide."` |

---

## Minimap Button Controls

A custom circular **Devotion Aura Shield** minimap icon (`HFG_MinimapButton`) is automatically attached to the rim of your Minimap upon login:

* **Left-Click:** Toggles the main **Heathen's Forever Guide** window.
* **Left-Click & Drag:** Smoothly orbits the button around the 360° perimeter of your Minimap. Your preferred angle is automatically saved per character in `HFG_CharDB.minimapPos`.
* **Mouseover Tooltip:** Displays your currently active Role badge (`[TANK]`, `[HEAL]`, `[DPS]`), Race, and Specialization without opening the full window.

---

## Main Window Navigation

The guide window is divided into four functional areas:

### 1. Top Profile Sandbox Bar (`Class | Spec | Race | Profession | Detect Player`)
Located directly beneath the main title bar, the Profile Sandbox Bar lets you override any aspect of your character's profile on the fly:
* **Class Dropdown:** Switch between all 9 classes (*Druid, Hunter, Mage, Paladin, Priest, Rogue, Shaman, Warlock, Warrior*). Changing classes automatically selects that class's default specialization.
* **Specialization Dropdown:** Switch between all specializations registered for the selected class, prefixed with color-coded role badges (`|cff33aaff[TANK]|r`, `|cff33ff66[HEAL]|r`, `|cffff5555[DPS]|r`).
* **Race Dropdown:** Switch between all 10 Horde and Alliance race modules, prefixed with faction tags (`[H]` in red for Horde, `[A]` in blue for Alliance), including **Skyborne (Horde)** and **Skyborne (Alliance)**.
* **Profession Dropdown:** Switch between *Alchemy, Blacksmithing, Engineering, Leatherworking,* and *Tailoring*.
* **Detect Player Button:** Clears all manual sandbox overrides (`HFG:ResetProfileToPlayer()`) and immediately re-runs live character auto-detection for your actual Race, Class, Specialization, Role, and Profession.

### 2. Level Bracket Tabs (Top Right)
Switch between the 4 core progression phases of Classic Azeroth:
* **L1–20 (Start):** Starting zones (1–6, 6–10, 10–20), foundational class quests, and early dungeons (RFC, WC, Deadmines, SFK).
* **L20–40 (Mid):** Mid-game quest hubs, mounts, key level 20/30/40 talents, and Scarlet Monastery / Gnomeregan / RFK runs.
* **L40–52 (Deep):** Plate/Mail armor transitions, profession specializations, and Zul'Farrak / Maraudon / Uldaman checklists.
* **L52–60 (Endgame):** Pre-raid BiS farming, Defense/Hit caps, attunements, and BRD / Stratholme / Scholomance / Dire Maul / UBRS.

> **Automatic Level-Up Progression:** Whenever your character levels up into a new bracket (`PLAYER_LEVEL_UP`), the addon automatically advances your active bracket tab and alerts you in chat with your new phase and profession skill targets.

### 3. Left Navigation Menu
* **Bracket Overview:** Displays your Role Badge, Stat Priority banner, Race/Faction-routed Leveling Zones, Key Ability/Racial milestones, and Tactical Role Rules.
* **Prof. Roadmap:** Displays skill range targets, craftable milestones with exact material counts, shopping lists, and Phase 4 Auction House gold-making opportunities.
* **Dungeon Checklist:** Interactive checkboxes for completing dungeons and acquiring role-tagged (`[TANK]`, `[HEAL]`, `[DPS]`) gear drops.
* **Macro Vault:** Categorized macros (*Defensive / Tank*, *Healing / Mouseover*, *Burst / DPS*, *Racial / Utility*, *Profession / Utility*) with one-click **"Save to WoW"** buttons.
