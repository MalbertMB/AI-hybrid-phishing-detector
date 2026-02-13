# Phishing Detector AI Project

A phishing URL detection system that combines Reinforcement Learning (Q-Learning) with K-Nearest Neighbors (KNN) to balance precise pattern memorization and generalization to unseen states.

This project addresses the state space explosion problem inherent in Reinforcement Learning by implementing a structured feature discretization pipeline. The final model achieves 99.56% accuracy on the PhiUSIIL dataset.

---

## Architecture

Traditional Reinforcement Learning algorithms struggle with continuous input spaces due to the combinatorial growth of possible states. This project resolves that limitation using a hybrid design:

- **Discretizer**  
  Converts continuous URL and HTML-derived features (e.g., `URLCharProb: 0.045`) into discrete bins (e.g., `Bin: 2`) using quantile-based binning.

- **Q-Learning Agent (State Memory)**  
  Maintains a Q-table of observed state-action pairs. If an input state has been previously encountered, classification is performed via direct lookup in constant time (O(1)).

- **KNN Fallback (Generalization Layer)**  
  When an unseen state is encountered, a KNN classifier identifies the nearest known states and infers the classification based on neighborhood similarity.

This architecture combines deterministic lookup efficiency with supervised generalization capacity.

---

## Key Features

- **Hybrid Decision Logic**  
  Integrates reinforcement learning with instance-based supervised learning for improved robustness.

- **Quantile-Based Discretization**  
  Uses `qcut` to normalize feature distributions and mitigate the impact of outliers.

- **Strict Train/Test Separation**  
  Discretization is performed after splitting the dataset, preventing data leakage and ensuring realistic evaluation.

- **Production-Oriented Dataset**  
  Trained on the PhiUSIIL dataset, incorporating linguistic, structural, and behavioral website features.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/HadriX5/Phishing-detector-AI-Project.git
cd your-dir
```

### 2. Create a Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### 1. Training

Train the Q-Learning agent and KNN fallback model:

```bash
python -m scripts.train_rl
```

- **Input:** `data/features/selected_features_df.parquet`  
- **Output:** Serialized models saved to `data/objects/`

### 2. Inference

Run prediction on predefined or interactive inputs:

```bash
python -m scripts.predict_url
python -m scripts.functional_predictor
```

- `predict_url.py`: Executes inference on hardcoded feature vectors.  
- `functional_predictor.py`: Provides a simple interactive interface for manual input.

Both scripts load serialized `.pkl` models and perform classification on extracted feature vectors.

---

## Performance Evaluation

The model was evaluated on a held-out test set comprising 20% of the dataset (approximately 40,000 samples).

| Metric                   | Value      |
|--------------------------|------------|
| **Accuracy**             | **99.56%** |
| **Precision (Phishing)** | 1.00       |
| **Recall (Phishing)**    | 1.00       |
| **F1-Score**             | 1.00       |

### Inference Distribution

- **Q-Table Direct Matches:** ~48%  
- **KNN Fallback Usage:** ~52%

Ablation testing indicates that removing the KNN fallback reduces overall accuracy to approximately 73%, confirming the necessity of the hybrid approach.

---

## Dataset and Feature Engineering

The model leverages 20 high-impact features extracted from URLs and associated HTML content. Representative features include:

- **URLCharProb**  
  Probability that character trigrams resemble natural language. Randomized strings (e.g., `xkqz.com`) produce low scores.

- **CharContinuationRate**  
  Measures smoothness of character-type transitions (e.g., letter-to-letter vs. letter-to-number transitions).

- **NoOfEmptyRef**  
  Counts empty or placeholder hyperlinks (e.g., `<a href="#">`). Elevated counts are characteristic of phishing templates.

- **DomainTitleMatchScore**  
  Similarity metric between the page title and domain name.

---

## Project Structure

```plaintext
phishing-detector-rl/
├── data/
│   ├── discrete/                # Discretized dataset
│   ├── objects/                 # Serialized models (.pkl)
│   └── raw/                     # Original dataset
├── scripts/
│   ├── train_rl.py              # Training pipeline
│   ├── functional_predictor.py  # Interactive inference
│   └── predict_url.py           # Script-based inference
├── src/
│   ├── models/
│   │   └── q_agent.py           # QLearningAgent with KNN fallback
│   ├── utils/
│   │   └── discretizer.py       # Feature discretization logic
│   └── environment/
│       └── phishing_env.py      # Reinforcement learning environment
├── requirements.txt
└── README.md
```

---

## Authors

- Adrià Suárez — https://github.com/HadriX5  
- Albert Marin — https://github.com/MalbertMB  
- Izan Farreny — https://github.com/IzanFarreny  

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
