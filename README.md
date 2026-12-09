# Traffic — Vehicle Segmentation & Tracking

A small command-line tool that finds vehicles in a video, draws a colored mask around each one, and gives every vehicle a persistent ID as it moves through the frame.

It uses a pretrained [Ultralytics YOLO11 segmentation model](https://docs.ultralytics.com/models/yolo11/) (`yolo11m-seg.pt`) for instance segmentation and **ByteTrack** for tracking. Only road vehicles are detected — **car**, **bus**, and **truck** (COCO classes `2`, `5`, `7`).

Everything runs locally. No video is uploaded anywhere.

## What it does

- Reads any video OpenCV can open, and automatically falls back to bundled FFmpeg if the codec is unsupported.
- Segments each detected vehicle with a semi-transparent colored mask and a contour outline.
- Tracks vehicles frame to frame with ByteTrack, so the same car keeps the same color and ID (`#3`, `#7`, …).
- Draws a label with the class name, confidence, and tracking ID.
- **Preview mode:** watches the result smoothly in a window (the annotated video is rendered once to a cache, then played back at the correct speed).
- **Export mode:** saves an H.264 MP4 at the original frame rate, keeping the original audio track.

## Requirements

- Python 3.10+
- `pip` and `venv` (included with standard Python installs)
- About 1–2 GB of free disk space for PyTorch and the model
- A display if you want the live preview window (`--output` / `--headless` work without one)

## Setup

Create and activate a virtual environment, then install the dependencies.

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks the activation script, either allow it for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

or use `cmd.exe` instead:

```cmd
.venv\Scripts\activate.bat
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

You should see `(.venv)` at the start of your prompt while the environment is active. Run every command below from an activated environment, otherwise `python` will not find `ultralytics` or `cv2`.

## Getting the model

The default model path is `models/yolo11m-seg.pt`. If that file does not exist, Ultralytics downloads `yolo11m-seg.pt` automatically on the first run and stores it in the project cache (`.cache/ultralytics`).

To use the model from a fixed location, download it once:

```powershell
mkdir models
curl -L -o models/yolo11m-seg.pt https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11m-seg.pt
```

You can also pass any other Ultralytics segmentation checkpoint with `--model path\to\other-seg.pt`.

## Usage

### Live preview

```powershell
python main.py --source path\to\video.mp4
```

The first run renders an annotated copy into `.cache/previews/` and shows a "Preparing tracked segmentation" card while it works. When it finishes, playback starts automatically at normal speed. Later runs with the same video and options reuse the cached render and start instantly.

Press `Q`, `Esc`, or close the window to stop. Cancelling during preparation also stops the background render.

### Export an annotated video

```powershell
python main.py --source path\to\video.mp4 --output exports\tracked.mp4
```

The output MP4 keeps the source audio. Existing output files are never overwritten — pick a new filename or delete the old one.

### Headless (render only, no window)

```powershell
python main.py --source path\to\video.mp4 --output exports\tracked.mp4 --headless
```

### Quick test on a few frames

```powershell
python main.py --source video.mp4 --max-frames 100
```

## Options

| Option | Default | Description |
| --- | --- | --- |
| `--source` | *(required)* | Path to the input video. |
| `--output` | *(none)* | Export an annotated MP4 with the original audio. Refuses to overwrite. |
| `--headless` | off | Render without opening a preview window (still needs `--output` to keep the result). |
| `--model` | `models/yolo11m-seg.pt` | Ultralytics segmentation checkpoint. Falls back to auto-download. |
| `--device` | `cpu` | `cpu`, `mps` (Apple Silicon), or a CUDA index like `0`. |
| `--width` | `1080` | Processing/output width in pixels. `0` keeps the original size. |
| `--imgsz` | `960` | Inference resolution. Lower is faster, higher is more accurate. |
| `--road-top` | `0.0` | Fraction of the top of the frame to ignore, e.g. `0.2` skips the top 20% (useful for sky/signage). |
| `--max-frames` | `0` | Stop after N frames; `0` processes the whole clip. |
| `--clean` | off | Hide the "Vehicle segmentation" title overlay. |
| `--decoder` | `auto` | `auto` uses OpenCV and falls back to FFmpeg; `ffmpeg` forces FFmpeg. |

### Examples

Faster run using the GPU and a smaller inference size:

```powershell
python main.py --source highway.mp4 --device 0 --imgsz 640
```

Ignore the sky and export a cleaned-up clip:

```powershell
python main.py --source drive.mov --road-top 0.25 --clean --output exports\drive_tracked.mp4
```

## How it works

1. **Decode** — `VideoReader` opens the video with OpenCV, validates the first frame and FPS, and switches to `imageio-ffmpeg` when the codec is not supported.
2. **Detect & segment** — each frame is passed to `model.track(..., tracker='bytetrack.yaml')`, filtered to the car/bus/truck classes with a confidence threshold of `0.35`.
3. **Render** — the returned masks are painted over the frame in per-ID colors (`COLORS`), outlined, and labeled with class, confidence, and track ID.
4. **Preview path** — since model inference is slower than real time, the first preview run renders the annotated video in a child process into `.cache/previews/`, then the main process plays that file back at the source FPS.
5. **Export path** — annotated frames are piped to FFmpeg (`libx264`, CRF 18), then muxed with the original audio.

## Project layout

```
traffic/
├── main.py              # CLI, video decoding, tracking, rendering, export
├── requirements.txt     # Python dependencies
├── models/              # optional: place yolo11m-seg.pt here (gitignored)
├── exports/             # suggested location for exported videos (gitignored)
└── .cache/              # model downloads + cached previews (gitignored)
```

## Troubleshooting

**`ModuleNotFoundError: No module named 'cv2'` / `ultralytics`**
The virtual environment is not active, or dependencies were never installed. Activate `.venv` and re-run `pip install -r requirements.txt`.

**`Cannot decode video ...`**
The file path is wrong or the file is unreadable. Confirm it exists and that your terminal can read it. Try forcing FFmpeg with `--decoder ffmpeg`. MP4/H.264 sources work best.

**Preview is stuck on "Preparing tracked segmentation"**
That is normal on the first run — it is rendering the whole clip once so playback is smooth. Longer videos take longer. Use `--max-frames` for a quick check, or press `Q` / `Esc` to cancel.

**The preview window does not appear**
You are probably on a headless machine or an environment without a GUI. Use `--output ... --headless` to export instead.

**It is slow on CPU**
CPU inference is expected to be slow. Reduce cost with `--imgsz 640`, `--width 720`, or `--max-frames`, and use `--device 0` if you have a CUDA GPU (or `--device mps` on Apple Silicon).

**Output file already exists**
Exports never overwrite. Choose a different `--output` path or delete the existing file.

## Notes

- Tracking IDs reset every run; the preview cache is keyed by a hash of the input file, model, and options, so changing any of them triggers a fresh render.
- Cached previews live in `.cache/previews/` and can be deleted at any time.
- Model downloads and Ultralytics config live in `.cache/ultralytics/`.
