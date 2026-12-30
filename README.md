# ASCII Blinking Eyes (Python + Pygame + OpenCV)

Monochrome ASCII art video renderer inspired by the viral blinking eyes animation, using the exact symbol ramp ` .:-=+*#%@` with anti-flicker contrast normalization and a scatter-to-face particle intro.

## Folder Structure

```text
ascii-blinking-eyes/
├── assets/
│   ├── eyes.mp4              # Apni close-up blinking eyes video (auto-generated demo included)
│   └── music.mp3             # (Optional) Background song
├── config.py                 # Symbols, resolution, font size, intro settings
├── ascii_processor.py        # OpenCV video-to-ASCII engine (aspect ratio + 5-95 percentile)
├── generate_demo_eyes.py     # Built-in blinking eyes demo video generator
├── main.py                   # Fullscreen Pygame renderer + particle assemble intro
├── requirements.txt          # Python dependencies
└── README.md                 # Setup guide
```

## Setup & Run

```bash
cd ascii-blinking-eyes
pip install -r requirements.txt
python main.py
```

## Controls

- `ESC` or `Q`: Quit
- `F`: Toggle Fullscreen / Windowed
- `SPACE`: Pause / Resume
- `R`: Replay the particle scatter-to-face intro

## Apni Video Kaise Lagayein?

Bas kisi bhi close-up blinking eyes video (ya reel/portrait clip) ka naam `eyes.mp4` rakh kar `assets/` folder mein replace kar do. Background song ke liye koi bhi `.mp3` file `assets/music.mp3` naam se daal do — automatic play ho jayega!
