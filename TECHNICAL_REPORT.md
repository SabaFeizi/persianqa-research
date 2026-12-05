# PersianQA · Technical Report

**Public research extension of an industrial internship project | December 2026**

## Summary

The reader extracts a verbatim answer from a supplied Persian passage and returns its character offsets. It abstains when its best span falls below a validation-selected margin. In a three-epoch Google Colab run on a Tesla T4, mmBERT-small with rank-stabilized LoRA achieved **61.80 Persian token F1** and **41.94 normalized exact match** on 1,340 validation questions. The lexical sentence baseline scored 30.64 F1. The 31.16-point difference describes this development split and seed.

## Data and evaluation

| Split | Questions | Article or passage groups | Role |
|---|---:|---:|---|
| Training | 7,658 | 762 | Fit model parameters |
| Validation | 1,340 | 134 | Select checkpoint and abstention cutoff |
| Official test | 930 | 93 | Reserved for held-out evaluation |

The audit pinned [PersianQA](https://github.com/sajjjadayobi/PersianQA/tree/ba4806eb7894b1e78e214e16e7e717840c129450) and checked answer offsets against untouched source passages. Grouping by article title or canonicalized passage connected ten upstream training questions to official test groups. Those questions were excluded before the development split. No group was shared across the resulting splits. Validation contained 938 answerable and 402 unanswerable questions.

## Method and configuration

The tokenizer builds overlapping windows of up to 384 tokens with 128 tokens of overlap and a 96-token answer cap. A start/end classifier learns valid passage boundaries and a null position. The decoder compares the highest-scoring valid span with the null score from the same window and aggregates by the strongest margin across windows. Outputs preserve original character offsets. Persian normalization is applied for scoring, with raw exact match reported alongside it.

The Colab run used [mmBERT-small](https://huggingface.co/jhu-clsp/mmBERT-small/tree/abc32620dd4f6ab06f5fbe905dc25f310618e09f), [rsLoRA](https://arxiv.org/abs/2312.03732) with rank 16 and alpha 32, a learning rate of 0.0002, training seed 42, and split seed 1701. The runtime reported PyTorch 2.14.1+cu130 and BF16 autocast on a Tesla T4. Training used AdamW, masked span loss and gradient accumulation. The third checkpoint was selected and reloaded before reporting.

## Observed results

| Method | Normalized EM | Persian F1 | Raw EM | Answerable F1 | Unanswerable F1 | Coverage |
|---|---:|---:|---:|---:|---:|---:|
| Always abstain | 30.00 | 30.00 | 30.00 | 0.00 | 100.00 | 0.00% |
| Lexical sentence | 28.36 | 30.64 | 28.13 | 3.58 | 93.78 | 9.48% |
| mmBERT-small + rsLoRA | **41.94** | **61.80** | **40.67** | **54.70** | **78.36** | **65.30%** |

| Epoch | Training loss | Calibrated validation F1 |
|---|---:|---:|
| 1 | 3.0891 | 52.65 |
| 2 | 1.5860 | 60.86 |
| 3 | 1.0260 | 61.80 |

The model's 95% grouped-bootstrap F1 interval was **59.28–64.27**. It describes variation across article and passage groups at the observed seed and selected operating point.

## Error analysis

Of the 1,340 predictions, 562 matched a reference or correctly abstained. The largest error category was partial token overlap (471), followed by missed answerable questions (150), answers to unanswerable questions (87) and wrong spans with zero token overlap (70). Among questions the reader answered, 71.77% lacked an exact match, including partial overlaps. The gap between F1 and EM makes answer-boundary precision an important area for follow-up. In the demo, the reloaded reader returned «فارس» at character offsets [19, 23) and abstained on a population question whose passage supplied no population.

## Limits and publication scope

This is a single-seed validation result. The same split served checkpoint selection, threshold tuning and reporting, so the estimate can be optimistic. A confirmatory evaluation calls for frozen settings, multiple training seeds and the official test split. The notebook implements routes for alternative encoders and a grounded Qwen comparison. Their full benchmark results remain pending. The Wikipedia benchmark measures reading comprehension given a passage. Transfer to conversational Persian and other varieties requires separate evidence.

The public release includes the notebook and documentation. The internship describes the project's origin. Reported scores reflect the public PersianQA development run.

## Consolidation and experiment provenance

The original transfer task specified PQuAD-adapted ParsBERT and XLM-RoBERTa Large checkpoints evaluated before and after fine-tuning on PersianQA. The earlier implementation's 16-question ParsBERT smoke test verified its execution path. It provides no full transfer score and was excluded from the benchmark table. This release uses the tested notebook with article-and-passage grouped splits, offset checks, and windowed abstention. The single reported neural run is the mmBERT-small rsLoRA execution described above.
