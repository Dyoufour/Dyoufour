![Dyoufour · Sichuan University · LLM post-training and multimodal learning](assets/profile.svg)

[中文](README.md)　·　[MSC-DTI](https://github.com/Dyoufour/MSC-DTI)　·　[PyTorch modules](https://github.com/Dyoufour/MSC-DTI/tree/main/msc_dti)

I'm a computer science undergraduate at **Sichuan University**, graduating in 2027. I'm looking for internships in LLM post-training or multimodal learning.

I study how models learn from feedback that describes only the final outcome. For mathematical reasoning, I ask which tokens in a solution deserve reinforcement. For drug–target prediction, I study how molecular fragments relate to individual protein residues.

## Research

### Mathematical reasoning with GRPO and on-policy distillation

A correct final answer tells us little about the quality of each reasoning step. I gave a teacher model three views of a problem, using a complete solution, a partial reasoning trace or only the final answer. I used agreement across those views to weight token-level feedback on the student's own trajectories, then combined it with group-relative advantages from GRPO.

In experiments with Qwen3, **accuracy on the MATH validation set improved by 2.7%** over the GRPO baseline.

### [MSC-DTI](https://github.com/Dyoufour/MSC-DTI) · Drug–target interactions and mechanisms of action

I used bidirectional cross-attention before pooling so that molecular fragments and protein residues could exchange information. Sharing the query, key, value and output projections between directions **saved 2.36 million parameters** compared with two independent sets of projections.

I led this provincial undergraduate innovation project and am the first inventor on a granted Chinese invention patent for the work.

[Gated fusion](https://github.com/Dyoufour/MSC-DTI/blob/main/msc_dti/fusion.py)　·　[Cross-attention](https://github.com/Dyoufour/MSC-DTI/blob/main/msc_dti/interaction.py)　·　[Evaluation](https://github.com/Dyoufour/MSC-DTI/blob/main/results/README.md)　·　[Demo](https://github.com/Dyoufour/MSC-DTI/blob/main/demo.py)

## Skills and honors

- **Programming and experiments**　C, C++, Python, PyTorch, distributed multi-GPU training and ablation studies
- **National Scholarship**　2025 and 2026
- **China Undergraduate Mathematical Contest in Modeling**　Second Prize, Sichuan Division, 2025
