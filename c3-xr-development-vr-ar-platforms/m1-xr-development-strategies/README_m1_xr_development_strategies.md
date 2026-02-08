# 🦖 M4 – 3D Viewer with WebXR and A-Frame  
**Folder**: `m4-xr-viewer-aframe`  
**Focus**: Loading, positioning, and animating a 3D creature using A-Frame for WebXR in-browser deployment

⸻

## 🎯 Project Objective  
This scene was originally built to load and view a simple 3D model using A-Frame in a WebXR environment. It evolved into a **deeply layered debugging experience** exploring model topology, animation mixer controls, orbit camera setup, and CORS-based hosting constraints.

By the end, it became a fully interactive, animated 3D viewer featuring a marine reptile model, orbit camera controls, and embedded animation—**all running smoothly in-browser**.

⸻

## 🏗️ Scene Architecture  

The final scene setup included:

- 🌐 WebXR-based A-Frame scene  
- 🟫 Ground plane and reference red cube  
- 💡 Ambient and point lights  
- 🎥 Orbit-enabled camera using `aframe-extras.js`  
- 🐊 A GLB model entity rendered at proper scale and position

This functional scene layout helped debug geometry, animation, and rotation behavior in-browser.

⸻

## 🧪 Technical Debugging & Issues Resolved  

1. ❌ Model Not Appearing  
- **Symptom**: Model entity was loaded but invisible.  
- **Attempts**: Switched between `.gltf` and `.glb`, adjusted transform values, inspected scene.  
- **Root Cause**: Silent **CORS restriction** from loading local models via `file://` protocol.  
- **Fix**: Hosted scene locally using Python:
  ```bash
  python -m http.server


2. 🟣 GLB Model Blocked

Browser showed: Access to fetch at file:///… has been blocked by CORS policy.

Confirmed the need for a local or hosted server.

3. 🐜 Model Appearing as a Dot

Cause:

Microscopic scale

Model spawning behind the camera

Bounding box + pivot origin issues

Fix:

position="0 -2 0.1"
rotation="0 180 0"
scale="0.5 0.5 0.5"

4. 🦴 Flat Fossil Model

Original Rhomaleosaurus model was a flat scan—looked like paper from certain angles.

Unusable for immersive XR.

✅ Switched to Pistosaur_Animated.glb – a fully 3D, rigged, and animated model.

Kept entity ID as "rhomaleosaurus" for code consistency.

5. 🧊 Frozen Animation

Model replaced successfully, but stayed frozen.

Fix: Imported and activated the animation-mixer component to enable GLTF animation.

6. 🔁 Orbit Controls Not Working

Cause: Missing aframe-extras.js and misconfigured entity nesting.

Fix:

Imported aframe-extras.js

Nested camera properly

Linked target to correct entity

⸻

🎬 Final Features

✅ Model: A Pistosaur (marine reptile) rigged to swim
✅ Animation: Idle swim loop triggered automatically
✅ Camera: Orbit rotation with mouse drag
✅ Positioning: Centered model in view, proper scale and orientation
✅ Deployment: Hosted locally via Python for testing
✅ Structure: Clean, modular HTML file organization

⸻

📘 Lessons Learned
Challenge	Lesson
CORS Issues	Always host WebXR scenes locally or on a server.
Flat Models	3D scans are not always usable for real-time XR.
Scene Inspector	A-Frame Inspector is a powerful debug tool.
Pivot Awareness	Invisible origins & bounding boxes affect placement.
Animations	GLTF animations need animation-mixer.
Orbit Controls	Require proper camera nesting and scripts.
Scene Setup	Build test scenes for isolated problem-solving.

⸻

🎓 Professional Outcome

This was my first transition from static assets to interactive prototyping. Every problem solved in this scene sharpened my skills in:

A-Frame architecture

WebXR deployment constraints

Scene debugging workflows

More importantly, it helped me build confidence to move forward into larger XR pipelines and more complex real-time 3D interactions.