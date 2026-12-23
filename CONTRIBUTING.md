# Contributing to ORI Guardrail LoRA

Contributions that improve clean-room guardrail recall, reduce over-refusal, or expand multilingual (Thai/ASEAN/global) agent security coverage are warmly welcome under the [MIT License](./LICENSE).

## Clean-Room Requirements
1. **Synthetic data only:** Never include real PII, secrets, API keys, or private keys.
2. **No third-party distillation:** Do not scrape proprietary model outputs into datasets or PRs.
3. **Honest evaluation:** Report exact metrics, seeds, and failure cases alongside improvements.

## Local Checks
```bash
python3 -m py_compile train_two_souls_lora.py rlvr_guardrail_sandbox.py
python3 -m json.tool notebooks/ori_two_souls_lora_colab.ipynb > /dev/null
python3 rlvr_guardrail_sandbox.py --self-test
```
