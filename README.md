# H3VR2 Weapon Studio

A Windows app that turns your 3D models (`.glb` files) into ready-to-use **`.h3mod`** mods for H3VR2 — no Python required.

---

## 1. Download and Open It
1. Click **Releases** on the right side of this GitHub page.
2. Download the `.zip` file for Windows.
3. **Unzip the whole folder first.** Right-click the `.zip` file and click **Extract All...** (it will not run from inside the zip preview).
4. Open the unzipped `H3VR2-Weapon-Studio` folder and double-click **`H3VR2-Weapon-Studio.exe`**.
   - **Keep all the other files and folders next to the `.exe`.** Moving the `.exe` out by itself breaks it.
   - **Leave the black text window open.** It runs behind the scenes; closing it closes the app.
   - **Stay connected to the internet** when opening the app so the 3D viewer can load Three.js.

---

## 2. How to Get `footlong.base.hdog` Off Your Quest Headset

Before building a mod, the app needs **your own personal copy** of `footlong.base.hdog` from your headset.

> **Important:** `footlong.base.hdog` is copyrighted game data from your own copy of H3VR2. **Never** upload it to GitHub or share a public link to it.

### Method A: USB-C Cable + PC (Easiest)
1. Plug your Meta Quest headset into your Windows PC with a USB-C data cable.
2. Put on the headset and click **Allow** when it asks to allow USB access to files.
3. On your PC, open **File Explorer** -> **This PC** -> your Quest headset -> **Internal shared storage**.
4. Look inside the H3VR2 game folder (check **H3VR2-Mod-Manager**'s instructions for the exact folder path on your version — Quest apps normally keep data under `Android/data/<game-package>/...` or `Android/obb/<game-package>/...`).
5. Copy **`footlong.base.hdog`** into a safe folder on your PC (for example, `Documents\H3VR2-Files\`).

### Method B: SideQuest (If Windows Hides `Android/data`)
Some newer Quest software versions hide `Android/data` from regular Windows File Explorer.
1. Enable Developer Mode on your Quest and connect it to **SideQuest** on your PC.
2. Click the **Manage files on the headset** (folder) icon inside SideQuest.
3. Navigate to your H3VR2 data folder, find **`footlong.base.hdog`**, and download/save it to your PC.

### Can You Use Google Drive?
**Yes — with two quick rules:**
1. **Copy it out first:** The Quest web browser usually cannot browse straight inside `Android/data/` to upload a file directly. Copy `footlong.base.hdog` to your PC (Method A or B) *or* move a copy to your headset's `Download/` folder first using a Quest file manager, **then** upload it at `drive.google.com`.
2. **Keep it strictly PRIVATE ("Restricted"):** Only use Google Drive to back up the file for yourself or move it between your own devices. **Never** set it to "Anyone with the link." *(If Google Drive shows a "can't scan large file for viruses" message when downloading your own backup, that's normal for large files.)*

---

## 3. First-Time Setup (Left Side: "Tools & Pack Setup")
Use the **Browse** buttons to point the app to three spots:
1. **[H3VR2-Mod-Manager](https://github.com/faulteatscabages/H3VR2-Mod-Manager/tree/main) tools dir** — Your mod manager's `.../tools/weapon-builder/tools` folder.
2. **footlong.base.hdog (your Quest copy)** — The file you copied off your headset in Step 2.
3. **Output folder (.h3mod export)** — Where you want finished `.h3mod` files saved.

Then click **Scan .hdog Bases & Ammo** so the app can read real base weapons and ammo keys from your game file.

---

## 4. Pick What You're Making & Choose a Base Blueprint
1. Click a mode in the top bar: **Firearm**, **Blade**, **Energy** (glowing blade settings on bottom left), **Blunt**, or **Rounds** (custom ammo — see Step 9).
2. Under **Weapon Info**:
   - Type a **Mod ID** (no spaces) and a **Display Name**.
   - Pick a **Weapon Base / Action Type** (like *Semi-Auto Pistol*, *Pump-Action Shotgun*, *Bolt-Action Rifle*, or *Blade / Sword / Knife*).
   - Click **Find Matching Base in .hdog** (or **Pick** next to **Base ItemDef**) to pick the in-game blueprint your mod clones.
   - Click **Inspect Base Bones / Anchors** to see the base item's renderable parts plus exact `[X, Y, Z]` hints for grip and magwell. If **Fill Hints** appears, click it to auto-fill common spots.
   - Adjust **Length (m)**, **Mass (g)**, **Forward Axis / Up Axis**, **Spawner Folder**, or **Emission Boost** if needed.

---

## 5. Add & Line Up Your 3D Models (`.glb`)
1. Under **Part / GLB Slots** (left side), click **Load** on a slot — or **drag and drop a `.glb` file** straight onto the 3D window.
   - Optional moving parts included: **Trigger**, **Mag Release**, **Slide Release**, **Safety / Selector**, **Hammer**, **Charging Handle**, and **Dust Cover / Flap** (click any quick-add button under the slot list, or type your own name and click **+ Add**).
   - *(Tip: To attach separate `.glb` moving parts to matching bones on the base gun, check **Per-slot moving parts (attach to base GOs)** and pick a target bone dropdown under each slot.)*
2. Use the viewport shortcuts (each grid square = **10 cm / 0.1 m**):
   - **W** — Move
   - **E** — Rotate
   - **R** — Scale (resize)
   - **P** — **Set Pivot Mode** (move only the cyan pivot diamond without shifting the mesh!)
   - **Q** — Switch between **World** and **Local** space
   - **F** — Focus camera on selection (**Reset Cam** zooms back out)
3. Line up **Anchors & Fit Planes**:
   - **`grip_model`** (green): Goes roughly in the **middle of your palm** inside the grip handle (dead center left-to-right). Compare against the base gun in `_fit.png` after your first build.
   - **`foregrip_model`** (teal): Optional 2nd-hand support grip spot for rifles, SMGs, and shotguns.
   - **`muzzle_model`** (red): Tip of the barrel where bullets/muzzle flash leave.
   - **`ejection_port`** (yellow): Optional marker showing where shells exit so you can check how far back your slide/bolt opens.

---

## 6. Mag Opening Editor (Where Do the Points Go?)
1. In **Firearm** mode, open **Mag Opening Editor** on the left and check **Show Mag Opening Guide** (or click **Move / Tilt in 3D**).
2. Think of the **amber rectangle** as the **inner edge** of the magwell hole — the empty space the magazine slides through, **not** the wider outer rim.
3. Resize **Width X (m)**, **Front-Back Z (m)**, and **Well Depth (m)** so the wireframe box fits inside your magwell channel (`1 cm = 0.01 m`). Use **W** (Move) and **E** / **Tilt X (deg)** to match the grip angle.
4. **Center vs. Edge for `magwell_model`:**
   - The amber box's move gizmo and white crosshair sit in the **exact middle** of the opening (**Entry Lip** = bottom opening center, **Inside Cavity** = halfway up the well).
   - **Think of the magazine's anchor and the gun's magwell anchor like two magnets that meet when clicked in:** if your base gun puts its magwell anchor in the center, leave **Keep magwell_model centered** checked. If your base gun puts its anchor on an **inner wall/edge** (check the `[X, Y, Z]` printed by **Inspect Base Bones / Anchors**!), **uncheck** it, select `Mag Well` under **Anchors & Fit Planes**, and drag the orange dot onto that matching inner edge.
   - Make sure **MagWell GO Name** is filled in under **Weapon Info** — otherwise the build skips moving the magwell.
   - *Note:* The Mag Opening box is a visual placement guide for the center/anchor point; it does not resize or rotate the base gun's internal trigger collider.

---

## 7. Piece Pivots, Slide/Bolt Travel & Optional Moving Parts
Select any part slot (with a `.glb` loaded) and use **Piece Pivot & Motion** on the right side:

### A. Set the Pivot of Any Piece (Trigger, Hammer, Selector, Releases...)
1. Click **Set Pivot in 3D (P)** (or press **P**). A **cyan diamond + tiny axes** turns active.
2. Drag it with **W** straight onto the **real hinge pin / axle** of that part (for example, the top pin on a trigger, the pivot pin on a hammer, or the rear hinge of a slide release). Your mesh **does not move** while dragging the pivot!
   - Quick buttons: **Center Mesh** snaps the pivot to the center of the part; **Zero** resets it to `(0, 0, 0)`.
   - Toggle **Show Cyan Pivot Markers** in **Action & Moving Parts Tester** on the left to hide/show them anytime.

### B. Set Slide / Bolt Forward & Pulled Back Positions
1. Select your **Slide / Bolt** (or **Charging Handle** / **Pump**) slot.
2. Under **Motion Type**, pick **Slide / Bolt (Linear Forward ↔ Back)** (or click **Auto Preset**).
3. Move the slide/bolt to its normal **closed** spot and click **Set Forward**.
4. Drag the slide/bolt straight back in 3D to its **open / locked-back** spot and click **Set Pulled Back**.
   - The app prints the exact **Stroke distance in mm** and unlocks **Go Forward (0%)**, **Go Back (100%)**, and a smooth **0% ↔ 100% scrub slider**!

### C. Test Hinge Parts (Trigger, Mag Release, Slide Release, Safety, Hammer, Dust Cover)
1. Pick **Hinge / Pivot** (or click **Auto Preset** for instant defaults).
2. Choose **Hinge Axis** (`X Pitch / Pull`, `Y Yaw / Twist`, `Z Roll / Tilt`) and **Active Swing (deg)**.
3. Drag the **0% Rest ↔ 100% Active** slider — or use the quick buttons in **Action & Moving Parts Tester** (**Rack Slide / Bolt**, **Pull Trigger**, **Mag Release**, **Slide Release**, **Safety**, **Hammer**).

> **Important honesty note:** These pivots, travel strokes, and hinge angles are **visual rig & clearance guides** saved inside `project.json` and the **`rig_data.json`** export tab. Clicking **Build .h3mod** automatically snaps every part back to **0% Rest / Forward** so nothing exports stuck open. On the Quest side, individual moving `.glb` slots still follow the base gun's built-in Unity animations/joints when attached via **Per-slot moving parts** (`target_go_pid`).

---

## 8. Save & Build Your Mod
1. Click **Save** (top right) to save your `.project.json` (reload it anytime with **Open**).
2. Click **Build .h3mod** (top right) or **Build & Export .h3mod** (right panel).
3. Watch the **Build & Export Console** and check the three preview images when done: **Fit & Colliders (`_fit.png`)**, **Spawner Sprite**, and **Item Icon**.
4. Click **Open Output** to jump straight to your new `.h3mod` file, then install it with **H3VR2-Mod-Manager**.

*(The bottom-right **Code / JSON Preview** tabs — `weapons.py`, `rig_data.json`, `mod.json`, and `project.json` — let you copy or export raw data anytime.)*

---

## 9. Making Custom Ammo ("Rounds" Mode)
1. Run **Scan .hdog Bases & Ammo** in Step 3 first.
2. Click **Rounds** in the top bar -> **+ Add Round**.
3. Pick real round/projectile donor keys from the dropdown lists, click **Inspect Fields** to verify them, and click **Build Rounds .h3mod**.

---

## 10. Quick Fixes
- **"Windows protected your PC" popup:** Indie apps without a paid digital certificate trigger this sometimes. Only bypass it if you downloaded the `.zip` directly from this GitHub page and trust it.
- **App closes immediately or says a file is missing:** Make sure you unzipped the *entire* folder first and kept `H3VR2-Weapon-Studio.exe` next to `_internal`.
- **The 3D viewport is blank:** Check your internet connection — the viewer loads Three.js from the web when opening.
- **A build fails:** Copy the error from the **Build & Export Console** (or the black text window) and open an **Issue**. *(Remove personal info like your Windows username in file paths before posting logs or screenshots.)*
