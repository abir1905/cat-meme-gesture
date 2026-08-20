# 😺 Cat Meme Gesture

> Real-time cat meme reactions driven by your hand gestures and facial expressions — powered by MediaPipe.

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.14-4FC08D)](https://developers.google.com/mediapipe)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🎯 What is this?

**Cat Meme Gesture** is a fun computer-vision project that watches you through your webcam and plays the perfect cat meme in real time. No keyboards, no clicks — just your hands and your face:

- 🤙 Throw a **Shaka** and the cat rocks out.
- 🤫 Put your finger to your lips and the cat goes **"Chup!"**
- 😜 Open your mouth wide and the cat starts **licking**.
- 🙏 Bring your hands together in **prayer** and the cat prays with you.

The app opens two live windows — your webcam feed (with detected landmarks drawn on it) and a separate window that swaps between animated cat memes based on what you do.

---

## ✨ Features

- 🖐️ **Hand gesture recognition** using MediaPipe Hands (Shaka, Shh/quiet, and more).
- 👄 **Facial expression detection** using MediaPipe Face Mesh (mouth openness → tongue-out reaction).
- 🎞️ **Animated meme reactions** rendered as looping GIF/WebP frames via Pillow.
- ⚡ **Real-time** processing at ~10 FPS with smooth gesture switching.
- 🛡️ Robust confidence thresholds to avoid false triggers.

---

## 🎬 Gesture → Meme Mapping

| Gesture | How to do it | Reaction |
|---------|--------------|----------|
| 🕶️ **Shaka** ("Call me") | Extend thumb + pinky, keep other fingers folded | 🐈 Rocking cat (`rocked.gif`) |
| 🤫 **Shh** ("Quiet") | Extend index finger, place it near your mouth | 🐱 Silent cat (`chup.gif`) |
| 😝 **Tongue out** | Open your mouth wide | 😋 Licking cat (`lick.gif`) |
| 🙏 **Prayer** ("Namaste") | Bring both hands together, palms touching, fingers pointing up | 🧎 Praying cat (`pray.png`) |
| 😐 **Default** | Do none of the above | 🐾 Polite cat (`default.webp`) |

> **Tip:** Gestures are detected on the hand facing the camera. If it isn't reacting, try a different hand or better lighting.

---

## 📦 Prerequisites

- **Python 3.9+**
- A working **webcam**
- (Recommended) a stable lighting environment

---

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/abir1905/cat-meme-gesture.git
cd cat-meme-gesture
```

### 2. Create a virtual environment (recommended)

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

Run the main script from the project root:

```bash
python main.py
```

### What you'll see

1. **Webcam Feed** — your camera with hand landmarks drawn in real time.
2. **Cat Reaction** — the currently matched cat meme, animated and looping.

### Exit

Click on either video window and press `q` or `ESC`.

> ⚠️ **Note:** The app expects the `cats/` folder next to `main.py`. If your camera index isn't `0`, edit `cv2.VideoCapture(0)` in `main.py` (e.g. `1` for an external webcam).

---

## 🧩 Project Structure

```
cat-meme-gesture/
├── main.py              # Entry point — capture, detection & rendering loop
├── requirements.txt     # Python dependencies
├── cats/                # Cat meme assets
│   ├── default.webp     # Default polite cat (static)
│   ├── chup.gif       # "Shh" silent cat (animated)
│   ├── lick.gif       # Tongue-out licking cat (animated)
│   ├── pray.png       # Prayer/Namaste cat (static)
│   └── rocked.gif     # Shaka rocking cat (animated)
├── .gitignore           # Ignored files (venv, caches, etc.)
└── README.md            # This file
```

---

## 🔍 How It Works

1. **Capture** — `cv2.VideoCapture` grabs frames from your webcam.
2. **Detect** — MediaPipe Hands and Face Mesh locate your hand and facial landmarks with high confidence thresholds (`0.7`).
3. **Classify** — Simple geometric rules decide the current gesture:
   - *Shaka*: thumb & pinky extended, index/middle/ring folded.
   - *Shh*: index finger extended near the mouth (checked against face landmarks).
   - *Tongue out*: mouth openness (`bottom lip − top lip`) exceeds a threshold.
   - *Prayer*: both hands with all fingers extended, fingertips and wrists close together.
4. **React** — The matching meme's frames are decoded once (via Pillow) and looped at ~10 FPS in a separate window.
5. **Switch** — Gesture changes reset the animation timer so reactions feel instant.

---

## 🗂️ Roadmap / Ideas

- [ ] Add more gestures (peace sign, thumbs up, wave).
- [ ] Custom meme packs via a JSON config.
- [ ] Overlay the meme directly onto the webcam feed.
- [ ] Add an emoji overlay for landmark visualization.
- [ ] Web export (browser-based via MediaPipe JS).
- [x] Prayer/Namaste gesture with both hands.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request:

1. Fork the repo.
2. Create your feature branch: `git checkout -b feature/amazing-idea`
3. Commit your changes: `git commit -m 'Add amazing idea'`
4. Push to the branch: `git push origin feature/amazing-idea`
5. Open a pull request.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

<p align="center">
  Made with ❤️ and a lot of 🐱 — Have fun gesturing!
</p>