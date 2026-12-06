# Named Entity Recognition on Few-NERD

A group project evaluating pretrained Named Entity Recognition models on a 1,000-row validation slice of the Few-NERD dataset (`DFKI-SLT/few-nerd`, `supervised` configuration).

## Overview
Our team evaluates fine-grained and coarse entity classification on English Wikipedia and news-style sentences:
* **Main model:** `guishe/nuner-v2_fewnerd_fine_super` evaluated across 66 fine-grained entity tags and 8 coarse categories.
* **Comparison model 1:** `guishe/nuner-v1_fewnerd_coarse_super` evaluated on the 8 coarse categories and 3 shared categories.
* **Comparison model 2:** `dslim/distilbert-NER` evaluated on the 3 shared categories (`person`, `location`, `organization`) to compare label schema alignment against model size.
All of the models are from Hugging Face.

## Repository Structure
```text
few-nerd-ner-project/
├── README.md
├── requirements.txt
├── notebook/
│   └── Final_Project_NER.ipynb
├── results/
   ├── figures/
   └── evaluation_summary.csv
   └── true_vs_pred_comparison.csv
```

## Dataset
Dataset: Few-NERD (`DFKI-SLT/few-nerd`, supervised configuration)

Source link: https://huggingface.co/datasets/DFKI-SLT/few-nerd

Usage: Loaded directly through the Hugging Face datasets library in the notebook using a 1,000-row validation slice (id, tokens, ner_tags, and fine_ner_tags). No raw dataset files are stored in this repository.

## Results
Evaluation metrics and summary tables are saved in results/evaluation_summary.csv and displayed inside notebook/Final_Project_NER.ipynb.

Charts and visual comparisons are saved under results/figures/.

## How to Run
1. Open notebook/Final_Project_NER.ipynb in Google Colab (or clone this repository and open it in Jupyter).

2. Install the dependencies from requirements.txt if running locally:
   pip install -r requirements.txt

3. Run the notebook cells in order from top to bottom.

## AI Usage
Google Gemini was used as an AI assistant to help with parts of the coding and also to help structure the workflow.
