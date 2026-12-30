# CardioLens

**Estimate coronary artery disease risk from routine clinical data, and see which artery it points to on a 3D heart.**

[**Open the live demo**](https://cardio-lens-mu.vercel.app) · [How it works](#how-it-works) · [Results](#results) · [Run it locally](#run-it-locally)

[![The CardioLens 3D heart, with the LAD artery glowing red at 92% risk and the other two arteries yellow](docs/images/heart.webp)](https://cardio-lens-mu.vercel.app)

An angiogram shows which coronary artery is narrowed, but it is invasive. CardioLens takes 55 measurements a clinic may already have, such as age, symptoms, ECG, blood tests and echo, and estimates four things: overall coronary artery disease (CAD) and the risk in each of the three main arteries (LAD, LCX, RCA). It then shows what pushed each number up or down.

Predictions run in your browser. There is no prediction server, so patient values are not sent to one. In the app, the project appears under the name **CardioTwin**.

> [!IMPORTANT]
> This is a hackathon prototype for education and research. It is not a medical device and must not be used to diagnose or treat anyone.

## What you can do

### See why, not only how much

Pick an artery and open **Details** to see which measurements raised or lowered its risk.

![Details panel with a bar chart of the factors behind a patient's CAD risk](docs/images/why.webp)

### Match the 3D heart to a flat artery map

Split View links the two. Select an artery in one and it is highlighted in the other.

![Split View with the 3D heart on the left and a labelled 2D coronary map on the right](docs/images/split-view.webp)

### Ask "what if?"

Change factors such as LDL cholesterol and watch all four risks update. This shows how the model responds. It does not predict the effect of a treatment.

![What-If simulator showing how each risk changes after five factors are modified](docs/images/what-if.webp)

### Look inside

Angiogram mode turns the heart to glass, so the arteries stand out.

![Angiogram mode with a transparent heart and glowing arteries](docs/images/angiogram.webp)

## How it works

```mermaid
flowchart LR
    A["303 patients<br/>55 measurements"] --> B["Train and compare<br/>3 model types in Python"]
    B --> C["Export model<br/>weights as JSON"]
    C --> D["Predict and explain<br/>in the browser"]
    D --> E["Colour the<br/>3D heart"]
```

1. **Train.** [`train_and_export.py`](backend/ml/train_and_export.py) compares calibrated logistic regression, random forest and XGBoost for each of the four targets.
2. **Export.** The logistic regression weights are saved as [static JSON files](frontend/public/model).
3. **Predict.** [`localInferenceApi.ts`](frontend/src/api/localInferenceApi.ts) turns those weights into a calibrated risk in TypeScript.
4. **Explain.** Because the model is linear, each measurement's SHAP value comes straight from its weight. Values are on the model's log-odds scale, before calibration.

**Built with** React, TypeScript, Three.js (React Three Fiber), Zustand and Vite, with scikit-learn and XGBoost for training.

## Results

ROC-AUC from stratified 10-fold cross-validation on 303 patients (mean ± standard deviation). A score of 0.5 is guessing and 1.0 is perfect.

| Target | Logistic regression (used in the app) | Random forest | XGBoost |
|:--|:--:|:--:|:--:|
| **CAD, overall** | **0.925 ± 0.061** | 0.928 ± 0.055 | 0.899 ± 0.074 |
| **LAD** | **0.825 ± 0.071** | 0.852 ± 0.083 | 0.823 ± 0.092 |
| **LCX** | **0.716 ± 0.097** | 0.728 ± 0.109 | 0.764 ± 0.084 |
| **RCA** | **0.736 ± 0.050** | 0.707 ± 0.084 | 0.687 ± 0.078 |

**Why logistic regression?** It is close to the best model on most targets, small enough to run in a browser, and easy to explain. The cost is clearest on LCX, where XGBoost scores 0.048 higher.

### Limits

- **LCX and RCA are weak.** At the default 50% cut-off, the model finds only about 40% of the narrowed arteries for each. Treat those two as experimental.
- **The dataset is small.** All 303 patients come from one public dataset, and the model has not been tested on patients from anywhere else.
- **No answers in the inputs.** The angiogram results (`Cath`, `LAD`, `LCX`, `RCA`) are removed before training, and [a test](backend/tests/test_leakage.py) checks this.

<details>
<summary><b>See the Model Trust panel in the app</b></summary>
<br/>

![Model Trust panel listing AUC, accuracy, precision, recall and F1 for each target](docs/images/model-trust.webp)

</details>

## Run it locally

**The app** needs Node.js 18 or newer.

```bash
git clone https://github.com/RishabhRana37/CardioLens.git
cd CardioLens
npm --prefix frontend install
npm run dev
```

Then open <http://localhost:5173>. `npm run build` creates a static site in `frontend/dist/`.

**Training and tests** need Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt

pytest backend/tests/                 # run the checks
python backend/ml/train_and_export.py # retrain and replace the exported models
```

The tests check that no angiogram result reaches the inputs, and that the exported weights give the same probabilities as scikit-learn for five sample patients.

## Project layout

| Folder | What's inside |
|:--|:--|
| [`frontend/`](frontend) | The web app, 3D heart, in-browser model and exported weights |
| [`backend/`](backend) | Dataset, training pipeline, tests and an optional FastAPI server |
| [`docs/`](docs) | Product and technical specifications |

## Team

Built for the Multimodal AI Hackathon 2026, Track A.

- [Rishabh Rana](https://github.com/RishabhRana37): web app, 3D heart, in-browser model
- [Aditya Tripathi](https://github.com/Aditya6743): FastAPI backend, first training pipeline and explanations

## Credits

- **Data:** [Z-Alizadeh Sani extension dataset](https://archive.ics.uci.edu/dataset/411/extention+of+z+alizadeh+sani+dataset), UCI Machine Learning Repository
- **Heart anatomy:** BodyParts3D
- **License:** code is released under the [MIT License](LICENSE)
