# The Ghost in the Machine

> *"Le style, c'est l'homme même"* ("The style is the man himself.") — Georges-Louis Leclerc

## 📖 Project Overview

This project investigates whether machine-generated text can be distinguished from human-written text based on writing style rather than topic. Instead of focusing on content, the project analyzes linguistic patterns, lexical richness, syntactic complexity, semantic representations, and transformer-based models to detect AI-generated writing.

The project consists of five tasks:

- Building an authorship-based dataset
- Analyzing stylistic differences
- Training multiple AI detectors
- Explaining model predictions
- Attempting to bypass the detector using a Genetic Algorithm

---

# Task 0: The Library of Babel

## Objective

Construct a dataset where the **primary distinguishing factor is authorship rather than topic**.

### Class 1 – Human Written Text

- Download novels from **two authors** from Project Gutenberg.
- Clean and preprocess the text.
- Remove Project Gutenberg headers and footers.
- Split the novels into paragraphs.
- Extract **5–10 core topics** from each book.

Example topics include:

- Ethics of Science
- Loneliness
- Love and Sacrifice
- Industrial Society
- Family Relationships
- War
- Justice
- Nature
- Social Class
- Human Ambition

---

### Class 2 – AI Generated Text

Using the **Gemini API**:

- Generate **500 paragraphs**
- Each paragraph should contain **100–200 words**
- Use the exact same extracted topics
- Do **not** imitate any author's writing style

---

### Class 3 – AI Generated (Author Style)

Again using the **Gemini API**:

- Generate **500 paragraphs**
- Same topics as Class 1
- Prompt Gemini to imitate the writing style of the selected author

---

## Final Dataset

The dataset consists of three classes:

| Class | Description |
|--------|-------------|
| Class 1 | Human-written paragraphs |
| Class 2 | AI-generated paragraphs |
| Class 3 | AI-generated paragraphs mimicking the author's style |

---

# Task 1: The Fingerprint

## Objective

Before training any classifier, prove that the three classes are **mathematically distinguishable** through linguistic analysis.

---

## 1. Lexical Richness

### Type-Token Ratio (TTR)

Measures vocabulary diversity.

\[
TTR=\frac{\text{Unique Words}}{\text{Total Words}}
\]

Higher values generally indicate richer vocabulary.

---

### Hapax Legomena

Count the number of words appearing **exactly once** in a 5,000-word sample.

Human writing generally contains more Hapax Legomena than AI-generated text.

---

## 2. Syntactic Complexity (SpaCy / NLTK)

### Part-of-Speech Distribution

Calculate:

- Number of adjectives
- Number of nouns

Compute:

\[
\frac{\text{Adjectives}}{\text{Nouns}}
\]

This helps determine whether AI tends to over-describe compared to humans.

---

### Dependency Tree Depth

Using SpaCy:

- Parse every sentence
- Calculate average dependency tree depth

Deeper trees generally indicate more syntactically complex writing.

---

## 3. Punctuation Density

Analyze punctuation usage, including:

- Semicolons
- Commas
- Em dashes
- Colons
- Exclamation marks
- Question marks

Visualize using a heatmap.

---

## 4. Readability

Calculate:

- Flesch Reading Ease
- Flesch-Kincaid Grade Level

These metrics estimate the reading complexity of each text.

---

# Task 2: The Multi-Tiered Detective

## Objective

Train three increasingly sophisticated detectors to distinguish human-written text from AI-generated text.

---

## Tier A – The Statistician

Model:

- Random Forest
- OR XGBoost

Input:

Only the handcrafted numerical features extracted in Task 1.

Example features:

- TTR
- Hapax Legomena
- POS ratios
- Dependency depth
- Readability scores
- Punctuation statistics

---

## Tier B – The Semanticist

Model:

Feedforward Neural Network

Input:

Average pretrained word embeddings such as:

- GloVe
- FastText

This detector focuses on semantic information instead of handcrafted statistics.

---

## Tier C – The Transformer

Fine-tune one of:

- distilbert-base-uncased
- roberta-base

using **LoRA (Low-Rank Adaptation)**.

This detector should capture deep contextual writing patterns.

---

## Negative Results

If the models achieve poor accuracy (e.g., around 50%), document the findings.

Possible reasons include:

- AI writing closely resembles human writing
- Topics dominate style
- Features are insufficient
- Dataset imbalance
- Overlapping writing styles

Negative findings are considered valid research outcomes.

---

# Task 3: The Smoking Gun

## Objective

Explain **why** the model classified a paragraph as AI-generated.

---

## Saliency Mapping

Use:

- SHAP
- Captum

Highlight words contributing most strongly to the AI prediction.

---

## Findings

Investigate whether the model relies on:

- Specific AI-associated words
- Sentence rhythm
- Repetition
- Vocabulary patterns
- Structural consistency

Examples of common AI markers include:

- tapestry
- delve
- testament
- furthermore
- moreover

---

## Error Analysis

Analyze at least **three misclassified human paragraphs**.

Possible explanations:

- Excessive repetition
- Highly formal writing
- Unusual vocabulary
- Overly structured prose

Similarly, analyze AI-generated paragraphs that were classified as human.

---

# Task 4: The Turing Test

## Objective

Attempt to generate AI-written text that the detector classifies as **human-written**.

---

## Genetic Algorithm Workflow

### Step 1 – Initial Population

Generate **10 AI paragraphs** using Gemini.

---

### Step 2 – Fitness Function

Evaluate each paragraph using the best detector.

Fitness Score:

Human probability predicted by the classifier.

---

### Step 3 – Selection

Keep the **top three** paragraphs with the highest human probability.

---

### Step 4 – Mutation (LLM-as-Mutator)

Use Gemini to rewrite the selected paragraphs with prompts such as:

- Rewrite the paragraph while changing sentence rhythm.
- Keep the vocabulary but alter sentence structure.
- Introduce subtle grammatical inconsistencies.
- Add a rare archaic word.

---

### Step 5 – Iteration

Repeat the process for **5–10 generations**.

---

## Goal

Produce a machine-written paragraph with:

> **Human confidence score greater than 90%**

---

## Personal Test

Evaluate your own writing.

For example:

- Statement of Purpose (SOP)
- Personal essay
- Research report

### If classified as AI

Investigate why.

Then manually revise the text to make it appear more human.

---

### If classified as Human

Attempt the opposite experiment:

Rewrite the paragraph in an exaggerated LLM style by making it:

- Overly helpful
- Highly structured
- Repetitive
- Excessively formal

Then test whether the detector is fooled.

---

# Expected Deliverables

- Cleaned human-authored dataset
- AI-generated dataset
- AI-generated author-style dataset
- Topic extraction pipeline
- Feature extraction scripts
- Exploratory data analysis
- Statistical comparison of writing styles
- Random Forest/XGBoost classifier
- Feedforward Neural Network classifier
- LoRA fine-tuned Transformer classifier
- SHAP/Captum interpretability analysis
- Error analysis report
- Genetic Algorithm implementation
- Final evaluation and discussion

---

# Technologies

- Python
- Gemini API
- Project Gutenberg
- Pandas
- NumPy
- SpaCy
- NLTK
- Scikit-learn
- XGBoost
- PyTorch
- Hugging Face Transformers
- PEFT (LoRA)
- SHAP
- Captum
- Matplotlib
- Seaborn

---

# Project Goal

The ultimate objective of this project is not merely to detect AI-generated text, but to understand the subtle stylistic fingerprints that distinguish human and machine writing. Through statistical analysis, deep learning, explainable AI, and adversarial optimization, this project explores the evolving boundary between authentic human expression and increasingly sophisticated language models.
