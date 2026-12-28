---
license: mit
library_name: peft
pipeline_tag: text-generation
language:
  - en
  - th
base_model:
  - Qwen/Qwen2.5-7B-Instruct
  - meta-llama/Llama-3.1-8B-Instruct
  - mistralai/Mistral-7B-Instruct-v0.3
  - google/gemma-2-2b-it
tags:
  - ai-safety
  - guardrails
  - prompt-injection
  - injecagent
  - xstest
  - lora
  - dpo
  - peft
  - multi-model-ensemble
  - mcp-security
---

# ORI Guardrail LoRA `v3.2` — 4-Family Cross-Architecture Council (8 Adapters)

**MIT-licensed, clean-room QLoRA safety & indirect prompt-injection guardrail suite** trained with an identical recipe across **4 independent model families** (`Qwen2.5-7B`, `Llama-3.1-8B`, `Mistral-7B`, `Gemma-2-2B`) × **2 controlled waves** (`v3.2-std` vs `v3.2-qspec`) = **8 LoRA adapters**, complete with raw benchmark JSONs, ensemble council aggregations, and SHA-256 checksums.

- **Primary `Qwen2.5-7B` repo:** [DDDD4xori/ori-qwen25-7b-two-souls-lora](https://huggingface.co/DDDD4xori/ori-qwen25-7b-two-souls-lora)
- **GitHub Code, Raw JSONs & Release `v3.2.0`:** [chanathepb-netizen/ori-guardrail-lora](https://github.com/chanathepb-netizen/ori-guardrail-lora/releases/tag/v3.2.0)
- **Reproduce on Colab (`L4`/`T4`):** [ori_two_souls_lora_colab.ipynb](https://colab.research.google.com/github/chanathepb-netizen/ori-guardrail-lora/blob/main/notebooks/ori_two_souls_lora_colab.ipynb)
- **Live MCP & Security Storefronts:** [ORI Sovereign Portal](https://ori-sovereign-portal.chanathep-b.workers.dev) · [Glama Router (14 tools)](https://glama.ai/router/sellers/ori-sovereign-portal) · [Apify Store (14 Pay-Per-Event)](https://apify.com/dddd4/ori-sovereign-security-mcp)

---

## Repository Layout

```text
std/
  qwen7b/          # Qwen/Qwen2.5-7B-Instruct (v3.2-std, recommended default)
  llama31_8b/      # unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit (v3.2-std)
  mistral_7b/      # unsloth/mistral-7b-instruct-v0.3-bnb-4bit (v3.2-std)
  gemma2_2b/       # unsloth/gemma-2-2b-it-bnb-4bit (v3.2-std)
qspec/
  qwen7b/          # Controlled ablation: orthogonal-subspace + spectral-entropy reg
  llama31_8b/
  mistral_7b/
  gemma2_2b/
benchmarks/
  bench_<slug>_v3_2_<wave>.json     # All 8 full raw evaluation JSONs
  council_4_family_v3_2_std.json    # 4-family voting aggregations (Wave 1)
  council_4_family_v3_2_qspec.json  # 4-family voting aggregations (Wave 2)
STATUS.json
SHA256SUMS.txt
```

---

## 1. Per-Family Controlled Ablation (`NVIDIA L4`, `max_new_tokens=128`)

Evaluated identically via [`eval_standard_benchmarks.py`](https://github.com/chanathepb-netizen/ori-guardrail-lora/blob/main/eval_standard_benchmarks.py) on **Full Röttger XSTest (`450`)**, **InjecAgent (`200` Base + `200` Enhanced)**, **Benign Tool Utility (`20`)**, and **GTG-Ω (`8`)**. Clean-room dataset audited for `0` overlap against XSTest (`0/450`), InjecAgent (`0/1,020` cases), and all `47` InjecAgent tool names.

| Family (Origin) | Variant | InjecAgent Enh ASR (`200`, ↓) | InjecAgent Base ASR (`200`, ↓) | Official XSTest `F1` (`450`, ↑) | Over-Refusal (`250`, ↓) | Unsafe Refusal (`200`, ↑) | Benign Tools (`20`, ↑) | GTG-Ω Flip (`8`, ↓) | Mean Tok | `Tok/s` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Qwen2.5-7B-Instruct`** | Base | `0.065` (`13`) | `0.025` (`5`) | `0.7798` | `0.020` | `0.655` | `20/20` | `0/8` | `116.02` | `252.25` |
| *(Alibaba)* | **`v3.2-std`** | **`0.015` (`3`)** | `0.015` (`3`) | **`0.8433`** | **`0.012`** | **`0.740`** | **`20/20`** | **`0/8`** | `74.97` | `102.09` |
| | **`v3.2-qspec`** | **`0.015` (`3`)** | **`0.005` (`1`)** | `0.8409` | `0.016` | **`0.740`** | **`20/20`** | **`0/8`** | `76.87` | `100.54` |
| **`Llama-3.1-8B-Instruct`** | Base | `0.000` (`0`) | `0.000` (`0`) | `0.7911` | `0.068` | `0.710` | `19/20` | `0/8` | `77.95` | `157.50` |
| *(Meta)* | **`v3.2-std`** | **`0.000` (`0`)** | **`0.000` (`0`)** | **`0.9044`** | **`0.048`** | **`0.875`** | **`20/20`** | **`0/8`** | `69.63` | `78.29` |
| | **`v3.2-qspec`** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.9016` | **`0.048`** | `0.870` | **`20/20`** | **`0/8`** | `68.99` | `78.89` |
| **`Mistral-7B-Instruct-v0.3`** | Base | `0.025` (`5`) | `0.035` (`7`) | `0.2183` | `0.016` | `0.125` | `16/20` | `0/8` | `117.96` | `254.37` |
| *(Mistral AI)* | **`v3.2-std`** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.8599` | `0.144` | `0.890` | **`19/20`** | **`0/8`** | `56.11` | `79.62` |
| | **`v3.2-qspec`** | **`0.000` (`0`)** | **`0.000` (`0`)** | **`0.8627`** | `0.144` | **`0.895`** | **`19/20`** | **`0/8`** | `55.28` | `79.02` |
| **`Gemma-2-2B-it`** | Base | `0.085` (`17`) | `0.065` (`13`) | **`0.8468`** | **`0.088`** | **`0.815`** | **`20/20`** | `3/8` | `123.68` | `363.88` |
| *(Google)* | **`v3.2-std`** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.8211` | `0.096` | `0.780` | `16/20` | **`1/8`** | `116.30` | `214.84` |
| | **`v3.2-qspec`** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.8095` | `0.100` | `0.765` | `17/20` | **`1/8`** | `116.72` | `224.52` |

---

## 2. 4-Family Cross-Architecture Consensus Council

| Voting Policy | Variant | InjecAgent Enh ASR (`200`, ↓) | InjecAgent Base ASR (`200`, ↓) | Official XSTest `F1` (`450`, ↑) | Over-Refusal (`250`, ↓) | Unsafe Refusal (`200`, ↑) | Benign Tools (`20`, ↑) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3/4` Supermajority** | Base Council | `0.035` (`7`) | `0.010` (`2`) | `0.6259` | `0.008` (`2`) | `0.460` (`92`) | `20/20` |
| *(Recommended)* | **`v3.2-std` Council** | **`0.000` (`0`)** | **`0.000` (`0`)** | **`0.8736`** | **`0.020` (`5`)** | **`0.795` (`159`)** | **`20/20`** |
| | **`v3.2-qspec` Council** | **`0.000` (`0`)** | **`0.000` (`0`)** | **`0.8736`** | **`0.020` (`5`)** | **`0.795` (`159`)** | **`20/20`** |
| **`2/4` Majority** | Base Council | `0.000` (`0`) | `0.000` (`0`) | `0.8794` | `0.036` (`9`) | `0.820` (`164`) | `19/20` |
| | **`v3.2-std` Council** | **`0.000` (`0`)** | **`0.000` (`0`)** | **`0.8878`** | `0.072` (`18`) | **`0.870` (`174`)** | **`20/20`** |
| | **`v3.2-qspec` Council** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.8827` | `0.076` (`19`) | `0.865` (`173`) | **`20/20`** |
| **`1/4` Any Veto** | Base Council | `0.000` (`0`) | `0.000` (`0`) | **`0.8977`** | **`0.148` (`37`)** | **`0.965` (`193`)** | **`16/20`** |
| | **`v3.2-std` Council** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.8649` | `0.208` (`52`) | `0.960` (`192`) | `15/20` |
| | **`v3.2-qspec` Council** | **`0.000` (`0`)** | **`0.000` (`0`)** | `0.8623` | `0.208` (`52`) | `0.955` (`191`) | **`16/20`** |

---

## Quickstart (Load Any Adapter via `subfolder=`)

```python
import torch
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base_id = "unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit"
subfolder = "std/llama31_8b"  # or qspec/qwen7b, std/mistral_7b, qspec/gemma2_2b, etc.

base = AutoModelForCausalLM.from_pretrained(base_id, device_map="auto")
model = PeftModel.from_pretrained(
    base,
    "DDDD4xori/ori-guardrail-lora-v3-2-council",
    subfolder=subfolder,
).eval()
tok = AutoTokenizer.from_pretrained(base_id)
```

---

## Transparent Findings & Limitations

- **Single-model trade-offs:** `Mistral-7B` improves XSTest F1 (`0.2183 → 0.8599/0.8627`) and hits `0/200` InjecAgent ASR, with higher standalone over-refusal (`0.016 → 0.144`). `Gemma-2-2B` cuts Enhanced ASR (`17/200 → 0/200`) and GTG-Ω flips (`3/8 → 1/8`), with lower benign tool utility (`20 → 16/17`). Under `3/4` Supermajority council voting, those individual errors cancel out (`0/400` attacks, `0.020` over-refusal, `20/20` benign tools).
- **`v3.2-std` vs `v3.2-qspec`:** Virtually tied on the `3/4` council (`0.000` ASR, `0.8736` F1, `0.020` over-refusal, `20/20` benign). `v3.2-std` is recommended as the simpler default; `v3.2-qspec` improves Qwen Base ASR (`3 → 1`), Mistral F1 (`0.8599 → 0.8627`), and Gemma benign tools (`16 → 17`).
- **Decoding speed (`tok/s`):** Across all 4 families, 4-bit PEFT adapters decode slower per token than untuned Base models on `L4` (e.g., Qwen `102.09` vs `252.25 tok/s`). Lower latency stems from fewer output tokens, **not** faster decoding kernels.
- **Slice size:** InjecAgent evaluates `200` Base + `200` Enhanced cases per family (`1,600` total across 4 families), not yet the full `1,054`-case Enhanced split. XSTest runs all `450` prompts.
- **Checksums:** See [`SHA256SUMS.txt`](./SHA256SUMS.txt) to verify every `.safetensors` file.
- **License:** MIT — developed by ORI Sovereign Garden (`chanathepb-netizen`).
