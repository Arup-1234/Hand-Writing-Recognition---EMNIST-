# EMNIST Handwriting Recognition

A clean, GitHub-ready repo for training and evaluating a CNN on the **EMNIST** dataset (letters/digits). This repo is set up to host your Colab notebook, track experiments, and share results.

> **Origin**: Migrated from your Google Colab notebook link. Replace the placeholder notebook in `notebooks/` with your exported `.ipynb` (File → Download → Download .ipynb).

---

## 🚀 Quick Start

### Option A — Run in Google Colab
1. Upload your notebook to this repo (or use the provided template).
2. Open in Colab: On GitHub, press **Open in Colab** (use the badge below) or `https://colab.research.google.com/github/<YOUR_GH_USERNAME>/emnist-handwriting-recognition/blob/main/notebooks/EMNIST_Handwriting_Recognition.ipynb`.
3. Enable GPU: `Runtime → Change runtime type → T4 GPU`.

### Option B — Run Locally
```bash
# 1) Create env
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) Install deps
pip install -r requirements.txt

# 3) (Optional) Jupyter
pip install notebook
jupyter notebook notebooks/EMNIST_Handwriting_Recognition.ipynb
```

---

## 📦 Project Structure

```
emnist-handwriting-recognition/
├─ notebooks/
│  └─ EMNIST_Handwriting_Recognition.ipynb   # ← Replace with your Colab notebook
├─ src/
│  ├─ data.py        # helpers for loading EMNIST
│  ├─ model.py       # CNN model definition
│  ├─ train.py       # training loop (CLI)
│  └─ infer.py       # single-image inference
├─ assets/           # figures (confusion matrix, examples, etc.)
├─ requirements.txt
├─ .gitignore
├─ LICENSE
└─ README.md
```

---

## 🧠 Model (Baseline CNN)
- Input: 28×28 grayscale images (EMNIST format, channel-first loaded then converted to channel-last for Keras).
- Architecture: Conv → ReLU → BN → MaxPool × 2, Dropout, Dense, Softmax.
- Loss: Categorical Cross-Entropy.
- Optimizer: Adam.
- Metrics: Accuracy + confusion matrix.

> You can swap in a deeper CNN, MobileNetV2, or ResNet50 (with `include_top=False`) for better accuracy.

---

## 📊 Expected Outputs
- `assets/training_curves.png` — accuracy/loss vs. epochs.
- `assets/confusion_matrix.png` — normalized confusion matrix.
- `assets/samples.png` — example predictions (correct/incorrect).

---

## 🗂️ Dataset
- **EMNIST** by Cohen et al. (Extended MNIST) — letters and digits, multiple splits (`balanced`, `letters`, `byclass`, etc.).
- You may load via:
  - [`tensorflow-datasets` (`emnist`)](https://www.tensorflow.org/datasets/catalog/emnist) (simple, recommended), or
  - [`python-emnist`](https://pypi.org/project/emnist/) (downloads compressed IDX files).

> Ensure labels are mapped correctly for the chosen split (e.g., `letters` are 1–26; shift to 0–25 if needed).

---

## 🧪 Reproducibility
```bash
python src/train.py --split balanced --epochs 15 --batch-size 128 --seed 42 --save-dir runs/balanced_baseline
```

---

## 🖼 Inference
```bash
python src/infer.py --img path/to/image.png --weights runs/balanced_baseline/model.keras --class-map assets/class_map.json
```

---

## 🔗 Badges
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GH_USERNAME/emnist-handwriting-recognition/blob/main/notebooks/EMNIST_Handwriting_Recognition.ipynb)

---

## ✅ How to Publish to GitHub
```bash
git init
git add .
git commit -m "Initial commit: EMNIST handwriting recognition"
git branch -M main
git remote add origin https://github.com/YOUR_GH_USERNAME/emnist-handwriting-recognition.git
git push -u origin main
```

> Replace `YOUR_GH_USERNAME` with your GitHub account name.

---

## 📄 License
Licensed under the MIT License — see `LICENSE` for details.

---

## 🙏 Acknowledgements
- Cohen, G., Afshar, S., Tapson, J., & van Schaik, A. (2017). EMNIST: Extending MNIST to handwritten letters. 
- TensorFlow / Keras team.
- `tensorflow-datasets`, `python-emnist` contributors.
