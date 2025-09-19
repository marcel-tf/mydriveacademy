# Aceable-style Course Demo (Flask, no DB)

Minimal demo that reproduces the screenshots: dashboard with progress %, 3 levels with green/gray/locked states, and 2 lessons per level:
1) Text lesson read aloud with Web Speech API.
2) Video lesson with UI download disabled.

## Quickstart
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install flask
python app.py
# open http://127.0.0.1:5000
```

## Notes
- Progress is stored in `localStorage` so no server or DB is required.
- Next levels unlock only when the previous level's two lessons are completed.
- The "video not downloadable" requirement is enforced via `controlsList="nodownload"` and disabling right‑click. It prevents casual downloads but cannot technically stop a determined user from capturing the stream.
- Replace the demo video source with your own file at `static/videos/sample.mp4` and update the `<source>` if desired.
