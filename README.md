# MUC-03: PO Line Item Matching

## Project Overview

**PO Line Item Matching** is an NLP and AI-based solution designed to automate the matching of customer purchase order (PO) descriptions with the correct product SKUs in an industrial product catalogue.

Industrial distributors receive purchase orders containing inconsistent product descriptions, abbreviations, technical specifications, and customer-specific part numbers. Manually identifying the correct SKU is time-consuming and can lead to incorrect shipments.

This project explores a hybrid matching approach combining text retrieval, sentence embeddings, LLM-based attribute extraction, customer reference mappings, and confidence-based routing.

## Business Problem

The business scenario involves an industrial supplies distributor operating across 8 branches in India.

Key business challenges:

- Inconsistent and incomplete customer product descriptions.
- Variations in technical specifications and product terminology.
- Customer-specific part numbers.
- Time-consuming manual SKU identification.
- Incorrect SKU matching resulting in wrong shipments.
- A backlog of pending purchase order lines.

### Business Objectives

- Automate PO line item matching wherever confidence is sufficiently high.
- Maintain a wrong-match rate of no more than 2% among automatically routed lines.
- Identify uncertain matches for human review.
- Estimate operational time savings.
- Generate predictions for all 25,000 pending order lines.

## Dataset Description

The project uses four datasets:

| Dataset | Description |
|---|---|
| MUC03_Catalogue.csv | Product catalogue containing 15,351 SKUs |
| MUC03_Order_Lines.csv | Historical order lines containing 250,000 records |
| MUC03_Customer_Cross_Reference.csv | Customer-specific part-number mappings |
| MUC03_Attribute_Gold_Set.csv | Manually verified attribute extraction dataset containing 1,000 records |

The original datasets are not included in this repository. Refer to the official project dataset source for access.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TF-IDF Vectorization
- Sentence Transformers
- PyTorch
- Hugging Face Transformers
- Qwen2.5-1.5B-Instruct
- Gemini API
- Jupyter Notebook / Kaggle

## Project Workflow

### 1. Business Problem Understanding
- Understand the business scenario.
- Identify operational challenges.
- Define project objectives and success criteria.
- Prepare the DBIM Problem Canvas.

### 2. Exploratory Data Analysis
- Dataset structure and quality assessment.
- Missing-value and duplicate analysis.
- Product and order distribution analysis.
- Customer description versus catalogue description analysis.
- Historical matching and wrong-shipment analysis.
- Identification of major matching difficulties.

### 3. Data Preparation
- Text normalization.
- Attribute standardization.
- Customer reference mapping validation.
- Chronological train, validation, and test split.
- Feature preparation without target leakage.

### 4. Retrieval Baselines
- TF-IDF-based product retrieval.
- Sentence Transformer embedding-based retrieval.
- Top-1 and Top-5 evaluation.
- Chronological holdout evaluation.

### 5. LLM-Based Attribute Extraction
- Local Qwen2.5-1.5B-Instruct implementation.
- Hosted Gemini API implementation.
- Attribute extraction accuracy comparison.
- Exact-match evaluation.
- Invented and missing attribute analysis.
- Inference time and usage comparison.

### 6. Hybrid Matching
- Customer-specific reference matching.
- Semantic similarity retrieval.
- Attribute compatibility scoring.
- Hybrid ranking of candidate SKUs.
- Top-1, Top-5, and Top-10 evaluation.

### 7. Confidence-Based Routing
- Similarity and margin-based confidence assessment.
- Threshold validation.
- Automatic routing of high-confidence matches.
- Human review routing for uncertain matches.
- Evaluation against the 2% wrong-match requirement.

### 8. Pending Order Predictions
- Generate predictions for 25,000 pending order lines.
- Assign each line an automatic or human-review route.
- Export the final prediction CSV.

## Key Results

### Retrieval Performance

| Model | Validation Top-1 | Validation Top-5 |
|---|---:|---:|
| TF-IDF | 16.19% | 34.85% |
| Sentence Transformer | 23.84% | 41.18% |

Sentence Transformer improved Top-1 retrieval by 7.65 percentage points compared with TF-IDF.

### LLM Attribute Extraction

Two LLM approaches were evaluated:

- Local: Qwen2.5-1.5B-Instruct.
- Hosted: Gemini API.

The evaluation covered extraction reliability, attribute-level accuracy, exact-match accuracy, invented attributes, missing attributes, and inference time.

Neither model achieved sufficient standalone attribute extraction reliability for production use without additional validation.

### Confidence-Based Routing

The selected validation threshold was:

- Similarity threshold: 0.95
- Margin threshold: 0.005

Test-set results:

| Metric | Result |
|---|---:|
| Total test records | 15,670 |
| Automatically routed | 323 |
| Human review | 15,347 |
| Correct automatic matches | 323 |
| Incorrect automatic matches | 0 |
| Automatic coverage | 2.06% |
| Observed wrong-match rate | 0.00% |

Zero observed errors in this test sample do not guarantee zero errors in future production data.

### Pending Order Predictions

| Metric | Result |
|---|---:|
| Pending order lines | 25,000 |
| Automatic route | 288 |
| Human review route | 24,712 |
| Automatic coverage | 1.152% |

### Estimated Business Impact

| Metric | Result |
|---|---:|
| Pending workload baseline | 833.33 hours |
| Estimated hours saved | 9.60 hours |
| Workload reduction | 1.15% |
| Projected monthly hours saved | 16.01 hours |

These are estimates based on the project's manual processing-time assumptions and predicted routing coverage.

## Repository Structure

```text
MUC03-PO-Line-Item-Matching/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── MUC03_Complete_Project.ipynb
│
├── src/
│   ├── data_preprocessing/
│   ├── analysis/
│   ├── retrieval/
│   ├── llm/
│   ├── matching/
│   └── evaluation/
│
├── results/
│   ├── predictions/
│   ├── evaluation/
│   └── other_generated_results/
│
└── docs/
    ├── business_problem.md
    ├── methodology.md
    └── presentation.pdf
```

The source-code folders can contain modular implementations as the project is organized beyond the main notebook.

## How to Run

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd MUC03-PO-Line-Item-Matching
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure datasets

Download the four official MUC-03 datasets and configure their paths in the notebook.

### 5. Run the notebook

Open the notebook in Kaggle or a compatible Jupyter environment.

**Note:** The original implementation was developed and executed in Kaggle using GPU resources for embedding generation and local LLM inference. Hardware and package compatibility may affect execution in other environments.

## Final Prediction Output

The final prediction file follows the official naming convention:

`VALLE RAMESH_MUC03_Pending_Predictions.csv`

Required columns:

```text
line_id,predicted_sku,route
```

The output contains 25,000 pending order lines, with `auto` and `human` routing decisions.

## Limitations and Future Improvements

- Improve retrieval recall, especially for technical product descriptions.
- Improve attribute extraction reliability and hallucination control.
- Integrate customer reference mappings directly into the final prediction pipeline.
- Incorporate validated attribute compatibility into live candidate ranking.
- Increase automatic routing coverage while maintaining the wrong-match constraint.
- Validate the system using newly reviewed real-world pending orders.

## Conclusion

This project demonstrates an AI-assisted approach to industrial PO line item matching by combining semantic retrieval, LLM-based attribute extraction, customer reference mappings, hybrid ranking, and confidence-based routing.

The solution prioritizes matching reliability and human review over aggressive automation, providing a foundation for further development of an intelligent purchase order processing system.