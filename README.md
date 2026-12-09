## Installation

### 1. Install the requirements

You need these installed first:

- **Python 3.12 or newer** – https://www.python.org/downloads/
- **uv** (installs the Python packages) – https://docs.astral.sh/uv/getting-started/installation/
- **Tesseract OCR** (reads the text from video frames):
  - Mac: `brew install tesseract`
  - Windows: install from https://github.com/UB-Mannheim/tesseract/wiki, then add `C:\Program Files\Tesseract-OCR` to your system `PATH` and reopen the terminal.

Check they're installed:

```
python --version
uv --version
tesseract --version
```

### 2. Download the project

```
git clone << GITHUB LINK >>
cd << GITHUB LINK >>
```

### 3. Install the Python packages

```
uv sync
```

This creates a `.venv` folder and installs FastAPI, OpenCV, Pillow and pytesseract.

### 4. Add the demo video

Videos aren't stored on GitHub, so add one:

- Create a `resources` folder in the project folder (if it doesn't exist).
- Put a coding video in it named `oop.mp4`.

If you got the project as a zip file, the video is already included.

## Running the app

### 1. Start the server

From the project folder, run:

```
uv run uvicorn simple_api:app --app-dir preliminary --reload
```

Wait until you see:

```
Uvicorn running on http://127.0.0.1:8000
```

Keep this terminal open while you use the app. Make sure you run the command from the main project folder (not inside `preliminary`), otherwise the app can't find the video.

### 2. Open the app

Go to **http://127.0.0.1:8000/** in your browser.

### 3. Stop the server

Press **Ctrl + C** in the terminal.
