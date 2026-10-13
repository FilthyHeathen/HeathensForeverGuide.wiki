# Dungeon Checklists & Pre-BiS Tracking

The **Dungeon Checklist** tab (`Modules/Dungeons/Encounters.lua`) provides a complete 1–60 dungeon progression roadmap with persistent, per-character completion checkboxes and role-specific loot tagging.

---

## Role-Tagged Loot System (`[TANK]`, `[HEAL]`, `[DPS]`)

Every notable boss drop and dungeon quest reward in **Heathen's Forever Guide** is tagged with one or more role badges:

* **`|cff33aaff[TANK]|r`** — High-stamina, high-armor, defense, shield block, or fast threat weapons.
* **`|cff33ff66[HEAL]|r`** — Healing power, MP5, high Spirit/Intellect, and mana-efficiency gear.
* **`|cffff5555[DPS]|r`** — Melee Hit/Crit/Attack Power, slow main-hand weapons, or Spell Damage/Hit/Crit gear.

> **Smart Role Highlighting:** In `UI.lua` (`HFG.UI:RenderDungeons`), items that match your character's currently active role (`profile.role`) are automatically highlighted in bright gold/green, while off-role items are subtly dimmed so you can spot your priority upgrades at a glance!

---

## Persistent Per-Character Checklists (`HFG_CharDB.completedTasks`)

Every dungeon header and individual loot drop has an interactive checkbox:
* Checking a dungeon (`dung_<key>`) or loot piece (`loot_<key>_<index>`) immediately saves the state to `HFG_CharDB.completedTasks` for that specific character.
* Your progress persists across `/reload` and game sessions, and each alt character maintains their own independent checklist.

---

## Complete Dungeon Progression Matrix by Bracket

### Phase 1: Levels 1–20
| Dungeon | Level Range | Location | Notable Role-Tagged Drops |
| :--- | :--- | :--- | :--- |
| **Ragefire Chasm (RFC)** | `13–18` | Orgrimmar (Cleft of Shadow) | • **Cursed Felblade** `[TANK]` `[DPS]`<br>• **Crystalline Cuffs** `[HEAL]` `[DPS]`<br>• **Subterranean Cape** `[TANK]` `[DPS]` |
| **Wailing Caverns (WC)** | `17–24` | The Barrens (Lushwater Oasis) | • **Kresh's Back** (High-Armor Shield) `[TANK]`<br>• **Mutant Scale Breastplate** `[TANK]`<br>• **Cobrahn's Grasp** `[TANK]` `[DPS]`<br>• **Living Root** (Staff) `[HEAL]` `[DPS]`<br>• **Crescent Staff** (Horde Quest) `[HEAL]` `[DPS]` |
| **The Deadmines (VC)** | `17–24` | Westfall (Moonbrook) | • **Gold-plated Buckler** `[TANK]`<br>• **Smite's Mighty Hammer** (2H Mace) `[DPS]` `[TANK]`<br>• **Cruel Barb** (1H Sword) `[TANK]` `[DPS]`<br>• **Emberstone Staff** `[HEAL]` `[DPS]`<br>• **Blackened Defias Armor** `[DPS]` `[TANK]` |

### Phase 2: Levels 20–40
| Dungeon | Level Range | Location | Notable Role-Tagged Drops |
| :--- | :--- | :--- | :--- |
| **Shadowfang Keep (SFK)** | `22–30` | Silverpine Forest (Pyrewood) | • **Commander's Crest** (Shield) `[TANK]`<br>• **Meteor Shard** (Fast Dagger) `[TANK]` `[DPS]`<br>• **Feline Mantle** `[HEAL]` `[DPS]`<br>• **Arugal's Robes & Belt** `[HEAL]` `[DPS]` |
| **Blackfathom Deeps (BFD)** | `24–32` | Ashenvale (Zoram Strand) | • **Arctic Buckler** `[TANK]`<br>• **Strike of the Hydra** (2H Sword) `[DPS]`<br>• **Rod of the Sleepwalker** `[HEAL]` `[DPS]`<br>• **Gravestone Scepter** (Wand) `[HEAL]` `[DPS]` |
| **Gnomeregan** | `29–38` | Dun Morogh | • **Thermaplugg's Central Core** (Shield) `[TANK]`<br>• **Electrocutioner Lagnut** `[TANK]` `[DPS]`<br>• **Manual Crowd Pummeler** (Feral BiS!) `[TANK]` `[DPS]`<br>• **Triprunner Dungarees** (Quest) `[DPS]` `[TANK]` |
| **Razorfen Kraul (RFK)** | `29–38` | Southern Barrens | • **Heart of Agamaggan** (Shield) `[TANK]`<br>• **Corpsemaker** (2H Axe) `[DPS]`<br>• **Swinetusk Shank** `[DPS]` |
| **Scarlet Monastery (GY / Lib / Arm / Cath)** | `28–42` | Tirisfal Glades | • **Aegis of the Scarlet Commander** `[TANK]`<br>• **Herod's Shoulder & Scarlet Leggings** `[TANK]` `[DPS]`<br>• **Ravager** (AoE Cleave 2H Axe) `[DPS]`<br>• **Whitemane's Chapeau & Triune Amulet** `[HEAL]` `[DPS]`<br>• **Illusionary Rod & Hypnotic Blade** `[HEAL]` `[DPS]`<br>• **Sword of Omen / Bonebiter** (Quests) `[TANK]` `[DPS]` |
| **Razorfen Downs (RFD)** | `37–46` | Southern Barrens | • **Carapace of Tuten'kash** (Plate Chest) `[TANK]` `[DPS]`<br>• **Arachnid Gloves** `[TANK]` `[DPS]`<br>• **Robes of the Lich** `[HEAL]` `[DPS]`<br>• **Vanquisher's Sword** (Quest) `[TANK]` `[DPS]` |

### Phase 3: Levels 40–52
| Dungeon | Level Range | Location | Notable Role-Tagged Drops |
| :--- | :--- | :--- | :--- |
| **Uldaman** | `41–51` | Badlands | • **Cragfists & Stonevault Bonebreaker** `[TANK]` `[DPS]`<br>• **Stoneslayer** (2H Sword) `[DPS]`<br>• **Grimlok's Charge** `[HEAL]` `[DPS]` |
| **Zul'Farrak (ZF)** | `44–54` | Tanaris | • **Sang'thraze / Jang'thraze** `[TANK]` `[DPS]`<br>• **Big Bad Pauldrons** `[TANK]` `[DPS]`<br>• **Jumanza Grips & Gahz'rilla Fang** `[HEAL]` `[DPS]`<br>• **Carrot on a Stick** (Mount Speed Trinket) `[TANK]` `[HEAL]` `[DPS]` |
| **Maraudon** | `46–55` | Desolace | • **Gizlock's Hypertech Buckler** `[TANK]`<br>• **Albino Crocscale Boots & Bracers of Rock** `[TANK]`<br>• **Blackstone Ring** (+1% Hit, Princess Drop!) `[DPS]` `[TANK]`<br>• **Thrash Blade** (Princess Quest!) `[DPS]` `[TANK]`<br>• **Charstone Dirk & Mindsurge Robe** `[HEAL]` `[DPS]` |

### Phase 4: Levels 52–60 (Endgame & Pre-Raid BiS)
| Dungeon | Level Range | Location | Notable Role-Tagged Drops |
| :--- | :--- | :--- | :--- |
| **Blackrock Depths (BRD)** | `52–60` | Blackrock Mountain | • **Force of Will** (Emperor Mitigation Trinket) `[TANK]`<br>• **Hand of Justice** (Extra Swing Trinket) `[DPS]` `[TANK]`<br>• **Naglering** (Thorns Ring) `[TANK]`<br>• **Second Wind** (Mana Regen Trinket) `[HEAL]`<br>• **Ironfoe & Ban'thok Sash** `[DPS]` `[TANK]` |
| **Dire Maul (East / West / North)** | `55–60` | Feralas | • **Barrier Shield & Cloak of Warding** `[TANK]`<br>• **Tarnished Elven Ring** (+1% Hit) `[DPS]` `[TANK]`<br>• **Padre's Trousers & Mindtap Talisman** `[HEAL]`<br>• **Rod of the Ogre Magi** `[DPS]` |
| **Stratholme (Live & Undead)** | `58–60` | Eastern Plaguelands | • **Crest of Retribution** (Ramstein Shield) `[TANK]`<br>• **Robes of the Exalted** (Baron Healing BiS) `[HEAL]`<br>• **Cape of the Black Baron** `[DPS]`<br>• **Crimson Felt Hat** `[DPS]` `[HEAL]` |
| **Scholomance** | `58–60` | Western Plaguelands | • **Deathbone Guardian Set** (5-pc Defense/MP5) `[TANK]`<br>• **Mirah's Song** (Fast Quest Sword) `[TANK]` `[DPS]`<br>• **Witchblade & Necropile Set** `[DPS]` `[HEAL]` |
| **Lower & Upper Blackrock Spire (LBRS / UBRS)** | `58–60` | Blackrock Mountain | • **Draconian Deflector** (General Drakkisath Shield) `[TANK]`<br>• **Gyth's Skull** (Defense Plate Helm) `[TANK]`<br>• **Dal'Rend's Sacred Charge & Tribal Guardian** `[DPS]`<br>• **Briarwood Reed** (+29 Spell Damage/Heal Trinket) `[DPS]` `[HEAL]`<br>• **Tooth of Gnarr** `[HEAL]` |
