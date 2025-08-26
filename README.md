# FLAME: Explainable Fault Localization for Programming Assignments via LLM-Guided Annotation

```plaintext
FLAME/
├── data/                     # Placeholder for datasets
│   └── {PROJECT}/            # (e.g., data_structures or compiler_technology)
│       ├── buggy/            # Contains subdirectories for each problem, then each student
│       ├── reference/        # Contains reference solutions for embedding comparison
│       └── problem/          # Contains problem descriptions and test cases
├── util/                     # Utility scripts
│   ├── config.py             # Configuration for project paths
│   ├── openai_util.py        # Utilities for interacting with LLM APIs (OpenAI, Claude, DeepSeek)
│   ├── program_runner_ct.py  # Utilities to compile/run C/C++/Java programs (for compiler_technology)
│   ├── program_runner_ds.py  # Utilities to compile/run C programs (for data_structures)
│   └── prompt_util.py        # Scripts for generating prompts for LLMs
├── clean.py                  # Script to clean generated intermediate files
├── evaluation.py             # Script for evaluating fault localization results and generating vote results
├── fault_location.py         # Script for fault location annotation
├── generate_embedding.py     # Script to generate code embeddings for reference retrieval
├── generate_error_message.py # Script to generate error messages from test case execution
├── generate_file_line_map.py # Script to map lines in concatenated files (for compiler_technology)
├── generate_ground_truth.py  # Script to generate ground truth fault locations by diffing two submissions
├── main.py                   # Main script to run the complete FLAME pipeline
├── requirements.lock         # Locked Python dependencies
└── requirements.txt          # Python dependencies
```

## Setup

**1\. Install Dependencies**

```sh
pip install -r requirements.txt # or requirements.lock
```

**2\. Set Environment Variables**

The script `util/openai_util.py` requires API keys and base URLs for different LLM providers. Set these as environment variables:

- `OPENAI_API_KEY`, `OPENAI_BASE_URL` (for OpenAI models)
- `CLAUDE_API_KEY`, `CLAUDE_BASE_URL` (for Anthropic Claude models)
- `DEEPSEEK_API_KEY`, `DEEPSEEK_BASE_URL` (for DeepSeek models)

The script `util/config.py` requires the `PROJECT` environment variable to be set to determine the dataset being processed (e.g., `data_structures` or `compiler_technology`).

You can also use an .env file, as shown below:

```sh
# "data_structures" or "compiler_technology"
PROJECT="data_structures"

# OpenAI API (for text-embedding-3-small)
OPENAI_BASE_URL="https://api.openai.com/v1/"
OPENAI_API_KEY="sk-your-api-key"

# Claude API (for claude-3-7-sonnet-20250219)
CLAUDE_BASE_URL="https://api.anthropic.com/v1/"
CLAUDE_API_KEY="sk-your-api-key"

# DeepSeek API (for deepseek-chat and deepseek-reasoner)
DEEPSEEK_BASE_URL="https://api.deepseek.com"
DEEPSEEK_API_KEY="sk-your-api-key"
```

**3\. Prepare the Dataset**

Extract `PADefects.zip` to `data/`. For a project (e.g., `data_structures`), paths are typically `data/data_structures/buggy/`, `data/data_structures/reference/`, and `data/data_structures/problem/`.

## Running FLAME

The main pipeline is orchestrated by `main.py`. Ensure the `PROJECT` environment variable is set correctly.

```sh
python3 main.py
```

The pipeline performs the following steps depending on the `PROJECT` type:

**1\. Generate Ground Truth** (`generate_ground_truth.py`)

- Creates `buggy.json` for each submission, containing language information and ground truth faulty lines by comparing the buggy version with a correct version.

**2\. Generate Error Messages** (`generate_error_message.py`)

- Runs buggy programs against test cases.
- For `data_structures`: Uses `util/program_runner_ds.py`.
- For `compiler_technology`: Uses `util/program_runner_ct.py`.
- Saves detailed error information (e.g., compile error, runtime error, wrong answer with input/output/expected) into `error_message.json`.

**3\. Generate Embeddings** (`generate_embedding.py`)

- (Primarily for `data_structures`)
- Generates embeddings for buggy programs (`buggy-embedding.pkl`) and reference programs (`correct-embedding.pkl`) using an OpenAI embedding model.

**4\. Generate File Line Map** (`generate_file_line_map.py`)

- (Primarily for `compiler_technology`)
- For multi-file projects, creates `file_line_map.json` which maps original file names and their line ranges to a concatenated single text representation (`buggy.txt`). This `buggy.txt` is then used as input to the LLMs.

**5\. Fault Location** (`fault_location.py`)

- This is the core LLM annotation step.
- Iterates through a list of LLMs (e.g., Claude, DeepSeek variants) and performs multiple annotation rounds for each.
- Constructs prompts using `util/prompt_util.py` incorporating the problem description, error messages, source code, and (if enabled) reference programs.
- Calls LLM APIs via `util/openai_util.py`.
- Saves the LLM's annotated output (source code with `// @@ reason` markers) to files like `buggy-{model_tag}-{round_num}.{ext}`.

**6\. Evaluation & Voting** (`evaluation.py`)

- **Generate Vote Results**
  - Parses the annotated files generated by `fault_location.py`.
  - Extracts annotated lines and their reasons.
  - Calculates weights for each annotation based on the number of lines identified by an LLM in a single run.
  - Aggregates these weighted annotations into `vote_results.json` for each submission. This file contains a ranked list of suspicious lines with their aggregated weights, code, file (if applicable), line number, and reasons from different models.
- **Evaluate**
  - Compares the ranked suspicious lines from `vote_results.json` against the `ground_truth` from `buggy.json`.
  - Calculates and prints top-1, top-3, top-5, and top-10 accuracy metrics.

**7\. Cleanup** (`clean.py`)

- Removes intermediate files generated during the pipeline (e.g., `buggy.json`, `error_message.json`, `buggy-embedding.pkl`, `vote_results.json`, `file_line_map.json`).

## Configuration

- **`util/config.py`**
  - The `PROJECT` environment variable dictates the base paths for data (`BUGGY_PATH`, `REFERENCE_PATH`, `PROBLEM_PATH`).
- **`fault_location.py`**
  - `model_list`: Specifies the LLMs to use for annotation (e.g., `claude-3-7-sonnet-20250219`, `deepseek-chat`, `deepseek-reasoner`).
  - `model_duplicate`: Number of annotation rounds per LLM (default is `2`).
  - `with_problem_description`, `with_reference`, `with_TC`: Booleans to control whether to include these pieces of information in the prompt.
  - `json_output_mode`: If set to `True`, prompts LLMs for JSON output instead of annotation.
  - `file_tag`: Dynamically generated based on model and configuration, used for naming output files.
- **`evaluation.py`**
  - `vote_file_tag_list`: Should correspond to the `file_tag` patterns generated in `fault_location.py` to ensure all LLM outputs are included in voting.
- **`util/openai_util.py`**
  - Contains API client setups. Base URLs and API keys must be configured via environment variables.
- **`util/prompt_util.py`**
  - Defines various prompt generation functions (e.g., `generate_prompt_ds`, `generate_prompt_compile_step_1`, `generate_prompt_compile_step_2`). These can be customized if different prompting strategies are desired.

## Dataset

This work introduces **PADefects**, a dataset for evaluating fault localization techniques. The dataset consists of two subsets:

- **PADefects-DS**: 1,500 single-file C submissions for *Data Structures* problems. 
- **PADefects-CT**: 432 project-level C++/Java submissions for *Compiler Technology* problems. 
