# 🦕 M2 – Unity + Blender: VR Scene Expansion & Reflection  
**Folder**: `m2-vr-scene-prototype-unity`  
**Focus**: Rigged model integration, prefab management, and cross-platform VR/AR pipeline using Unity and Blender

⸻

## 🧠 Project Summary  
This project documents the full workflow of importing, rigging, and deploying a **rigged Rhomaleosaurus** model from Blender into Unity for a VR scene — and lays the groundwork for AR expansion using Unity’s AR Foundation. It highlights animation prep, prefab creation, file validation, and key troubleshooting lessons.

⸻

## 🎯 Project Goal  
Build a lifelike underwater VR experience that simulates observing a **prehistoric marine reptile** in motion — with accurate camera placement, realistic animation prep, prefab hierarchy, and future-readiness for AR.

⸻

## 🛠️ Toolchain Overview

- **Blender** – Rigging, weight painting, animation prep  
- **Unity 6.2** – Scene setup, prefab creation, camera/layering  
- **GLB Viewer** – Texture & rig validation  
- **FBX (`.fbx`)** – Primary Unity export format  
- **Prefabs** – Modular hierarchy with editable prefab variants  

⸻

## 🧩 Development Breakdown

### Step 1 – Rigging in Blender  
- Used **Armature system** with mesh + bone selection  
- Applied all transforms (`Ctrl + A`)  
- Verified FBX export settings:  
  - Y-up, Z-forward  
  - Applied Unit Modifiers  
  - Enabled mesh + armature selection  

📦 Final Export:  
`Rhomaleo Weighted UNITY FINAL FIXED.fbx`

---

### Step 2 – Unity Import & Prefab Creation  
- Imported into: `Assets > Models_RHOMA > Rigged`  
- Verified import settings:  
  - Scale: 1.00  
  - Convert Units: On  
  - Generate Colliders: Off  

- Created prefab variant to allow editing without altering original model  

---

### Step 3 – Scene Placement  
Initial prefab placement appeared **invisible** at origin (0,0,0)

💡 **Fix**: Used `Replace with Prefab` from an empty `GameObject` — successfully instantiated model  
📌 Lesson: “Invisible” prefabs may be placed **out of camera view** or under terrain

---

### Step 4 – Reference Validation  
- Opened `rhomaleosaurus_high.glb` for texture/rig comparison  
- Cross-referenced GLB with Unity import for:  
  - Texture smoothness  
  - Proper alignment  
  - Material behavior  

---

### Step 5 – Animation Prep (Deferred)  
Though FBX export included animation strips, Unity required:  
- Animator Controller  
- Timeline setup or manual animation assignment via Rig tab  

➡️ This step was deferred to **Course 3 Module 4 (AR phase)**  

---

## 🛠️ Troubleshooting Log  

Common issues faced:
- 🖊 Stylus issues in Blender (bone extrusion errors)  
- 🍝 FBX import with missing mesh or mislinked bones  
- 🧟‍♂️ Viewer mismatch (wrong preview file cached)  
- 🚫 Unity prefab placement failure  
- 🧱 Static exports (missing mesh due to armature-only selection)

✅ Resolved via:
- Consistent export settings  
- Mesh + Armature selection  
- Prefab replacement methods  
- In-engine testing instead of external viewers  

---

## ✅ Final Outcome

By the end of this module, the following were achieved:

- Rigged dinosaur prefab scaled + positioned correctly  
- VR-ready Unity scene with camera + underwater lighting  
- Clean prefab variant hierarchy  
- Foundation set for **AR deployment in Module 4**  

---

## 🧠 Lessons Learned

- Unity’s prefab system is **powerful but fragile** — maintain hierarchy  
- Blender exports must be tightly controlled (unit scale, transforms, bone axis)  
- Scene placement errors often stem from **camera framing**, not file corruption  
- External preview tools are not substitutes for in-engine tests  
- Stylus input (e.g., touchscreen rigs) may fail during complex rigging  
- Export checklists = time-saving on Unity reimports  

---

## 🚀 Next Steps

- ✅ Build AR scene using Unity’s AR Foundation  
- 🔄 Add animation playback (swim cycle) via Timeline or Animator  
- ✨ Add user interactions: tap, poke, rotate  
- 📹 Use Unity Recorder or **ARKit** for screen recording  
- 🧪 Host A-Frame vs Unity comparison (browser vs engine)

---

## 📁 Folder Contents

- `unity_vrscene_breakdown*.md` → Prefab integration notes  
- `unity_vrscene_troubleshooting*.md` → Detailed rig/import failures  
- `.fbx` files → Final rigged export  
- `.glb` files → Visual reference  
- `Prefabs/` → Prefab variants used in Unity scene  

⸻

🧩 *This project strengthened my understanding of Unity’s quirks, Blender rigging workflows, and how to prepare assets for future XR scalability.*

