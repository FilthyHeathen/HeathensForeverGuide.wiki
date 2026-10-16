# Race & Quest Routing Engine

Unlike generic leveling guides that show a static list of zones regardless of who you play, **Heathen's Forever Guide** routes your **Recommended Leveling & Farming Zones** strictly from your active **Race** and **Faction** module (`rBracket.zones` in `Engine/Registry.lua`).

---

## Phase 1 (Levels 1–20): Racial Starting Zones & Secondary Hubs

Every race follows a tailored three-step early progression route from their Level 1–6 sub-zone into their primary 6–10 town and 10–20 regional quest hub:

### Horde Racial Routes (Levels 1–20)

| Race | Levels 1–6 (Starting Sub-Zone) | Levels 6–10 (Primary Hub) | Levels 10–20 (Secondary Hub & Dungeons) |
| :--- | :--- | :--- | :--- |
| **Undead (Forsaken)** | **Deathknell** *(Tirisfal Glades)* | **Brill** *(Agamand Mills, Solliden Farm)* | **Silverpine Forest / The Sepulcher** *(Ambermill, Pyrewood, SFK)* |
| **Tauren** | **Camp Narache** *(Mulgore)* | **Bloodhoof Village** *(Venture Co., Thunder Bluff)* | **The Barrens** *(Crossroads, Camp Taurajo, WC)* |
| **Orc** | **Valley of Trials** *(Durotar)* | **Sen'jin Village & Razor Hill** *(Tiragarde, Skull Rock, RFC)* | **Northern Barrens** *(Crossroads, Ratchet, WC)* |
| **Troll** | **Valley of Trials** *(Durotar)* | **Sen'jin Village & Echo Isles** *(Zalazane, Razor Hill)* | **Northern Barrens** *(Crossroads, Raptor Grounds, WC)* |
| **Skyborne (Horde)** | **Skyborne Horde Sanctuary** | **Skyborne Aerie / Orgrimmar & TB** | **Northern Barrens (Crossroads)** *or* **Silverpine (Sepulcher)** |

### Alliance Racial Routes (Levels 1–20)

| Race | Levels 1–6 (Starting Sub-Zone) | Levels 6–10 (Primary Hub) | Levels 10–20 (Secondary Hub & Dungeons) |
| :--- | :--- | :--- | :--- |
| **Human** | **Northshire Abbey** *(Elwynn)* | **Goldshire & Eastvale** *(Fargodeep, Jasperlode, Hogger)* | **Westfall (Sentinel Hill) & Redridge** *(Deadmines)* |
| **Dwarf** | **Coldridge Valley** *(Dun Morogh)* | **Kharanos & Brewnall** *(Gol'Bolar Quarry)* | **Loch Modan (Thelsamar) & Wetlands** *(Ironband Excavation)* |
| **Gnome** | **Coldridge Valley** *(Dun Morogh)* | **Kharanos & Gnomeregan Outskirts** | **Loch Modan (Thelsamar) & Westfall** *(via Deeprun Tram)* |
| **Night Elf** | **Shadowglen** *(Teldrassil)* | **Dolanaar** *(Starbreeze, Ban'ethil Barrow Den)* | **Darkshore (Auberdine) & Ashenvale** *(Blackfathom Deeps)* |
| **Skyborne (Alliance)** | **Skyborne Alliance Aerie** | **Skyborne Sanctuary / Darnassus & SW** | **Darkshore (Auberdine)** *or* **Westfall (Sentinel Hill)** |

---

## Phases 2–4 (Levels 20–60): Faction-Optimized Quest Hubs

From Level 20 to 60, the engine routes you through faction-accurate hubs, flight paths, and dungeon staging camps:

| Bracket | Horde Quest Hubs | Alliance Quest Hubs |
| :--- | :--- | :--- |
| **Phase 2 (Levels 20–40)** | • **Stonetalon** (Sun Rock Retreat) & **Ashenvale** (Splintertree Post)<br>• **Hillsbrad Foothills** (Tarren Mill)<br>• **Thousand Needles** (Freewind Post & Mirage Raceway)<br>• **Arathi Highlands** (Hammerfall) & **STV** (Grom'gol Base Camp) | • **Duskwood** (Darkshire) & **Wetlands** (Menethil Harbor)<br>• **Ashenvale** (Astranaar)<br>• **Hillsbrad Foothills** (Southshore)<br>• **Arathi Highlands** (Refuge Pointe) & **STV** (Rebel Camp) |
| **Phase 3 (Levels 40–52)** | • **Badlands** (Kargath Outpost)<br>• **Feralas** (Camp Mojache)<br>• **Tanaris** (Gadgetzan & Zul'Farrak)<br>• **The Hinterlands** (Revantusk Village & Jintha'Alor) | • **Feralas** (Feathermoon Stronghold)<br>• **Tanaris** (Gadgetzan & Zul'Farrak)<br>• **The Hinterlands** (Aerie Peak & Jintha'Alor)<br>• **Searing Gorge** (Thorium Point) |
| **Phase 4 (Levels 52–60)** | • **Felwood** (Bloodvenom Post & Timbermaw Hold)<br>• **Un'Goro Crater** (Marshal's Refuge)<br>• **WPL / EPL** (The Bulwark & Light's Hope Chapel)<br>• **Winterspring** (Everlook) | • **Felwood** (Emerald Sanctuary) & **Un'Goro Crater**<br>• **Western Plaguelands** (Chillwind Camp)<br>• **Eastern Plaguelands** (Light's Hope) & **Burning Steppes** (Morgan's Vigil)<br>• **Winterspring** (Everlook & Starfall Village) |

---

## Complete Guide to the Cross-Faction Skyborne Race

Introduced in **World of Warcraft: Forever**, the **Skyborne** are an agile, high-altitude race playable on **both Horde and Alliance**.

### Automatic Faction Detection
In `Engine/Profile.lua`, `HFG:GetPlayerRace()` inspects both `UnitRace("player")` and `UnitFactionGroup("player")`:
* Horde Skyborne automatically load `SKYBORNE_HORDE` (`Modules/Races/Horde/SkyborneHorde.lua`).
* Alliance Skyborne automatically load `SKYBORNE_ALLIANCE` (`Modules/Races/Alliance/SkyborneAlliance.lua`).

### Skyborne Class & Specialization Matrix

| Class | Horde Skyborne | Alliance Skyborne | Supported Specializations |
| :--- | :---: | :---: | :--- |
| **Warrior** | ✅ Yes | ✅ Yes | Protection (Tank), Arms (2H DPS), Fury (Dual-Wield DPS) |
| **Hunter** | ✅ Yes | ✅ Yes | Beast Mastery, Marksmanship, Survival |
| **Rogue** | ✅ Yes | ✅ Yes | Blade Dance (Tank), Combat (DPS), Assassination (DPS) |
| **Druid** | ✅ Yes | ✅ Yes | Feral Bear (Tank), Feral Cat (DPS), Restoration (Healer), Balance (DPS) |
| **Shaman** | ✅ **Horde Only** | ❌ No | Enhancement (Way of Earth Tank), Enhancement (DPS), Elemental (DPS), Restoration (Healer) |
| **Mage** | ❌ No | ✅ **Alliance Only** | Frost (Control/AoE DPS), Fire (Ignite DPS), Arcane (Burst DPS) |

### Skyborne Racial Abilities & Tactical Synergies

* **Aerial Glide / Featherfall (Active Racial):**
  * Slows falling speed and projects you forward through the air, completely negating lethal fall damage.
  * **Tactical Usage:** Essential for vertical dungeon shortcuts (Wailing Caverns cliffs, Gnomeregan clean-room drops, Maraudon waterfalls, Upper Blackrock Spire balcony drops) and recovering immediately from boss knockbacks.
* **Gale Gust / Wind Surge (Active Racial):**
  * Releases a concussive blast of wind that slows or pushes back nearby enemies and grants a brief burst of movement speed.
  * **Tactical Usage:**
    * **Tanks (Warrior / Bear / Rogue / Shaman):** Use Gale Gust to kite enraged melee packs when your healer is low on mana, then Charge or Feral Charge right back in.
    * **Healers (Resto Druid / Resto Shaman):** Push loose melee adds off yourself immediately without stopping your heal cadence.
    * **Ranged & Casters (Hunter / Mage / Balance / Elemental):** Create instant deadzone separation or pair with Frost Nova / Wing Clip for effortless kiting.
* **Altitude Acclimation / Gust Ward (Passive):**
  * Increases Nature/Frost resistance and slightly boosts Dodge/Agility avoidance against physical strikes.
* **Keen Eyesight (Passive):**
  * Enhances ranged/spell precision and gathering awareness across elevated terrain.

---

## Essential Inventory Bag Quests (Levels 1–40)

Inventory space is the single biggest bottleneck while leveling. The **Bag Quest Engine** (`Modules/Quests/BagQuests.lua`) dynamically surfaces all guaranteed starting zone 6-slot bag quests and high-value 8- to 14-slot bag upgrades filtered for your active race, faction, and class:

### 1. Starting Zone 6-Slot Bag Quests (Levels 1–10)

| Quest Name | Eligible Race(s) | Level | Zone | Quest Starter | Reward |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Book Return** | Human | 1 | Elwynn Forest | Marshal Dughan | 6-Slot Bag |
| **Grund and Gozwin** | Dwarf, Gnome, Skyborne (Alliance) | 1 | Dun Morogh | Anvilmar | 6-Slot Bag |
| **Soft Saber Pelts** | Night Elf | 1 | Teldrassil | Aldria | 6-Slot Bag |
| **Sticks and Bones** | Undead | 1 | Tirisfal Glades | Eleanor Shackleton | 6-Slot Bag |
| **Carry Your Weight** | Orc, Troll | 1 | Durotar | Furl Scornbrow | 6-Slot Bag |
| **Grace of An'she and Mu'sha** | Tauren | 1 | Mulgore | Red Cloud Mesa | 6-Slot Bag |
| **The Problem With Prideclaws** | Skyborne (Horde) | 1 | Zephras Isle | Shen'dar Highlands | 6-Slot Bag |

### 2. Early & Mid-Level Bag Upgrades (Levels 10–40)

| Quest Name | Faction / Class | Level | Zone | Reward Item | Capacity |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **Poor Old Blanchy** | Alliance | 10 | Westfall | Old Blanchy's Feed Pouch | **8-Slot** |
| **Captain Sander's Hidden Treasure** | Alliance | 14 | Westfall | Captain Sander's Booty Bag | **8-Slot** |
| **Deviate Hides** | Both | 17 | The Barrens | Deviate Hide Pack | **10-Slot** |
| **The Binding** | Warlock | 20 | The Barrens | Small Soul Pouch | **12-Slot** |
| **Spidersilk Pouch Task** | Horde | 23 | Stonetalon / Ashenvale | Spidersilk Pouch | **12-Slot** |
| **The Platinum Discs** | Both | 40 | Uldaman | Thawpelt Sack | **14-Slot** |

