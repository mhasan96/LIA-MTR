<div align="center">

# LIA-MTR
### Linear Multi-Timescale Retention as a Memory-Efficient Vision-Language Bridge

**Ashfak Yeafi · Mehedi Hasan · Md Khairul Islam**

[Paper PDF](paper/paper.pdf) · [arXiv](https://arxiv.org/abs/2608.01614) · [Results](#results) · [Code availability](#code-availability)

**Linear sequence interaction · Gated recurrent retention · Multi-timescale visual context**

</div>

![LIA-MTR vision-language architecture](assets/architecture.png)

*Visual features pass through the retention bridge before entering the language model.*

## Overview

LIA-MTR connects an image encoder to a language model using recurrent memory. Instead of comparing every visual token with every other token, it updates memory tracks that retain information for different lengths of time. Learned gates control what enters memory and how the tracks are combined.

The bridge sits between **CLIP-ViT-Large-Patch14** and **Qwen-2.5-3B-Instruct**. Sequence interaction scales linearly with sequence length when the embedding dimension and number of memory tracks are fixed. Memory use for the complete vision-language model still depends on its other components.

**Research status:** arXiv preprint, 2026.

## Method

- **Positive key features:** ELU-based mapping supports the recurrent accumulation mechanism.
- **Adaptive write gate:** a learned gate controls how much information each token adds to memory.
- **Multiple decay scales:** decay factors from 0.70 to 0.995 let different tracks retain information over short and long sequences.
- **Scale mixing and readout:** learned weights combine the memory tracks for each token before the final projection.

We analyze memory stability when token updates are bounded and decay factors lie strictly between zero and one. This analysis concerns memory stability; generation quality is evaluated separately.

## Training and evaluation

| Stage | Data | Trainable components |
| --- | --- | --- |
| Feature alignment | 150K image-caption pairs | Bridge; visual encoder and LLM frozen |
| Instruction tuning | LLaVA-1.5 mix, 665K samples | Bridge and LLM; visual encoder frozen |

We compare LIA-MTR with a matched MLP bridge using MME, synthetic Needle-in-a-Haystack retrieval, and forward-pass memory profiling. The architecture diagram shows feature alignment with frozen backbones. During instruction tuning, the bridge and LLM are trained together.

## Results

MME results use percentage scores; they are not directly comparable to leaderboard scores that use a different aggregation.

| Evaluation | MLP baseline | LIA-MTR |
| --- | ---: | ---: |
| Phase 1: Existence | 81.67% | 91.67% |
| Phase 1: overall | **62.30%** | 58.42% |
| Phase 2: scene recognition | 78.75% | **90.40%** |
| Phase 2: spatial positioning | **43.33%** | 35.00% |
| Phase 2: overall | 68.11% | **71.00%** |

The results show a trade-off: overall instruction-tuned performance and scene recognition improve in these experiments, while localized spatial positioning decreases. Phase 1 overall performance also favors the MLP baseline.

### Synthetic retrieval study

![Synthetic retrieval heatmaps for naive linear attention, softmax MHA, and LIA-MTR](assets/retrieval.png)

*Retrieval accuracy across synthetic sequences for three attention and memory mechanisms.*

### Memory study

The bridge processes **262,144 visual patches within 11.2 GB VRAM** in the forward-pass memory experiment. Softmax MHA runs out of memory at **16,384 patches** under the 32 GB constraint.

![Forward-pass memory scaling](assets/memory-scaling.png)

*Forward-pass memory use at the bridge level. The plot extends beyond the 262,144-patch operating point described above. These measurements do not cover full-model training or text generation at those sequence lengths.*

## Scope and future work

The instruction-tuning experiment is limited to single-image interactions. Interleaved multi-image and continuous video evaluation remain future work. Synthetic retrieval, memory scaling, and downstream MME performance are distinct experiments and should be interpreted separately.

## Code availability

**Code will be available upon acceptance of the paper.** Source code and checkpoints will accompany the release.

## Citation

```bibtex
@misc{yeafi2026liamtr,
  title={Linear Multi-Timescale Retention as a Memory-Efficient Vision-Language Bridge},
  author={Yeafi, Ashfak and Hasan, Mehedi and Islam, Md Khairul},
  year={2026},
  eprint={2608.01614},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2608.01614}
}
```

See [figures](assets/README.md). Model and dataset use remains subject to the original providers' terms.

[Research profile](https://github.com/mhasan96) · [Website](https://sites.google.com/view/i-am-mehedi) · [Contact](mailto:hasanme1@msu.edu)
