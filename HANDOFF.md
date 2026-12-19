# Handoff brief for Claude (continuing on Ismaiel's PC)

You are picking up a project started in another Claude session on the PC named **AHMED** (2026-12-19). The user is modelling their **real apartment in Blender** and is building the **reception & kitchen in real life right now**, so that area is the priority and accuracy matters.

Read this whole file, then [CHECKPOINTS.md](CHECKPOINTS.md) and [checkpoints/001-base-apartment/README.md](checkpoints/001-base-apartment/README.md).

---

## Part 1 — Set up this PC

Windows, PowerShell 5.1. Do these in order and check each one.

1. **Git**: check `git --version`. If missing: `winget install --id Git.Git -e --source winget` (a Windows admin prompt appears; the user must click Yes). New shells may not see it on PATH yet; the exe is `C:\Program Files\Git\cmd\git.exe`.
2. **GitHub CLI**: `winget install --id GitHub.cli -e --source winget`. If `gh` isn't on PATH, it's under `%LOCALAPPDATA%\Microsoft\WinGet\Packages\GitHub.cli_*\bin\gh.exe`.
3. **Sign in to GitHub**: run `gh auth login --hostname github.com --git-protocol https --web` in the background, read the one-time code from its output and give it to the user to enter at https://github.com/login/device. Never handle their password. Account: **mu7amed-adell**. Then `gh auth setup-git`.
4. **Clone the repo** (private): `gh repo clone mu7amed-adell/HamoudyLolasHome` into a folder the user chooses, and move the session there.
5. **Git identity for this repo only**: `git config user.name "Ahmed"` and `git config user.email "ahmed@hamoudylolashome.local"` (placeholder on purpose — the user's real email stays out of commits).
6. **Blender**: the AHMED PC has Blender 4.5. Install Blender on this PC if needed.
7. **Blender MCP add-on** (community project, github.com/ahujasid/blender-mcp): download `addon.py`, install it in Blender (Edit → Preferences → Add-ons → Install from disk), enable it, then in the 3D viewport press **N** → **MCP for Blender** tab → **Connect** (listens on `localhost:9876`).
8. **uv** (runs the MCP server): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"` → installs to `%USERPROFILE%\.local\bin`.
   - Gotcha seen on AHMED: uv's default Python 3.15 failed with *"Missing expected target directory for Python minor version link"*. Fix: pin Python 3.12 (`uv python install 3.12`).
9. **Register the MCP server with Claude Code** (user scope, in `%USERPROFILE%\.claude.json` → `mcpServers`; back the file up first):
   ```json
   "blender": { "type": "stdio", "command": "C:\\Users\\<user>\\.local\\bin\\uvx.exe", "args": ["--python", "3.12", "blender-mcp"], "env": {} }
   ```
   Then the user starts a **new session** so the `mcp__blender__*` tools load. Test with `get_scene_info` / `look`.
10. Open `Apartment.blend` from the cloned repo in Blender, and check the scene matches checkpoint 001's pictures.

---

## Part 2 — What has been done so far

**Sources the user provided** (not in the repo; ask the user to share them again if needed):
- An architect's PDF (27 pages, Arabic labels). **Page 18** is the dimensioned architectural plan used for all measurements; page 19 is the furnished render; page 22 furniture with dimensions; 23 sanitary; 24 ceramics; 25 gypsum & lighting; 26 electrical. Stated net floor area **117.1 m²**.
- The developer's brochure floor plan (photo). It is the architect's plan **rotated 90°**: brochure 01 = Reception, 02 = Balcony, 03 = hallway, 04 = Kitchen, 05 = Bathroom, 06 = Master Bedroom, 07 = Master Bathroom, 08 = "Dressing Room" in our model, 09 = Bedroom, 10 = Bedroom Balcony, 11 = Living Room.
- Site photos: grey HDF laminate in the bedrooms; the bedroom has a glass door to a balcony with a metal railing; the reception has two **arched** sliding windows, light large-format floor tiles, a decorative cornice, and a balcony door.

**User decisions (follow these):**
- English names only — nothing in Arabic.
- No furniture unless asked. Basic shell at real measurements, then step by step.
- Each room is its own independent collection; **Reception and Kitchen are one room**.
- Git checkpoint after each finished step (see Part 4).

**Built (checkpoint 001, all in `Apartment.blend`):**
- 9 rooms under collection **Home**: Reception & Kitchen (45.3 m², includes hallway and entrance), Living Room (12.4), Bedroom (4.3×3.6 = 15.5), Bedroom Balcony (1.4×3.6 = 5.0), Master Bedroom (19.8, L-shaped), Master Bathroom (4.3), Bathroom (5.9), Balcony (3.5, off reception), Dressing Room (2.7, off master). Total 114.4 m² (the bedroom/balcony split put a 0.2 m wall where floor was), vs 117.1 m² on the plan.
- Walls 2.8 m high (assumed). Door openings 2.1 m (no door leaves yet).
- Windows: 2 **arched** reception windows (sliding sash 0.3–2.05 m, arch to 2.45 m — heights estimated from a photo), Living, Bathroom, Master Bathroom, 2 Master Bedroom windows. White aluminium frames.
- Bedroom ↔ Bedroom Balcony: 1.4 m glass sliding door; balcony front = 0.4 m low wall + 3-rail metal railing.
- Floors: **HDF Grey Oak** (procedural planks 1.2 × 0.19 m) in Living, Bedroom, Master Bedroom; **Porcelain Tile 60x60** (size estimated) in Reception & Kitchen; plain colours elsewhere.
- The default cube was deleted; default light and camera kept.

---

## Part 3 — How the model is built (to edit it safely)

- **Plan coordinates**: metres, x to the right, y **downward**, measured from the top-left outer corner of page 18; values are the **interior faces** of walls. Convert to Blender with `X = x − 6.4`, `Y = −(y − 6.7)`, Z up. Scale on page 18 was ~104 px/m (checked against the 8.4, 5.9 and 3.6 m dimensions).
- **Each room** = collection named after the room, containing: an Empty with the room's name at the room centre (parent of everything), `<Room> Floor` (ngon), `<Room> Walls`, `<Room> Label` (text), plus windows/railings. Mesh origins sit at the room centre.
- **Walls**: each room's outline extruded to 2.8 m and thickened **0.1 m outward** (Solidify, then baked). Two neighbouring rooms therefore make a 0.2 m wall. Exterior walls are only 0.1 m (simplification).
- **Openings** are Boolean differences with temporary box/prism cutters, then baked into the mesh (modifiers applied via `bpy.data.meshes.new_from_object` on the evaluated object) — no live modifiers remain.
- Key interior coordinates (plan metres): Reception outline `(0.2,0.2) (8.6,0.2) (8.6,1.4) (7.2,1.4) (7.2,1.6) (9.85,1.6) (9.85,3.6) (10.65,3.6) (10.65,4.7) (7.3,4.7) (7.3,7.0) (8.6,7.0) (8.6,8.05) (6.1,8.05) (6.1,4.3) (0.2,4.3)`. Kitchen part ≈ x 7.2–9.85, y 1.6–4.7 plus a nook x 9.85–10.65, y 3.6–4.7. Main entrance: right wall x 8.6, y 0.45–1.35. Reception windows on left wall x 0.2: y 0.6–2.2 and 2.65–4.15.
- **Blender MCP tips**: find shader nodes by type (`n.type == "BSDF_PRINCIPLED"`), not by name; use `look` (shading `material`, mode `angles`) to check work; `look` images are saved under the session's `tool-results` folder — copy them from there for checkpoint images.

---

## Part 4 — Checkpoint routine (the user asked for this)

After each finished step:
1. Save `Apartment.blend` in Blender.
2. Create `checkpoints/NNN-short-slug/README.md`: title, date, short **What changed** list, and an **Images** table showing the pictures; put the images in that folder.
3. Add a row to the table in `CHECKPOINTS.md`.
4. Commit `Apartment.blend` + the folder + `CHECKPOINTS.md` with message `Checkpoint NNN: <title>` and the line `Co-Authored-By: Claude …`. In PowerShell 5.1, pass the message via a file (`git commit -F msg.txt`) — piping a here-string to `-F -` failed.
5. `git push` to `origin main`.

`.gitignore` already excludes Blender backups (`*.blend1` etc.).

---

## Part 5 — Open questions and next steps

**Ask the user:**
- Is the "Dressing Room" (brochure 08) really a balcony? The brochure shows a railing; the architect drew a closed room.
- Real ceiling height, window heights and tile size (currently estimates).
- The brochure shows the reception's window wall slightly curved outward; it's modelled straight.

**Next (user's priority = reception & kitchen):** the last open question was what to add first — e.g. kitchen cabinets & counters, the ceiling & decorative cornice (seen in the reception photo), the balcony door, lighting. For construction-critical items, ask for real measurements rather than guessing.
