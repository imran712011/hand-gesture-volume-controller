# hand-gesture-volume-controller
Here's the full README content — it's already in the file above, but here it is clearly laid out:

---

# 🖐️ Hand Gesture Volume Controller

Control your Windows system volume using hand gestures via your webcam — no hardware needed.

Built with **MediaPipe**, **OpenCV**, and **pycaw**.

![Python](https://img.shields.io/badge/python-3.8%2B-blue) ![Platform](https://img.shields.io/badge/platform-Windows-lightgrey) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Demo

Raise your **index and middle fingers** in front of the camera. The distance between the two fingertips maps directly to the system volume — spread them apart to increase, bring them together to decrease.

---

## Features

- Real-time hand landmark detection via MediaPipe
- Two-finger gesture maps finger spread distance → master volume (0–100%)
- Smooth volume transitions (exponential moving average)
- On-screen volume bar and FPS counter
- `--no-audio` demo mode (works without pycaw, great for testing on non-Windows machines)

---

## Requirements

- **OS:** Windows (pycaw is Windows-only)
- **Python:** 3.8+
- **Webcam**

---

## Installation

```bash
# 1. Clone the repo
git clone https://github.com/your-username/hand-gesture-volume-controller.git
cd hand-gesture-volume-controller

# 2. (Recommended) Create a virtual environment
python -m venv venv
venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

---

## Usage

```bash
# Normal mode (controls system volume)
python main.py

# Demo mode (no audio changes, for testing)
python main.py --no-audio

# Specify a different camera
python main.py --camera 1
```

### Gesture Guide

| Gesture | Action |
|---|---|
| Index + middle fingers both raised | Volume control active |
| Fingers spread wide | High volume |
| Fingers close together | Low volume |
| Any other pose | Volume unchanged |

---

## Project Structure

```
hand-gesture-volume-controller/
├── main.py              # Entry point — camera loop, gesture detection, UI
├── hand_tracker.py      # MediaPipe wrapper for hand landmark detection
├── audio_controller.py  # pycaw wrapper for Windows master volume control
├── diag_audio.py        # Diagnostic script to inspect pycaw device object
├── requirements.txt     # Python dependencies
└── README.md
```

---

## Calibration

If volume feels unresponsive or too sensitive, edit these constants in `main.py`:

```python
MIN_DIST = 20   # pixel distance → volume 0%
MAX_DIST = 200  # pixel distance → volume 100%
```

Increase `MAX_DIST` if you have to spread fingers very wide to reach full volume.

---

## Troubleshooting

**`pycaw` import error**
```
pip install pycaw comtypes
```

**`AudioController` fails to initialize**
Run the diagnostic script to inspect the device object:
```bash
python diag_audio.py
```

**Low FPS / laggy detection**
- Ensure good lighting
- Reduce `max_num_hands` to 1 (already default)
- Lower webcam resolution if possible

**Volume not changing**
- Make sure you're on Windows
- Run as a regular user (admin rights not required)
- Try `--no-audio` to verify gesture detection works independently

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

Just replace `your-username` in the clone URL with your actual GitHub username before publishing. Everything else is ready to go.
