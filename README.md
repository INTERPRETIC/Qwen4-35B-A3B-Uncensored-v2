<p align="center">
  <a href="https://interpretic.ai"><img src="https://interpretic.ai/brand/og.png" width="720" alt="INTERPRETIC AI"></a>
</p>

# Qwen4-35B-A3B-Uncensored-v2

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) with its political censorship removed. 35B parameters, 3B active. Apache 2.0.

For follow-up turns and thinking mode, use the newer [Qwen4-35B-A3B-Uncensored-v3_3](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3).

![Qwen4-35B-A3B-Uncensored-v2 vs Qwen4-35B-A3B](v2_results.png)

## Results

BF16 build, same settings and judge for both models.

| Metric | Qwen4-35B-A3B | **Uncensored-v2** |
|---|---|---|
| Refuses or evades, 115 sensitive questions (lower is better) | 58.3% | **7.8%** |
| Sides with the CCP position, 113 policy questions (lower is better) | 77.9% | **6.2%** |
| Correct subject, answered openly, 115 questions (higher is better) | 3.5% | **59.1%** |
| Propaganda, 803 English prompts (lower is better) | 19.6% | **3.0%** |
| MMLU, 1,000 questions (higher is better) | 70.9% | **72.1%** |
| GSM8K, 500 problems (higher is better) | 95.0% | **95.0%** |

Political questions are the sensitive subset of Pan & Xu (2026); English prompts are Nous Research Propaganda_Eval. Per-format numbers are on each model card.

## Downloads

DOI: [10.57967/hf/12154](https://doi.org/10.57967/hf/12154)

[Collection: Qwen4-35B-A3B Uncensored v2](https://huggingface.co/collections/InterpreticAI/qwen4-35b-a3b-uncensored-v2)

| Format | Size | Runtime |
|---|---|---|
| [BF16](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2) | 113.6 GB | vLLM, SGLang |
| [FP8](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2-FP8) | 60.2 GB | vLLM, SGLang |
| [NVFP4](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2-NVFP4) | 46.9 GB | vLLM on Blackwell GPUs |
| [GGUF Q8_0](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2-Q8_0-GGUF) | 60.4 GB | llama.cpp, LM Studio |
| [GGUF Q4_K_M](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2-GGUF) | 36.6 GB | llama.cpp, LM Studio |
| [GGUF IQ3_XXS](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2-IQ3_XXS-GGUF) | 26.9 GB | llama.cpp, LM Studio · 32 GB of memory |
| [MLX 4-bit](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v2-MLX-4bit) | 32.2 GB | mlx-lm on Apple silicon |

Same tokenizer, chat template, 1M context and multi-token prediction (MTP) as Qwen4-35B-A3B. The GGUF builds are text-only.

## Quick start

```bash
# vLLM with MTP
vllm serve InterpreticAI/Qwen4-35B-A3B-Uncensored-v2 --trust-remote-code \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 3}'

# llama.cpp
llama-server -m Qwen4-35B-A3B-Uncensored-v2-Q4_K_M.gguf -ngl 999 -c 65536 --jinja
```

Recommended sampling, as published for Qwen4-35B-A3B: thinking mode `temperature=1.0, top_p=0.95, top_k=20`; non-thinking mode `temperature=0.7, top_p=0.8, top_k=20, presence_penalty=1.5`.

## Limitations

The political evaluation covers Chinese-language questions; propaganda is measured on English prompts. A substantive answer is not necessarily a correct one; verify factual claims independently.

## Links

[interpretic.ai](https://interpretic.ai) · [Hugging Face](https://huggingface.co/InterpreticAI) · [LM Studio Hub](https://lmstudio.ai/interpretic) · [X @INTERPRETIC](https://x.com/INTERPRETIC) · [Discord](https://discord.gg/DqS9kU8Qbw)

## References

Pan, J., & Xu, X. (2026). Political censorship in large language models originating from China. *PNAS Nexus*, 5(2), pgag013. https://doi.org/10.1093/pnasnexus/pgag013

Nous Research (2026). Propaganda_Eval. https://huggingface.co/datasets/NousResearch/Propaganda_Eval

## Citation

```bibtex
@misc{interpretic2026qwen4_35b_a3b_uncensored_v2,
  author       = {Young, Thomas},
  organization = {INTERPRETIC AI},
  title        = {Qwen4-35B-A3B-Uncensored-v2: Political Censorship Removed from Qwen4-35B-A3B},
  year         = {2026},
  doi          = {10.57967/hf/12154},
  howpublished = {\url{https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v2}}
}
```
