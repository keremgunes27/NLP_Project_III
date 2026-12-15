# NLP Project III – Long Document Summarization and Context Window Management

**Author:** Kerem Güneş  
**Student ID:** 2022555030  
**Course:** CEN471 – Natural Language Processing  
**University:** Çukurova University  

---

## 1. Project Overview

This project focuses on long document summarization and context window management using a locally deployed Large Language Model (LLM).

The main objective is to summarize documents that exceed the model's context window using a Map-Reduce approach. Different chunk sizes are tested and compared with a direct summarization baseline.

The experiments use the research paper **"A Survey of Large Language Models" (2023)**, which consists of 144 pages.

All model inference is performed locally using Ollama without relying on cloud-based LLM APIs.

## 2. Model and Environment

| Parameter | Configuration |
|---|---|
| Model | Qwen2.5-7B-Instruct |
| Quantization | Q4_K_M |
| Runtime | Ollama 0.40.17 |
| Context Window | 8,192 tokens |
| Temperature | 0.2 |
| Random Seed | 42 |
| Hardware | Apple M1 Pro, 16 GB RAM |

The original document contains approximately 254,732 tokens, exceeding the configured context window.

## 3. Methodology

Three summarization configurations are evaluated.

### 3.1 Baseline Summarization

The first 6,500 tokens of the original document are directly provided to the model without chunking or Map-Reduce processing.

### 3.2 Map-Reduce with 4,000-token Chunks

- The document is divided into 89 chunks.
- Each chunk is independently summarized during the Map phase.
- The resulting summaries are combined through hierarchical Reduce processing.

### 3.3 Map-Reduce with 2,000-token Chunks

- The document is divided into 190 chunks.
- Each chunk is independently summarized.
- A multi-level hierarchical Reduce process combines the summaries to fit within the context window.

## 4. Evaluation

Generated summaries are evaluated against the original paper's abstract using:

- ROUGE-1
- ROUGE-2
- ROUGE-L

A controlled Lost in the Middle experiment is also conducted. A target fact is placed at the beginning, middle, and end of a context to evaluate positional retrieval.

## 5. Experimental Results

### 5.1 ROUGE Comparison

| Method | ROUGE-1 | ROUGE-2 | ROUGE-L |
|---|---:|---:|---:|
| Baseline | 0.4333 | 0.1408 | 0.1920 |
| Map-Reduce (4000) | 0.3158 | 0.0463 | 0.1207 |
| Map-Reduce (2000) | 0.2896 | 0.0647 | 0.1311 |

The baseline achieved the highest scores across all three metrics. However, it processed only the beginning of the document, whereas Map-Reduce processed the complete extracted document.

The 4,000-token configuration achieved a higher ROUGE-1 score, while the 2,000-token configuration achieved higher ROUGE-2 and ROUGE-L scores compared with the other Map-Reduce configuration.

### 5.2 Processing Performance

| Configuration | Number of Chunks | Map Processing Time |
|---|---:|---:|
| 4,000-token chunks | 89 | 1,548.08 seconds |
| 2,000-token chunks | 190 | 1,952.41 seconds |
| Baseline | — | 63.05 seconds |

### 5.3 Lost in the Middle

The controlled positional retrieval experiment achieved 3 out of 3 correct responses.

The model successfully retrieved the target information from the beginning, middle, and end positions. No clear positional retrieval failure was observed under the tested conditions.

## 6. Project Structure

```text
NLP_Project_III/
├── data/
│   ├── article.pdf
│   ├── source.txt
│   └── reference_summary.txt
├── notebooks/
│   └── summarization.ipynb
├── outputs/
│   ├── results/
│   │   ├── chunks.json
│   │   ├── chunk_size_comparison.csv
│   │   ├── lost_in_the_middle_results.csv
│   │   └── rouge_results.csv
│   └── summaries/
│       ├── baseline_summary.txt
│       ├── final_master_summary.txt
│       ├── final_master_summary_2000.txt
│       ├── full_map.json
│       ├── full_map_2000.json
│       ├── intermediate_summaries.json
│       ├── intermediate_summaries_2000.json
│       └── second_level_2000.json
├── report/
│   └── NLP_Project_III_Report.pdf
├── requirements.txt
├── README.md
└── .gitignore
```

## 7. Installation and Usage

### Prerequisites

- Python 3.10 or later
- Ollama
- Jupyter Notebook

### 1. Clone the repository

```bash
git clone https://github.com/keremgunes27/NLP_Project_III.git
cd NLP_Project_III
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Install and download the model

Install Ollama from [ollama.com](https://ollama.com/).

Download the model:

```bash
ollama pull qwen2.5:7b-instruct-q4_K_M
```

### 4. Prepare the source document

Download the original research paper:

https://arxiv.org/abs/2303.18223

Place the PDF in the `data/` directory as `article.pdf`.

The notebook extracts the PDF text and creates `source.txt`.

### 5. Run the notebook

```bash
jupyter notebook notebooks/summarization.ipynb
```

Run the notebook cells sequentially to reproduce the preprocessing, chunking, summarization, and evaluation experiments.

## 8. Limitations

- ROUGE measures lexical overlap and does not fully capture semantic similarity or factual consistency.
- The original abstract may not represent all topics in the full research paper.
- The original document contains references that can influence summaries generated from later chunks.
- The Lost in the Middle experiment uses one target fact and three positional trials.
- The two chunk-size configurations use different hierarchical reduction depths.

## 9. References

Zhao, W. X., et al. (2023). *A Survey of Large Language Models*. arXiv:2303.18223.

https://arxiv.org/abs/2303.18223

Lin, C.-Y. (2004). ROUGE: A Package for Automatic Evaluation of Summaries.

Liu, N. F., et al. (2024). Lost in the Middle: How Language Models Use Long Contexts.