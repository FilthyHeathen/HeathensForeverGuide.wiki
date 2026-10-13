# Heuristic Role & Spec Resolver

In Classic World of Warcraft, characters do not have a rigid modern "Specialization Role Flag" until deep talent points are spent—and hybrid classes frequently swap roles simply by changing their active buffs or weapons.

To solve this, **Heathen's Forever Guide** implements an intelligent multi-stage heuristic resolver in `Engine/Profile.lua`: **`HFG:DetectPlayerRoleAndSpec()`**.

---

## How `HFG:DetectPlayerRoleAndSpec()` Works

When no manual override is active, the engine evaluates four layers of live character state in priority order:

```
┌──────────────────────────────────────────────────────────┐
│ 1. Active Signature Class Auras (AuraUtil / UnitBuff)    │
└────────────────────────────┬─────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 2. Equipped Main-Hand / Off-Hand Gear (Slots 16 & 17)    │
└────────────────────────────┬─────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 3. Classic Talent Tree Point Tally (GetTalentTabInfo)    │
└────────────────────────────┬─────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 4. Low-Level Tiebreakers (Levels 1–9 Default Mode)       │
└──────────────────────────────────────────────────────────┘
```

---

### Stage 1: Active Aura Fingerprinting (`AuraUtil`)

The resolver first checks your active buffs using `AuraUtil.FindAuraByName` (with fallbacks to `C_UnitAuras.GetBuffDataByIndex` and `UnitBuff`). If an unmistakable role-defining aura is active, it locks onto that specialization immediately:

| Class | Active Buff / Aura | Resolved Spec | Resolved Role |
| :--- | :--- | :--- | :--- |
| **Paladin** | `Righteous Fury` | `PROTECTION` | `TANK` |
| **Paladin** | `Sanctity Aura` | `RETRIBUTION` | `DPS` |
| **Druid** | `Bear Form` / `Dire Bear Form` | `FERAL_BEAR` | `TANK` |
| **Druid** | `Cat Form` | `FERAL_CAT` | `DPS` |
| **Druid** | `Moonkin Form` | `BALANCE` | `DPS` |
| **Shaman** | `Way of Earth` / `Rockbiter Weapon` *(+ Shield)* | `WARDEN_TANK` | `TANK` |
| **Priest** | `Shadowform` | `SHADOW` | `DPS` |
| **Warlock** | `Metamorphosis` | `METAMORPHOSIS` | `TANK` |
| **Rogue** | `Blade Dance` | `BLADE_DANCE` | `TANK` |
| **Hunter** | `Trueshot Aura` | `MARKSMANSHIP` | `DPS` |

---

### Stage 2: Equipped Weapon & Shield Inspection (Slots 16 & 17)

Next, the resolver inspects your equipped **Main-Hand (`slot 16`)** and **Off-Hand (`slot 17`)** via `GetInventoryItemID("player", slot)` and `C_Item.GetItemInfoInstant`:

* **Two-Handed Weapon (`INVTYPE_2HWEAPON`):**
  * **Paladin:** Resolves to **Retribution (`DPS`)** (unless `Righteous Fury` is active).
  * **Warrior:** Resolves to **Arms (`DPS`)** (or **Fury (`DPS`)** if Tab 2 has more talent points).
  * **Shaman:** Resolves to **Enhancement (`DPS`)**.
* **Dual-Wielding (`INVTYPE_WEAPON` / `INVTYPE_WEAPONOFFHAND` in Slot 17):**
  * **Warrior:** Resolves to **Fury (`DPS`)**.
* **Shield Equipped (`INVTYPE_SHIELD` in Slot 17):**
  * **Paladin:** Checks if Holy talents (`Tab 1 >= 10 points`) dominate $\rightarrow$ **Holy (`HEALER`)**; otherwise resolves to **Protection (`TANK`)**.
  * **Warrior:** Resolves to **Protection (`TANK`)**.
  * **Shaman:** Resolves to **Enhancement Tank (`TANK`)** when in tank guide mode or buffed with Rockbiter/Way of Earth.

---

### Stage 3: Talent Tree Point Distribution (`GetTalentTabInfo`)

For characters at Level 10+, the resolver tallies spent talent points across **Tab 1**, **Tab 2**, and **Tab 3** using `GetNumTalentTabs()` and `GetTalentTabInfo(t)`:

* **Paladin:** Tab 1 $\rightarrow$ `HOLY` (`HEALER`), Tab 2 $\rightarrow$ `PROTECTION` (`TANK`), Tab 3 $\rightarrow$ `RETRIBUTION` (`DPS`).
* **Warrior:** Tab 1 $\rightarrow$ `ARMS` (`DPS`), Tab 2 $\rightarrow$ `FURY` (`DPS`), Tab 3 $\rightarrow$ `PROTECTION` (`TANK`).
* **Druid:** Tab 1 $\rightarrow$ `BALANCE` (`DPS`), Tab 2 $\rightarrow$ `FERAL_BEAR` / `FERAL_CAT`, Tab 3 $\rightarrow$ `RESTORATION` (`HEALER`).
* **Priest:** Tab 1/2 $\rightarrow$ `HOLY_DISC` (`HEALER`), Tab 3 $\rightarrow$ `SHADOW` (`DPS`).
* **Mage:** Tab 1 $\rightarrow$ `ARCANE`, Tab 2 $\rightarrow$ `FIRE`, Tab 3 $\rightarrow$ `FROST`.
* **Warlock:** Tab 1 $\rightarrow$ `AFFLICTION`, Tab 2 $\rightarrow$ `METAMORPHOSIS`, Tab 3 $\rightarrow$ `DESTRUCTION`.
* **Rogue:** Tab 1 $\rightarrow$ `ASSASSINATION`, Tab 2 $\rightarrow$ `COMBAT_DPS`.
* **Hunter:** Tab 1 $\rightarrow$ `BEAST_MASTERY`, Tab 2 $\rightarrow$ `MARKSMANSHIP`, Tab 3 $\rightarrow$ `SURVIVAL`.

---

### Stage 4: Low-Level Tiebreakers (Levels 1–9)

Characters between **Levels 1 and 9** have no talent points yet and often swap between starting 1H/Shield and 2H weapons:
* If a 2H weapon is equipped, Paladins and Warriors dynamically switch to their 2H DPS guide (`RETRIBUTION` / `ARMS`).
* Otherwise, when `HFG_CharDB.tankGuideMode` is enabled (`true` by default), tank-capable classes default to their signature Tank spec (`PROTECTION`, `FERAL_BEAR`, `WARDEN_TANK`, `METAMORPHOSIS`, `BLADE_DANCE`).

---

## Real-Time Event Updates vs. Manual Overrides

* **Live Auto-Detection Updates:** While `HFG_CharDB.overrideSpec` is `nil`, the addon listens to `UNIT_INVENTORY_CHANGED`, `UNIT_AURA`, and `CHARACTER_POINTS_CHANGED`. Swapping from a 2H sword to a Sword & Board or casting *Righteous Fury* updates the open guide window in real time!
* **Strict Manual Override Priority:** The moment you select a Class or Specialization from the top UI dropdown bar, your choice is saved in `HFG_CharDB.overrideClass` / `HFG_CharDB.overrideSpec`. Automatic detection will **never** overwrite your manual dropdown selection until you click the **"Detect Player"** button.
