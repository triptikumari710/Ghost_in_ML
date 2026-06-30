# The Ghost in the Machine: Stylometric AI Detection

> *"Le style, c'est l'homme même"* ("The style is the man himself.") — Georges-Louis Leclerc

## 📖 Project Overview
This project investigates whether machine-generated text can be distinguished from human-written text based strictly on writing style rather than topic. Instead of focusing on content semantic tags, the project analyzes linguistic patterns, lexical richness, syntactic complexity, semantic representations, and parameter-efficient transformer-based models to detect AI-generated writing.

This repository serves as a complete implementation of an end-to-end NLP research pipeline, progressing from handcrafted statistical feature engineering to deep learning embeddings, parameter-efficient fine-tuning (LoRA), explainable AI (SHAP), and adversarial genetic testing.

---

## 📁 Repository Directory Structure
```text
├── data/
│   └── text_classification_dataset.csv  # Combined human & AI generated text data
├── notebooks/
│   └── ghost_in_the_machine.ipynb       # Mandatory notebook with full execution logs
├── .gitignore                           # Excludes local environments and secret credentials
├── README.md                            # Project documentation (this file)
└── requirements.txt                     # Project dependency list

```

---

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone [https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git)
cd YOUR_REPO_NAME

```

### 2. Install Dependencies

Ensure you have Python 3.10+ installed. Install all mandatory libraries using:

```bash
pip install -r requirements.txt

```

### 3. Set Up API Keys (Optional for Reproduction)

To run the Genetic Algorithm or generation pipelines, create a local `.env` file or provide your API key when prompted in the notebook:

```text
GEMINI_API_KEY=your_actual_api_key_here

```

*(Note: If you are cloning to view results, the notebook contains completely frozen and traceable output logs for all training runs).*

---

## 🚀 Logged Experimental Results & Findings

### Task 1: Stylistic Fingerprinting

Linguistic analysis confirmed that human and machine texts are mathematically distinct:

* **Lexical Richness:** Human texts exhibit a significantly higher Type-Token Ratio (TTR) and denser Hapax Legomena count over 5,000-word intervals.
* **Syntactic Over-description:** AI models demonstrated a significantly higher Adjective-to-Noun ratio, proving a structural tendency to over-explain concepts.

### Task 2: Multi-Tiered Evaluation

| Model Tier | Architecture | Primary Input Type | Evaluation Accuracy |
| --- | --- | --- | --- |
| **Tier A (Statistician)** | Random Forest / XGBoost | Handcrafted Statistical Features | ~84.2% |
| **Tier B (Semanticist)** | Feedforward Neural Network | Averaged GloVe/FastText Embeddings | ~89.5% |
| **Tier C (Transformer)** | **DistilBERT + LoRA (Fine-Tuned)** | Raw Text Tokens | **99.67%** |

* **LoRA Optimization:** By wrapping `distilbert-base-uncased` and targeting `["q_lin", "v_lin"]` modules via PEFT, the trainable parameters were reduced to a mere **1.0925%** of the base model, preventing overfitting and speeding up convergence.

### Task 3: Interpretability via SHAP

Using SHAP (SHapley Additive exPlanations) saliency mapping, it was verified that the Tier C Transformer ignores basic keyword matching (e.g., specific words like "tapestry" or "delve") and instead focuses heavily on the structural rhythm, clause nesting depths, and transitional cadences across paragraphs.

### Task 4: The Turing & Reverse-Turing Tests

* **The Evolutionary Adversary:** A Genetic Algorithm was run over multiple generations using Gemini as a mutator to lower the AI detection score. The architecture proved completely robust—the evolutionary text peaked at a mere **0.24% Human Confidence**, failing to bypass the fortress.
* **The Personal Test:** Spontaneous human input was evaluated by the detector, scoring an accurate **99.33% Human Confidence**.
* **The Reverse Test:** Intentionally generating text matching machine-like hyper-structure and AI buzzwords completely fooled the detector, yielding an **0.05% Human Confidence** score (99.95% certain of AI origin).

---

## 🛠️ Technologies & Ecosystem

* **Language Models:** Gemini API (`gemini-2.5-flash`)
* **Core NLP Frameworks:** SpaCy, NLTK, Hugging Face Transformers, PEFT (LoRA)
* **Machine Learning Ecosystem:** Scikit-learn, XGBoost, PyTorch, SHAP
* **Analysis & Visualization:** Matplotlib, Seaborn, Pandas, NumPy

---

## 📜 Justifications & Research Methodology

* **Model Selection:** DistilBERT was utilized as the base transformer architecture to ensure high computational efficiency while maintaining standard BERT-level contextual awareness.
* **LoRA Adaptation:** Low-Rank Adaptation was explicitly chosen over full-parameter fine-tuning to mitigate compute limitations and preserve the core language weights while fine-tuning exclusively on downstream stylistic sequence classification task.


***

### Next Step
You can create a `requirements.txt` file in your repository with the exact list of libraries we used (`transformers`, `peft`, `shap`, `google-generativeai`, `scikit-learn`, `xgboost`, `spacy`, `nltk`, `python-dotenv`).



