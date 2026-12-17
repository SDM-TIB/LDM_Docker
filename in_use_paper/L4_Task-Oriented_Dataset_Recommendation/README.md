# LDM Semantic Annotator

The LDM Semantic Annotator maps heterogeneous dataset subject-area metadata to a standardized taxonomy of scientific fields. This repository evaluates the approach using the ORKG taxonomy.

## Overview

Dataset sources often describe the same subject area in different ways. Metadata may contain classification codes, labels, domain-specific terms, outdated or localized terms, or no annotation. These differences make consistent classification and cross-source comparison difficult.

This project focuses on the **subject-area** metadata field. Subject-area values were cleaned and preprocessed before the evaluation.

![LDM Semantic Annotator workflow: heterogeneous subject-area metadata is mapped to a standardized taxonomy](images/lifecycle.png)

## Method

The pipeline combines four stages:

1. **Semantic representation** – Encode subject-area terms and taxonomy entries with a pretrained embedding model.
2. **Candidate retrieval** – Retrieve the most similar taxonomy entries using vector similarity.
3. **Knowledge enrichment** – Add relevant Wikidata information to subject areas and taxonomy entries when available.
4. **LLM disambiguation** – Use a zero-shot language model to select the best match from the retrieved candidates.

The embedding model is used for candidate retrieval and is not fine-tuned for this task. Although this evaluation uses ORKG, the approach can be adapted to other taxonomies.

## Evaluation

The evaluation uses a manually labeled collection of **194,277 LDM records**, mapped to the ORKG taxonomy and covering **117 subject areas**.

Performance is measured using:

- **Accuracy**
- **Macro-F1**
- **Hit@K** – whether the correct taxonomy category appears among the top *K* candidates.

Results may vary slightly between runs because of differences in LLM inference.

## Installation

Clone the repository and install its dependencies:

```bash
git clone <your-repo-url>
cd <your-repo-name>
pip install -r requirements.txt
```

## Input files

The pipeline uses the following files by default:

| Setting | Default file | Purpose |
|---|---|---|
| `SUBJECT_AREA_FILE` | `test_set.csv` | Subject-area terms to classify |
| `TAXONOMY_FILE` | `Checked_enriched_hierarchical_taxonomy.json` | Target taxonomy |
| `TAXONOMY_WIKIDATA_FILE` | `enriched_taxonomy_wikidata_qid_info` | Wikidata information for taxonomy entries |
| `TERM_DISAMBIGUATION_FILE` | `enriched_subject_area_wikidata_qid_info` | Wikidata information for subject-area terms |

The Wikidata loader supports CSV and JSON files. Update the file settings if your input files use different names or locations.

## Configuration

### API credentials

Create a `.env` file in the project root and add the credential required by your selected LLM provider.

```dotenv
# OpenRouter
OpenRouter_key=your_api_key_here

# Hugging Face
HF_TOKEN=your_api_key_here
```

Use the variable name expected by the provider configuration in the LLM disambiguation module. Check that module if you are unsure which variable is required.

### Main pipeline settings

The following settings control retrieval and processing:

| Setting | Default | Description |
|---|---:|---|
| `TOP_K` | `10` | Number of taxonomy candidates retrieved for each subject area |
| `TEST_SUBJECT_AREA_INDEX` | `None` | Set to an integer to process only one subject-area term |
| `LLM_BATCH_SIZE` | `1` | Number of terms sent in each LLM request |
| `start_point` | `0` | First term to process in the selected chunk |
| `Chunk_size` | `117` | Number of terms to process |
| `SESSION_ID` | Generated session name | Identifier used by the reranking process |

Adjust the chunk settings to run a subset of the data or resume processing in smaller batches. Set the relevant variables in the pipeline configuration before running.

### Embedding model

The default model is:

```text
pritamdeka/S-Scibert-snli-multinli-stsb
```

Other model options listed in `run.py` include:

- `allenai/scibert_scivocab_uncased`
- `sentence-transformers/allenai-specter`
- `sentence-transformers/all-MiniLM-L6-v2`

The maximum sequence length defaults to `64` tokens.

### Optional metadata enrichment

The `EMBED_CONFIG` settings determine which metadata is included when creating embeddings. By default, only names are embedded.

Available Wikidata fields include `label`, `aliases`, `subclass_of`, `description`, and `instance_of`. You can configure the fields used for subject areas and taxonomy entries, whether parent names or descriptions are included, and the maximum description length.

The `LLM_TERM_FIELDS` and `LLM_CANDIDATE_FIELDS` settings control which Wikidata fields are provided to the LLM. The description source can be set to `wikidata`, `taxonomy`, `combined`, or `none`.

For details on the available options, see the configuration definitions in `run.py`.

## Run the pipeline

Run:

```bash
python run.py
```

The pipeline loads the input data and taxonomy, prepares embeddings, creates or reuses the FAISS indexes, retrieves candidate taxonomy entries, enriches the candidates with Wikidata information, and uses the LLM to rerank them. It then evaluates the predictions.

## Output

The pipeline saves the candidate rankings before and after LLM disambiguation:

- `results_beforeLLM_*.json`
- `results_afterLLM_*.json`

It also prints evaluation metrics, including Hit@1, Hit@3, accuracy, and macro-F1.

## Notes

- FAISS indexes are reused only when their saved metadata fingerprint matches the current model and input data. Otherwise, the indexes are rebuilt.
- Wikidata enrichment is optional; missing Wikidata records do not prevent the pipeline from loading.
- Small differences between runs may occur because LLM inference is not always deterministic.
