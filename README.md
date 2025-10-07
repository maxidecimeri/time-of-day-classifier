# Time-of-Day Classifier

Classify landscape desktop backgrounds into **dawn / day / dusk / night / space**.
Space images (orbital/astronomical) are treated as a separate class to avoid ground-level light cues.

## Quickstart

```bash
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install -r requirements.txt

# Put images into data/processed/<class>/
python -m src.todc.train --data-dir data/processed --epochs 3
python -m src.todc.evaluate --data-dir data/processed --ckpt artifacts/best.pt
python -m src.todc.predict --ckpt artifacts/best.pt --image path/to/image.jpg
Layout
swift
Copy code
src/todc/
  labels.py   datasets.py   model.py
  train.py    evaluate.py   predict.py
data/processed/<class>/
artifacts/
