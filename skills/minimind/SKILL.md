---
name: minimind
description: Guide users through training a tiny 64M-parameter ChatGPT-style LLM from scratch on a single GPU using the MiniMind repo. Use when the user wants to understand how transformers are trained end-to-end, experiment with small models, or learn the full pipeline (pretrain, SFT, LoRA, DPO, RL) cheaply.
---

# MiniMind — Train a Small LLM from Scratch

MiniMind is an open-source (Apache 2.0) educational project that lets you train a ~64M parameter language model from scratch in roughly 2 hours on one rented GPU (e.g. RTX 3090) for about $0.40. The code is pure PyTorch and walks through the entire pipeline.

## When to use this skill
- User wants to learn how LLMs are built and trained, not just fine-tune with LoRA.
- User asks about cheap experiments with small models.
- User mentions training from scratch, tokenizer, pretrain + SFT, or MiniMind specifically.

## Key facts
- Repo: https://github.com/jingyaogong/minimind
- Model size: ~64M dense (or small MoE variants).
- Hardware: one 24 GB GPU is practical; CPU/Apple Silicon possible but slow.
- Covers: pretraining, SFT, LoRA, DPO, PPO/GRPO/CISPO, tool use, distillation.
- README available in Chinese and English (README_en.md).

## How to help the user
1. Confirm they have or can rent a GPU (or accept slow CPU training).
2. Point to the repo and the English README.
3. Recommend starting with the provided scripts and the finished model checkpoints if they just want to chat with a tiny model.
4. Emphasize that 64M is for learning, not for production ChatGPT-quality answers.
5. Note licensing and that weights should only be loaded from trusted sources.

Do not oversell the resulting model as a practical assistant.
