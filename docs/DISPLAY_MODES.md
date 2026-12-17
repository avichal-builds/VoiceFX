# Display modes

| Mode | Others see it? | Setup |
|---|---|---|
| **Virtual camera** (recommended) | ✅ everyone, on your video | `./vcam.sh`, pick *VoiceFX Camera* in the meeting app, camera on |
| Share dashboard window | ✅ via screen share | open `http://127.0.0.1:8000`, share that window |
| Browser overlay | ❌ only you | `http://127.0.0.1:8000/?overlay=1` |
| Desktop overlay | ❌ only you | `desktop/overlay.py` (PySide6, untested) |
| Native Teams app | ✅ via stage sharing | experimental, see `teams-app/README.md` |

A local overlay is never visible to other participants — only video you send (virtual camera) or content you share is.

## Virtual camera details
Needs the `v4l2loopback` kernel module: `sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="VoiceFX Camera" exclusive_caps=1` (repeat after reboot, or add to `/etc/modules-load.d` + `/etc/modprobe.d`).
`vcam/virtualcam.py` captures webcam 0 at 1280×720, renders effects (2–6 ms/frame; applause/wave ~20–25 ms) and writes to `/dev/video10`. It reconnects to the backend automatically. Ctrl+C releases the webcam.
Options: `--camera N`, `--device /dev/videoN`, `--ws URL`, `--selftest DIR` (renders sample frames without a camera).

## Using the virtual camera in other apps
Nothing app-specific is needed: *VoiceFX Camera* is a normal V4L2 camera.
| App | Where to select it |
|---|---|
| Microsoft Teams | Settings → Devices → Camera (or the ˅ next to Camera in a call) |
| Zoom | Settings → Video → Camera |
| Google Meet (Chrome/Edge/Firefox) | ⋮ More options → Settings → Video, or the camera icon in the address bar; allow camera access |
| Others (Discord, Slack huddles, OBS…) | Pick *VoiceFX Camera* as the video device |

Start `./run.sh` (Start monitoring) and `./vcam.sh` **before** opening the app, and turn your camera on. If the camera is not listed, restart the app (most apps read the device list at start-up). Selecting the physical webcam instead gives "camera in use by another app".
Verified in Teams for Linux; Zoom and Meet use the same mechanism but have not been tested yet.
