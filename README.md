# MUC-03: PO Line Item Matching

## 1. Project Overview

**PO Line Item Matching** is an NLP and AI-based solution designed to automate the matching of customer purchase order (PO) descriptions with the correct product SKUs in an industrial product catalogue.

Industrial distributors receive purchase orders containing inconsistent product descriptions, abbreviations, technical specifications, and customer-specific part numbers. Manually identifying the correct SKU is time-consuming and can lead to incorrect shipments.

This project explores an AI-assisted matching approach combining text retrieval, sentence embeddings, LLM-based attribute extraction, customer reference mappings, hybrid ranking, and confidence-based routing.

## 2. Business Problem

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

## 3. Dataset Description

The project uses four datasets provided for the MUC-03 use case.

| Dataset | Description | Records |
|---|---|---:|
| MUC03_Catalogue.csv | Industrial product catalogue | 15,351 |
| MUC03_Order_Lines.csv | Historical purchase order lines | 250,000 |
| MUC03_Customer_Cross_Reference.csv | Customer-specific part-number mappings | 4,252 |
| MUC03_Attribute_Gold_Set.csv | Manually verified attribute extraction dataset | 1,000 |

All four original datasets are included in the `data/` directory.

The official use-case assignment document is also included in the same directory.

## 4. Technologies Used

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
- Jupyter Notebook
- Kaggle Notebook Environment

## 5. Project Workflow

### 5.1 Business Problem Understanding

- Understand the business scenario.
- Identify operational challenges.
- Define project objectives and success criteria.
- Prepare the DBIM Problem Canvas.

### 5.2 Exploratory Data Analysis

- Dataset structure and quality assessment.
- Missing-value and duplicate analysis.
- Product and order distribution analysis.
- Customer description versus catalogue description analysis.
- Historical matching and wrong-shipment analysis.
- Identification of major matching difficulties.

### 5.3 Data Preparation

- Text normalization.
- Attribute standardization.
- Customer reference mapping validation.
- Chronological train, validation, and test split.
- Feature preparation without target leakage.

### 5.4 Retrieval Baselines

- TF-IDF-based product retrieval.
- Sentence Transformer embedding-based retrieval.
- Top-1 and Top-5 evaluation.
- Chronological holdout evaluation.

### 5.5 LLM-Based Attribute Extraction

- Local Qwen2.5-1.5B-Instruct implementation.
- Hosted Gemini API implementation.
- Attribute extraction accuracy comparison.
- Exact-match evaluation.
- Invented and missing attribute analysis.
- Inference time and usage comparison.

### 5.6 Hybrid Matching

- Customer-specific reference matching.
- Semantic similarity retrieval.
- Attribute compatibility scoring.
- Hybrid ranking of candidate SKUs.
- Top-1, Top-5, and Top-10 evaluation.

### 5.7 Confidence-Based Routing

- Similarity and margin-based confidence assessment.
- Threshold validation.
- Automatic routing of high-confidence matches.
- Human review routing for uncertain matches.
- Evaluation against the 2% wrong-match requirement.

### 5.8 Pending Order Predictions

- Generate predictions for 25,000 pending order lines.
- Assign each line an automatic or human-review route.
- Export the final prediction CSV.

## 6. Key Results

### 6.1 Retrieval Performance

| Model | Validation Top-1 | Validation Top-5 |
|---|---:|---:|
| TF-IDF | 16.19% | 34.85% |
| Sentence Transformer | 23.84% | 41.18% |

Sentence Transformer improved Top-1 retrieval by 7.65 percentage points compared with TF-IDF.

### 6.2 LLM Attribute Extraction

Two LLM approaches were evaluated:

- Local: Qwen2.5-1.5B-Instruct.
- Hosted: Gemini API.

The evaluation covered extraction reliability, attribute-level accuracy, exact-match accuracy, invented attributes, missing attributes, and inference time.

Neither model achieved sufficient standalone attribute extraction reliability for production use without additional validation.

### 6.3 Confidence-Based Routing

Selected validation thresholds:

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

### 6.4 Pending Order Predictions

| Metric | Result |
|---|---:|
| Pending order lines | 25,000 |
| Automatic route | 288 |
| Human review route | 24,712 |
| Automatic coverage | 1.152% |

### 6.5 Estimated Business Impact

| Metric | Result |
|---|---:|
| Pending workload baseline | 833.33 hours |
| Estimated hours saved | 9.60 hours |
| Workload reduction | 1.15% |
| Projected monthly hours saved | 16.01 hours |

These are estimates based on the project's manual processing-time assumptions and predicted routing coverage.

## 7. Repository Structure

```text
Mini_UseCase_MUC03_PO-Line-Item-Matching-main/
│
├── .gitignore
├── README.md
├── requirements.txt
│
├── data/
│   ├── MUC03_Attribute_Gold_Set.csv
│   ├── MUC03_Catalogue.csv
│   ├── MUC03_Customer_Cross_Reference.csv
│   ├── MUC03_Order_Lines.csv
│   ├── MUC03_Path3_PO_Line_Matching 1.docx
│   └── README.md
│
├── notebooks/
│   └── VALLE RAMESH_MUC03_PO_Line_Item_Matching_Complete_Analysis.ipynb
│
├── outputs/
│   ├── .gitkeep
│   └── predictions/
│       └── VALLE RAMESH_MUC03_Pending_Predictions.csv
│
└── results/
    ├── Analysis and evaluation CSV files
    ├── LLM attribute extraction results
    ├── Retrieval and hybrid matching results
    ├── Confidence-based routing results
    ├── Excel evaluation reports
    ├── .virtual_documents/
    └── model_splits/
        ├── pending_data.csv
        ├── test_data.csv
        ├── train_data.csv
        └── validation_data.csv
```

### Directory Description

| Directory / File | Purpose |
|---|---|
| `data/` | Original datasets and official assignment document |
| `notebooks/` | Complete project implementation and analysis |
| `outputs/predictions/` | Final submission prediction CSV |
| `results/` | Intermediate analysis, evaluation, model comparison and generated outputs |
| `results/model_splits/` | Chronologically separated training, validation, test and pending datasets |
| `requirements.txt` | Python dependencies |
| `README.md` | Project documentation |

## 8. How to Run the Project

The project was developed and executed using the Kaggle Notebook environment.

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Mini_UseCase_MUC03_PO-Line-Item-Matching-main
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Dataset Paths

For Kaggle, upload or attach the four datasets and configure the dataset directory in the notebook.

For a local environment, update the dataset paths to point to the repository's `data/` directory.

### Step 5: Execute the Notebook

Open the following notebook in Kaggle or a compatible Jupyter environment:

`VALLE RAMESH_MUC03_PO_Line_Item_Matching_Complete_Analysis.ipynb`

**Execution note:** The notebook's prediction-generation section originally saved the file as `MUC03_Pending_Order_Predictions.csv`. After completing execution, the generated CSV was renamed to `VALLE RAMESH_MUC03_Pending_Predictions.csv` to follow the submission naming convention. The prediction data was not modified during renaming.

**Environment note:** Local LLM inference and embedding generation may require additional GPU resources. Execution time and hardware compatibility can vary across environments.

## 9. Final Prediction Output

The final prediction file is available at:

`outputs/predictions/VALLE RAMESH_MUC03_Pending_Predictions.csv`

The output follows the required schema:

```text
line_id,predicted_sku,route
```

It contains exactly 25,000 pending order lines.

Routing values:

- `auto` – High-confidence automatic matching.
- `human` – Requires manual verification.

## 10. Limitations and Future Improvements

- Improve retrieval recall, especially for technical product descriptions.
- Improve attribute extraction reliability and hallucination control.
- Integrate customer reference mappings directly into the final prediction pipeline.
- Incorporate validated attribute compatibility into live candidate ranking.
- Increase automatic routing coverage while maintaining the wrong-match constraint.
- Validate the system using newly reviewed real-world pending orders.

## 11. Conclusion

This project demonstrates an AI-assisted approach to industrial PO line item matching by combining semantic retrieval, LLM-based attribute extraction, customer reference mappings, hybrid ranking, and confidence-based routing.

The solution prioritizes matching reliability and human review over aggressive automation, providing a foundation for further development of an intelligent purchase order processing system.