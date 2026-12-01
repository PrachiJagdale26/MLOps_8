# ML_Project — Unit Testing & GitHub Actions

- `preprocessing.py` — min–max normalization
- `inference.py` — threshold-based prediction (> 0.5 → Positive)
- `test_*.py` — pytest unit tests (3 tests)
- `.github/workflows/python-ci.yml` — CI pipeline that runs pytest on push / PR to `main`

Run locally:

```
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pytest
```
