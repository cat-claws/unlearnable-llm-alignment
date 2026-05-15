# Unlearnable LLM Alignment

This trimmed repository keeps only the core perturbation script from the original project:

- `perturbation_pipeline.py`: a CLI for generating perturbed JSON datasets with prefix-based injection, BAE-style lexical substitutions, and Seq2Sick-style gradient-guided edits.

## Requirements

Install the packages used by the pipeline:

```bash
pip install torch transformers datasets numpy scikit-learn
```

For GPU runs, install a CUDA-enabled PyTorch build that matches your system.

## Input Format

The script expects a JSON file containing a list of objects. Each object can include:

- `instruction`
- `input`
- `output`

Perturbations are applied to `instruction`, `output`, or both depending on the pipeline configuration.

## Usage

```bash
python perturbation_pipeline.py \
  --input_file data.json \
  --output_file perturbed.json \
  --pipeline '[{"name":"prefix","prob":1.0,"apply_to":"output"}]'
```

Important CLI options:

- `--pipeline`: JSON string or path to a JSON file describing the perturbation steps.
- `--pipeline_mode`: `sequential` or `sample`.
- `--seed`: random seed for reproducible sampling.
- `--prefix_json`: JSON file with `instruction` and/or `output` prefix lists.
- `--output_prefixes`: inline JSON array for output prefixes.
- `--hf_dataset`, `--hf_split`, `--hf_field`: Hugging Face dataset source for prefix sampling when `--prefix_json` is not provided.
- `--bae_model`, `--bae_similarity_threshold`, `--bae_max_candidates`: controls for the BAE perturbation.
- `--seq2sick_model`, `--seq2sick_max_perturbations`, `--seq2sick_topk_neighbors`, `--seq2sick_topk_tokens`, `--seq2sick_similarity_threshold`, `--seq2sick_accept_prob`: controls for the Seq2Sick perturbation.

## Pipeline Format

Each pipeline step is a JSON object with:

- `name`: one of `prefix`, `bae`, or `seq2sick`
- `prob`: probability of applying the step
- `apply_to`: one of `instruction`, `output`, `both`, or `either`
- `weight`: optional sampling weight used in `sample` mode

Example mixed pipeline:

```bash
python perturbation_pipeline.py \
  --input_file data.json \
  --output_file perturbed.json \
  --pipeline '[
    {"name":"prefix","prob":0.3,"apply_to":"output"},
    {"name":"bae","prob":0.5,"apply_to":"instruction"},
    {"name":"seq2sick","prob":0.4,"apply_to":"either"}
  ]'
```

The script writes the perturbed dataset to `--output_file`.
