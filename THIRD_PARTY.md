# Third-party components

| What | Where | Licence | Notes |
|---|---|---|---|
| YuNet face detector (OpenCV Zoo) | `spm_broll/assets/face_detection_yunet.onnx` | MIT | Face avoidance in `place.py` and the face checks. Keep this notice with any copy. |
| OpenCV (opencv-python) | dependency | Apache-2.0 | |
| NumPy | dependency | BSD-3-Clause | |
| Pillow | dependency | MIT-CMU (HPND) | |
| pillow-heif (optional) | dependency | BSD-3-Clause | iPhone HEIC photos. |
| onnxruntime (optional) | dependency | MIT | |
| FFmpeg | installed by the user (`brew install ffmpeg`), not bundled | LGPL/GPL | Called as a program, never linked or shipped. |

**Not included, on purpose:**
- **RobustVideoMatting** (person matte) is GPL-3.0, so it can't ship in a closed package. `place.people_matte` needs the kit's `layouts.Matter` and is off here.
- **Fonts** are installed by each editor under their own licence:
  - Advercase and Gotham Black are commercial; each editor needs a licence.
  - TikTok Sans and Inter are SIL OFL.
