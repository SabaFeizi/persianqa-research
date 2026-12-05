# PersianQA · Extractive Reading Comprehension

A public research extension of an industrial internship project on Persian question answering. Given a passage and question, the reader returns a verbatim evidence span with character offsets or abstains. The experiments study the quality and resource costs of multilingual encoders and parameter-efficient fine-tuning, alongside a grounded 2026 instruction-model baseline.

[Open the notebook](PersianQA_Research_2026.ipynb)

این پروژه یک سامانهٔ پرسش‌وپاسخ استخراجی فارسی است. مدل از متن داده‌شده پاسخ می‌دهد، موقعیت پاسخ را در متن مشخص می‌کند و می‌تواند در نبود شواهد کافی از پاسخ‌دادن صرف‌نظر کند.

## Run the notebook

The notebook is self-contained. Open it in Jupyter or upload it to Google Colab. Restart the kernel between modes and run the cells in order.

| Mode | Work performed | Requirements |
|---|---|---|
| `offline` | Synthetic Persian examples, deterministic checks and two baselines | Python, notebook kernel |
| `data_only` | Upstream data audit and lexical baseline on the development split | Network or the two public JSON files under `data/` |
| `public_dev` | Fine-tuning, checkpoint selection, calibration and diagnostics on validation | Model dependencies and GPU recommended |
| `public_test` | Apply the fixed experiment protocol and score the official held-out set | Same environment and frozen configuration |

For local model runs, create a Python environment, install a PyTorch 2.10.0 build suitable for your hardware, and install these dependencies. On Colab, the notebook includes the equivalent install command. [Official PyTorch wheel selection](https://pytorch.org/get-started/previous-versions/)

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
python -m notebook
```

For a starter run, choose `public_dev` and keep `mmbert-small-rslora`. Keep the group split seed fixed. To compare LoRA and rsLoRA, add `mmbert-small-lora`. To compare backbones, add `xlmr-base-rslora`. Set `RUN_QWEN = True` for the optional zero-shot experiment. For a comparison across training seeds, use `MODEL_SEEDS = (42, 43, 44)`. `RUN_CHARTS = True` renders the validation coverage–risk and F1 curves.

## Evaluation protocol

```mermaid
flowchart LR
    data[PersianQA passages and questions] --> audit[Audit spans and group by article or passage]
    audit --> train[Training split]
    audit --> val[Validation split]
    audit --> test[Official held-out split]
    train --> reader[Train the extractive reader]
    val --> select[Select the checkpoint and operating point]
    reader --> select
    select --> score[Report metrics and grouped uncertainty]
    test --> score
```

- **Evidence.** Windows refer back to the untouched passage. The predicted start and exclusive end reconstruct the output. The decoder compares the span and null scores within each window.
- **Answerability.** The validation split sets the abstention threshold. Persian-normalized EM and token F1 are reported overall and by answerability, alongside raw EM, coverage, wrong-answer risk and grouped bootstrap intervals.
- **Comparison.** Always-abstain and lexical sentence selection are available without training. mmBERT and XLM-R use a shared protocol. Full fine-tuning, LoRA, rsLoRA and DoRA are available as separate configurations. The prompted Qwen3.5 comparison verifies the generated answer against the passage.
- **Reproducibility.** Each public run writes a report with dataset hashes, split IDs hashed in sorted order, model revisions, software versions, operating points and per-question metrics under `runs/`. The saved reader includes the tokenizer, window settings and threshold.

## Verification status

The notebook's offline checks run without downloads. The pinned upstream data was audited at revision `ba4806eb7894b1e78e214e16e7e717840c129450`. Ten questions from the upstream training data were removed because their group also appeared in the official test set. The resulting split has 7,658 training, 1,340 validation and 930 held-out questions, with zero groups shared across splits. All retained source annotations had valid supplied offsets.

## Colab results

Three epochs of mmBERT-small with rsLoRA on a Tesla T4 (seed 42) achieved **61.80 F1** and **41.94 normalized EM** on 1,340 validation questions. The lexical baseline scored 30.64 F1. The grouped-bootstrap interval was 59.28 to 64.27. Checkpoint and threshold selection used the development split. Official test results remain pending.

[Technical report](TECHNICAL_REPORT.md)

## Attribution and scope

The evaluation uses Ayoubi and Davoodeh's PersianQA. The repository contains code and documentation. The notebook retrieves the upstream data and model weights at runtime. Model and dataset terms are set by their respective publishers. [PersianQA dataset](https://github.com/sajjjadayobi/PersianQA) · [mmBERT](https://arxiv.org/abs/2509.06888) · [XLM-R](https://aclanthology.org/2020.acl-main.747/) · [Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B)

This study measures reading comprehension given a passage. The public dataset is based on Persian Wikipedia, so results have limited coverage of colloquial text and other Persian varieties. The grouped split screens exact canonical passage matches and shared titles. Near-duplicate wording and model pretraining exposure remain possible.


## Project history

This repository is the reference for the PersianQA research project. The earlier ParsBERT/XLM-R transfer prototype belongs to the project history. Its 16-question ParsBERT smoke test checked execution; a full transfer comparison was never measured. The mmBERT Colab run is documented once in the technical report as one public research result.

[Recorded Colab execution](https://colab.research.google.com/drive/1pnhEi9puR9UUPzzVgeNekZOc_NUtc2FO)
