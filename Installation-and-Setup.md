# Getting Started & Installation

**Heathen's Forever Guide** is compatible with the **World of Warcraft: Forever** client (`Interface: 16001`) and requires zero external libraries or dependencies.

---

## Method 1: Install via GitHub Releases (Recommended)

Always download the packaged **`HeathensForeverGuide.zip`** from the **[Official GitHub Releases Page](https://github.com/FilthyHeathen/HeathensForeverGuide/releases)** rather than using GitHub's green *"Code -> Download ZIP"* button.

1. Go to **[Releases](https://github.com/FilthyHeathen/HeathensForeverGuide/releases/latest)** and download **`HeathensForeverGuide.zip`**.
2. Extract the archive directly into your World of Warcraft AddOns directory:
   ```text
   World of Warcraft\_classic_\Interface\AddOns\
   ```
   *(Or `World of Warcraft\Interface\AddOns\` depending on your WoW Forever client root folder).*
3. Verify that the resulting folder path looks like this:
   ```text
   Interface\AddOns\HeathensForeverGuide\HeathensForeverGuide.toc
   Interface\AddOns\HeathensForeverGuide\Core.lua
   Interface\AddOns\HeathensForeverGuide\UI.lua
   Interface\AddOns\HeathensForeverGuide\Engine\
   Interface\AddOns\HeathensForeverGuide\Modules\
   ```

---

## Method 2: Install via CurseForge or Wago.io

You can download or auto-update **Heathen's Forever Guide** directly from **CurseForge** or **Wago Addons**:

* **CurseForge Page:** [https://www.curseforge.com/wow/addons/heathens-forever-guide](https://www.curseforge.com/wow/addons/heathens-forever-guide)
* **Wago.io Page:** [https://addons.wago.io/addons/heathensforeverguide](https://addons.wago.io/addons/heathensforeverguide)

### Using the Desktop App:
1. Open the **CurseForge App** or **Wago App** (or visit the direct links above).
2. Search for **Heathen's Forever Guide** (Author: `FilthyHeathen`).
3. Click **Install** (Release Channel: `Stable`, Version: `v1.3.0`).
4. The client manager will automatically extract `HeathensForeverGuide` into your `Interface\AddOns\` folder and track future updates.

---

## Common Installation Mistakes & Troubleshooting

### 1. The `-main` Folder Suffix Issue
If you clicked *"Code -> Download ZIP"* on the main GitHub repository page instead of downloading from **Releases**, GitHub names the archive folder `HeathensForeverGuide-main`.

* **Why this breaks in WoW:** The World of Warcraft client requires the addon folder name to match the `.toc` filename **exactly** (`HeathensForeverGuide\HeathensForeverGuide.toc`).
* **Fix:** Rename `HeathensForeverGuide-main` to `HeathensForeverGuide`.

### 2. Double-Nested Folders
Sometimes Windows Explorer extracts a `.zip` into an extra wrapper folder:
* **Incorrect:** `Interface\AddOns\HeathensForeverGuide\HeathensForeverGuide\HeathensForeverGuide.toc`
* **Correct:** `Interface\AddOns\HeathensForeverGuide\HeathensForeverGuide.toc`

### 3. Verifying Addon Enablement on Character Select
1. Launch **World of Warcraft: Forever** and stop at the **Character Selection** screen.
2. Click the **AddOns** button in the bottom-left corner.
3. Confirm **Heathen's Forever Guide** appears in the list and its checkbox is enabled.
4. Ensure **"Load out of date AddOns"** is checked if the server pushes a minor client build bump.
5. Enter the world—you will see the gold confirmation message in your chat frame:
   ```text
   [Heathen's Forever Guide] Loaded v1.3.0. Active: [TANK] Undead (Forsaken) Protection (Tank) (Engineering). Type /hfg to toggle Heathen's Forever Guide.
   ```
