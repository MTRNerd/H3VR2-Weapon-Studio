# H3VR2 Weapon Studio

A Windows app that turns your 3D models (`.glb` files) into ready-to-use **`.h3mod`** mods for H3VR2—no Python required.

## 1. Download and Open It
1. Click **Releases** on the right side of this GitHub page.
2. Download the `.zip` file for Windows.
3. **Unzip the whole folder first.** Right-click the `.zip` file and click **Extract All...** (it will not run from inside the zip preview).
4. Open the unzipped `H3VR2-Weapon-Studio` folder and double-click **`H3VR2-Weapon-Studio.exe`**.
   - **Keep all the other files and folders next to the `.exe`.** If you move the `.exe` out by itself, it will break.
   - **Leave the black text window open.** It runs behind the scenes; closing it closes the app.
   - **Stay connected to the internet** when opening the app so the 3D viewer can load.

## 2. First-Time Setup (Left Side: "Tools & Pack Setup")
Before building a mod, point the app to three spots using the **Browse** buttons:
1. **[H3VR2-Mod-Manager tools dir](https://github.com/faulteatscabages/H3VR2-Mod-Manager/tree/main)** — Your mod manager's `.../tools/weapon-builder/tools` folder (the toolbox that packs the mod).
2. **footlong.base.hdog (your Quest copy)** — Your copy of the game's base file so the app can copy real weapon/ammo setups.
3. **Output folder (.h3mod export)** — Wherever you want your finished `.h3mod` files saved.

When all three are filled in, click **Scan .hdog Bases & Ammo**. *(This lets the app read real base items and ammo keys from your game file.)*

## 3. Pick What You're Making (Top Bar)
Click one of the five modes across the top:
- **Firearm** — Guns (pistols, revolvers, SMGs, rifles, shotguns).
- **Blade** — Swords, knives, and sharp melee weapons.
- **Energy** — Glowing energy blades / lightsabers (unlocks **Energy Blade Settings** on the bottom left for blade length, radius, color, and glow).
- **Blunt** — Bats, hammers, clubs, and other blunt melee weapons.
- **Rounds** — Custom ammo (jumps to the **Custom Rounds Builder** view—see Step 7).

## 4. Pick a Base Blueprint (Left Side: "Weapon Info")
1. Type a **Mod ID** (internal name, no spaces) and a **Display Name** (what shows up in-game).
2. Pick a **Weapon Base / Action Type** (like *Semi-Auto Pistol*, *Pump-Action Shotgun*, or *Blade / Sword / Knife*).
3. Click **Find Matching Base in .hdog** (or **Pick** next to **Base ItemDef**). Think of the *Base ItemDef* as the existing in-game item whose behaviors your custom weapon borrows.
4. *(Optional)* Click **Inspect Base Bones / Anchors** to peek at where parts attach on that base item. If **Fill Hints** shows up, you can click it to auto-fill common spots.
5. Adjust **Length (m)**, **Mass (g)**, **Forward Axis / Up Axis**, **Spawner Folder**, or **Emission Boost** (for glowing parts) if needed. You can leave the more technical boxes (like *Host Mesh GO*, *Hide Mounts*, or *Slab Colliders*) at their defaults unless a specific weapon needs them.

## 5. Add & Line Up Your 3D Model (Middle & Right Sides)
1. Under **Part / GLB Slots** (left side), select a slot and click **Load**—or just **drag and drop a `.glb` file** straight onto the 3D window in the middle.
   - Click **+ Add** under the slot list if you want to create extra custom slots (for example, a `Bolt`).
2. Move and rotate your parts so they line up cleanly with the **Anchors & Fit Planes** (each grid square is **10 cm / 0.1 m**).
   - **W** — Move
   - **E** — Rotate
   - **R** — Scale (resize)
   - **Q** — Switch between World and Local space (**Space: World (Q)**)
   - **F** — Focus the camera on what you selected (**Reset Cam** zooms back out)
3. Use the **Selection Inspector** (top right) to type exact numbers for **Position (m)**, **Rotation (deg)**, and **Scale**, or click **Reset Transform** / **Toggle Visible**.

## 6. Save & Build Your Mod
- Click **Save** (top right) to save your project so you can pick up where you left off later with **Open**.
- When everything looks lined up, click **Build .h3mod** (top right) or **Build & Export .h3mod** (right panel).
- Watch the **Build & Export Console** on the right:
  - It prints live progress (and any errors if something fails).
  - Once finished, check the three preview images right underneath: **Fit & Colliders (`_fit.png`)**, **Spawner Sprite**, and **Item Icon**.
  - Click **Open Output** to jump straight to your new `.h3mod` file, then load it with H3VR2-Mod-Manager.

*(Note: Beginners can ignore the **Code / JSON Preview** box in the bottom right—the `weapons.py`, `mod.json`, and `project.json` tabs are just there if you want to copy or export the raw config files.)*

## 7. Making Custom Ammo ("Rounds" Mode)
1. Make sure you already clicked **Scan .hdog Bases & Ammo** in Step 2.
2. Click **Rounds** in the top bar.
3. Click **+ Add Round**.
4. Pick real round/projectile base keys from the scanned lists, and click **Inspect Fields** on your round to double-check its settings.
5. Click **Build Rounds .h3mod**.

## Quick Fixes
- **"Windows protected your PC" popup:** Small indie apps do not have a paid digital certificate, so Windows sometimes warns you. Only bypass it if you downloaded the `.zip` directly from this GitHub page and trust it.
- **App closes immediately or says a file is missing:** Make sure you unzipped the *entire* folder first and kept `H3VR2-Weapon-Studio.exe` next to all its other files.
- **The 3D viewport is blank:** Check your internet connection—the 3D viewer loads Three.js from the web when it starts.
- **A build fails:** Copy the error message from the **Build & Export Console** (or the black text window) and post it under the **Issues** tab. *(Remember to remove personal details—like your Windows username in file paths—before posting logs or screenshots.)*
