# The Macro Vault

The **Macro Vault** tab aggregates macros from your active **Class Specialization**, **Race**, and **Profession**, organizing them into clear role categories:

1. **`|cff33aaff[Defensive / Tank]|r`**
2. **`|cff33ff66[Healing / Mouseover]|r`**
3. **`|cffff5555[Burst / DPS]|r`**
4. **`|cffffcc00[Racial / Utility]|r`**
5. **`|cffffcc00[Profession / Utility]|r`**

---

## One-Click "Save to WoW" Macro Injector

Every macro card in the vault includes two ways to use it:
1. **Save to WoW Button (`HFG:InstallMacro`):**
   * Outside of combat (`not InCombatLockdown()`), clicking **Save to WoW** automatically creates or updates the macro directly inside your character's `/macro` book using `CreateMacro` / `EditMacro`.
   * If your 18 Character-Specific macro slots are full, it automatically falls back to your 36 Account-Wide macro slots.
2. **Highlighted Copy Box:**
   * Clicking inside the editbox automatically highlights the entire macro string (`HighlightText()`) so you can press `Ctrl+C` at any time.

---

## Featured Macro Library

### 1. Defensive & Tanking Macros (`[TANK]`)

#### Paladin: Mouseover / Target-of-Target Judgement Peel
```lua
#showtooltip Judgement
/cast [@mouseover,harm,nodead][harm,nodead][@targettarget,harm,nodead] Judgement
/startattack
```

#### Paladin: Emergency Divine Shield Cancel-Taunt
```lua
#showtooltip Divine Shield
/stopcasting
/cancelaura Divine Shield
/cast Divine Shield
```

#### Warrior: One-Button Defensive Taunt (From Any Stance)
```lua
#showtooltip Taunt
/cast [nostance:2] Defensive Stance
/cast [@mouseover,harm,nodead][harm,nodead] Taunt
/startattack
```

#### Warrior: Sunder Armor + Heroic Strike Queue
```lua
#showtooltip Sunder Armor
/startattack
/cast Sunder Armor
/cast Heroic Strike
```

#### Druid (Feral Bear): Maul + Swipe Cleave
```lua
#showtooltip Swipe
/startattack
/cast Swipe
/cast !Maul
```

#### Shaman (Way of Earth Tank): Mouseover Earth Shock Interrupt / Peel
```lua
#showtooltip Earth Shock
/stopcasting
/cast [@mouseover,harm,nodead][harm,nodead] Earth Shock
```

#### Warlock (Metamorphosis Tank): Mouseover Searing Pain Snap Threat
```lua
#showtooltip Searing Pain
/cast [@mouseover,harm,nodead][harm,nodead] Searing Pain
```

---

### 2. Healing & Mouseover Macros (`[HEAL]`)

#### Paladin (Holy): Mouseover Flash of Light & Cleanse
```lua
#showtooltip Flash of Light
/cast [@mouseover,help,nodead][help,nodead][@player] Flash of Light
```
```lua
#showtooltip Cleanse
/cast [@mouseover,help,nodead][help,nodead][@player] Cleanse
```

#### Priest (Holy / Disc): Mouseover Power Word: Shield & Downranked Heal
```lua
#showtooltip Power Word: Shield
/cast [@mouseover,help,nodead][help,nodead][@player] Power Word: Shield
```
```lua
#showtooltip Heal(Rank 2)
/cast [@mouseover,help,nodead][help,nodead][@player] Heal(Rank 2)
```

#### Druid (Restoration): Instant Nature's Swiftness + Max Healing Touch
```lua
#showtooltip Nature's Swiftness
/stopcasting
/cast Nature's Swiftness
/cast [@mouseover,help,nodead][help,nodead][@player] Healing Touch
```

#### Shaman (Restoration): Mouseover Chain Heal
```lua
#showtooltip Chain Heal
/cast [@mouseover,help,nodead][help,nodead][@player] Chain Heal
```

---

### 3. Burst & DPS Macros (`[DPS]`)

#### Hunter: Feign Death + In-Combat Freezing Trap
```lua
#showtooltip Freezing Trap
/stopattack
/petfollow
/cast Feign Death
/cast Freezing Trap
```

#### Mage: Mouseover Polymorph & Counterspell
```lua
#showtooltip Counterspell
/stopcasting
/cast [@mouseover,harm,nodead][harm,nodead] Counterspell
```

#### Rogue: Cold Blood + 5-Point Eviscerate
```lua
#showtooltip Eviscerate
/cast Cold Blood
/cast Eviscerate
```

---

### 4. Racial & Skyborne Utility Macros

#### Skyborne (Horde & Alliance): Aerial Disengage / Glide Escape
```lua
#showtooltip
/stopcasting
/cast Gale Gust
/cast Aerial Glide
```

#### Undead: Will of the Forsaken Fear Break
```lua
#showtooltip Will of the Forsaken
/stopcasting
/cast Will of the Forsaken
/startattack
```

#### Dwarf: Stoneform Bleed/Poison Cleanse
```lua
#showtooltip Stoneform
/stopcasting
/cast Stoneform
```

#### Tauren: War Stomp AoE Stun Peel
```lua
#showtooltip War Stomp
/stopcasting
/cast War Stomp
```

#### Gnome: Escape Artist Root Break
```lua
#showtooltip Escape Artist
/stopcasting
/cast Escape Artist
```

---

### 5. Engineering & Explosive Macros

#### @cursor Iron / Thorium Grenade Pull
```lua
#showtooltip
/stopcasting
/use [@cursor] Thorium Grenade
/use [@cursor] Iron Grenade
/use [@cursor] Coarse Dynamite
```

#### Instant Goblin Sapper Charge + Target Dummy Emergency
```lua
#showtooltip Goblin Sapper Charge
/use Goblin Sapper Charge
/use Masterwork Target Dummy
/use Advanced Target Dummy
```
