# Chata 3D — Czech Cottage Drone Survey Viewer

Interactive 3D fly-through of a Czech Republic cottage and surrounding landscape, built from drone photogrammetry.

**Live viewer → [georg-kodl.github.io/chata-3d](https://georg-kodl.github.io/chata-3d/cottage_mesh_viewer.html)**

---

## What is this?

A photorealistic 3D mesh of a cottage property generated from ~512 aerial photos taken with a DJI drone (Hasselblad L2D-20c camera). The raw imagery was processed in [WebODM](https://www.opendronemap.org/webodm/) to produce a textured GLB mesh covering roughly 270 × 270 m of terrain at high resolution.

The viewer runs entirely in the browser — no install, no server needed.

## How to view

Open the link above. The 76 MB mesh streams in; a progress bar shows loading status. Once loaded, you're placed above the cottage in fly mode.

### Controls

| Input | Action |
|-------|--------|
| **Click** | Lock mouse for look control |
| **W / S** | Fly forward / backward |
| **A / D** | Strafe left / right |
| **Mouse** | Look around (FPS-style) |
| **← →** | Turn left / right |
| **↑ ↓** | Move up / down (altitude) |
| **Shift** | Fast mode (5× speed) |
| **R** | Reset to starting position |
| **ESC** | Release mouse |

Click anywhere on the scene to re-lock the mouse after pressing ESC.

## Technical stack

- **WebODM / OpenDroneMap** — photogrammetry pipeline (SfM + MVS → textured mesh)
- **Three.js r165** — WebGL renderer with GLTFLoader + DRACOLoader
- **Python / pygltflib** — texture compression (PNG → JPEG 75%, half-resolution) to get the mesh from 351 MB → 76 MB for GitHub Pages hosting

## Repository contents

| File | Description |
|------|-------------|
| `cottage_mesh_viewer.html` | The 3D viewer |
| `cottage_compressed.glb` | Compressed textured mesh (76 MB) |
| `compress_glb.py` | Script that produced the compressed GLB from the WebODM output |
| `opensplat_workflow.md` | Notes on the Gaussian Splatting pipeline (experimental, not used for this viewer) |

## Running locally

If you want to run the viewer from a local clone (required — browsers block `file://` for GLB loading):

```bash
git clone https://github.com/georg-kodl/chata-3d.git
cd chata-3d
python -m http.server 8080
# open http://localhost:8080/cottage_mesh_viewer.html
```
