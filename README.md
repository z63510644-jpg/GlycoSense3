# GlycoSense3 — Python Edition

A standalone Python + Streamlit version of GlycoSense. The interface, form handling, state, and illustrative scoring logic are implemented in Python.

## Run locally

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Deploy on Railway

- Repository: `z63510644-jpg/GlycoSense3`
- Branch: `main`
- Root directory: repository root
- Build command: `pip install -r requirements.txt`
- Start command: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`

## Important health notice

GlycoSense3 is an educational demonstration only. Its transparent point-based rules are illustrative, not clinically validated; the score is not a probability, diagnosis, or medical decision. Do not use it to start, stop, or change treatment. A qualified healthcare professional should interpret real measurements. The app does not store submitted form data in a database.
