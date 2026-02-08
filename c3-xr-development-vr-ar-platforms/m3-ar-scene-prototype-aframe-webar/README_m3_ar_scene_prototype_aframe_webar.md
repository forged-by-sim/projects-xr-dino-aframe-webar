# 🦖 M3 - WebXR AR Dino Prototype  
**Repo Folder**: `m3-ar-scene-prototype-aframe-webar`  
**Project Type**: Spatial Interaction + Marker-less AR  
**Tools Used**: Blender · A-Frame · JavaScript · MyWebAR  
**Platform**: WebXR · Android · iOS · Desktop  

⸻

## 🎯 Project Overview

This project showcases an end-to-end WebXR pipeline using a rigged *Rhomaleosaurus* model and **marker-less augmented reality**. The final scene deploys directly to mobile browsers (no app or printed marker required) and includes both:

- 🌀 A **WebXR Viewer** for museum-style model exploration
- 📱 A **Marker-less AR Scene** with real-time floating animation

The experience demonstrates the power of lightweight XR tools to deliver immersive, animated content across browsers and devices.

---

## 🔁 XR Development Pipeline

| Stage | Description |
|-------|-------------|
| 🦴 Blender Rigging | Skeleton and animation applied to *Rhomaleosaurus*, exported as `.glb` + `.fbx` |
| 🧱 A-Frame Viewer | WebXR viewer using `animation-mixer`, `ar-shadows.js`, lighting, and orbit controls |
| ⚙️ Unity Experiments | Tested AR Foundation + WebXR workflows (ultimately pivoted away) |
| 🧪 Python LAN Server | Initial local WebXR testing via local network (firewall-blocked) |
| 🌐 MyWebAR Deployment | Final marker-less AR publishing with mobile support and QR code access |

---

## 🧪 Key Interactions

- Walk around the animated model in AR space
- View it from different angles using your mobile camera
- Observe scale, motion, and silhouette from real-world perspective
- Orbit the model in the WebXR viewer like a digital museum exhibit

---

## 🗂️ Folder Structure

```
m3-ar-scene-prototype-aframe-webar/
├── models/                        # Rigged model files (.glb, .fbx)
├── model-viewer/                 # JavaScript: animation, shadows, background, viewer logic
├── ar-task-breakdown-troubleshooting/  # A-Frame + Unity debug logs & breakdowns
├── summaries-for-aframe/        # Design notes, positioning logic, fullscreen toggles, etc.
├── archive/                      # HTML prototypes, early viewer versions, alt dino (Triceratops)
│   ├── earlier prototypes/
│   └── triceratops-model/
├── aframe_webar_dino_reflection.md      # Written reflection on design and lessons
├── README_m3_ar-scene-prototype-aframe-webar.md      # ✅ You are here
├── index5.html / index5_ar.html         # Final viewer + AR scenes
├── *.mp4 / *.png                         # Demo media, QR codes, test recordings
```

---

## 🔍 Troubleshooting Highlights

- Unity animation did not reliably transfer to mobile builds
- WebXR `.usdz` not supported natively on iOS (Safari workarounds required)
- Python LAN testing blocked by firewall — pivoted to hosted deployment
- Multiple `.html` scenes were tested and versioned (`index1.html` to `index5_ar.html`)
- Final success came through **MyWebAR**, which preserved both animation and marker-less placement

📝 See full logs in:  
`ar-task-breakdown-troubleshooting/`  
- `unity_arcscene_breakdown*.md`  
- `aframe_arcscene_breakdown*.md`

---

## 🎥 Media & Recordings

- `ar_dino_rhomaleosaurus.mp4`: final floating dino demo  
- `vr_aframe_rhomaleosaurus.mp4`: VR-style desktop viewer  
- `ar_rhomaleosaurus_swims.mp4`: looped swim animation capture  
- `ar_qrcode_live_experience.png`: ready-to-use QR for direct launch  

---

## 🚀 Future Iterations

- Add gaze or tap-based interactions (e.g., rotate, info toggle)
- Enable fact panels / sound narration for educational use
- Explore `.usdz` export pipeline for full iOS compatibility
- Compress `.glb` for better mobile load times
- Deploy viewer + AR scene on a unified **public project webpage**

---

## 💡 Key Takeaways

- Unity is powerful, but not always the right fit — *browser-first XR is fast and flexible*
- A-Frame allowed rapid prototyping and animation with low-code workflows
- Testing across devices (iOS, Android, desktop) is essential for real-world deployment
- Hosting & version control (with HTML + GitHub) make iterating much smoother

---

## 🤝 Author Notes

I used this example model for my own dino: https://aframe.io/examples/showcase/modelviewer/

The source of these files helped with orientation, animation (swim/bite feauture), and orbit controls: https://github.com/aframevr/aframe/blob/gh-pages/examples/showcase/model-viewer/index.html


