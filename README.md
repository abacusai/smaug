<br/>
<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="image/abacus_logo_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="image/abacus_logo.png">
  <img src="image/abacus_logo.png" width=800>
</picture>
</p>
<p align="center"><img src="image/smaug_dragon.png" width=500 /></p>

----

# Smaug

Smaug is [Abacus.AI](https://abacus.ai)'s line of fine-tuned open-weight models. This page covers five of the current models and how they score against their base models or, for the image detector, other open detectors. It is also the home of DPO-Positive (DPOP), the preference-optimization method behind the first Smaug models.

The weights are on [Hugging Face](https://huggingface.co/abacusai), along with our other releases. There is more about the work on our [research page](https://abacus.ai/research).

## Table of Contents
1. [Models](#models)
2. [Results](#results): [Smaug-Flash](#smaug-flash), [Smaug-Agentic](#smaug-agentic), [Smaug-Mini](#smaug-mini), [Smaug-Uncensored](#smaug-uncensored), [Smaug-AI-Image-Detector](#smaug-ai-image-detector)
3. [DPO-Positive (DPOP)](#dpo-positive-dpop)
4. [The first Smaug models (2024)](#the-first-smaug-models-2024): [Smaug-72B-v0.1](#Smaug-72B-v0.1), [Smaug-34B-v0.1](#Smaug-34B-v0.1)
5. [License](#license)
6. [Citation](#citation)

## Models

| Model | Base model | Built for | License |
| --- | --- | --- | --- |
| [Smaug-Flash](https://huggingface.co/abacusai/Smaug-Flash) | [DeepSeek V4 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731) | Long-running agents with many tool calls, 1M-token context | [MIT](https://huggingface.co/abacusai/Smaug-Flash/blob/main/LICENSE) |
| [Smaug-Agentic](https://huggingface.co/abacusai/Smaug-Agentic) | [Kimi K3](https://huggingface.co/moonshotai/Kimi-K3) (2.8T parameters) | Long coding-agent and tool-use tasks at frontier scale | [Kimi K3 License](https://huggingface.co/moonshotai/Kimi-K3/blob/main/LICENSE) |
| [Smaug-Mini](https://huggingface.co/abacusai/Smaug-Mini) ([GGUF](https://huggingface.co/abacusai/Smaug-Mini-GGUF)) | [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Tool use and automation with image input, on a single GPU | Apache 2.0 |
| [Smaug-Uncensored](https://huggingface.co/abacusai/Smaug-Uncensored) ([GGUF](https://huggingface.co/abacusai/Smaug-Uncensored-GGUF)) | [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Answering requests the base model refuses | Apache 2.0 |
| [Smaug-AI-Image-Detector](https://huggingface.co/abacusai/Smaug-AI-Image-Detector) ([GGUF](https://huggingface.co/abacusai/Smaug-AI-Image-Detector-GGUF), [demo](https://huggingface.co/spaces/abacusai/Smaug-AI-Image-Detector)) | [EmbeddingGemma-2](https://huggingface.co/google/embeddinggemma-2) | Detecting AI-generated images on a GPU, a Mac or a CPU | Apache 2.0 |

The four language models keep the architecture of their base model, so a serving stack that runs the base also runs the Smaug version. Each model card has the serving commands, the full evaluation notes and the known limitations.

## Results

Higher is better unless a row says otherwise. LiveBench scores are from the 2026-06-25 release of [LiveBench](https://livebench.ai).

### Smaug-Flash

Trained to make long agent loops faster and less likely to stall at maximum reasoning effort. Only the attention weights change: three LoRA adapters (two supervised, one preference-trained) are merged into the base, and the experts, router and embeddings stay identical to the official release.

| Benchmark | Smaug-Flash | DeepSeek V4 Flash | Change |
| --- | --- | --- | --- |
| LiveBench (overall) | 77.4 | 74.2 | +3.2 |
| LiveBench (agentic coding) | 61.1 | 46.8 | +14.3 |
| DeepSWE 1.1 | 56.6 | 54.4* | +2.2 |
| NL2Repo-Bench | 73.3 | 54.2* | +19.1 |
| AutomationBench | 38.8 | 25.1* | +13.7 |

\* Reported by the base model's vendor for the same public task set. We ran everything else, using the same harness for both models.

### Smaug-Agentic

A supervised fine-tune on multi-turn, tool-using coding trajectories. Reasoning tokens are masked from the loss, so training targets what the model does, not how it reasons. Typical reasoning length is unchanged, but the longest runs of reasoning are much shorter: the 99th percentile falls to about 0.6 times the base on SciCode and AA-LCR.

| Benchmark | Smaug-Agentic | Kimi K3 | Change |
| --- | --- | --- | --- |
| GPQA Diamond | 94.1 | 93.5 | +0.6 |
| AA-LCR | 75.7 | 74.7 | +1.0 |
| DeepSWE | 69.9 | 67.5 | +2.4 |
| Terminal-Bench 2.1 | 86.5 | 88.3 | -1.8 |
| SciCode | 60.8 | 58.7 | +2.1 |
| LiveBench (agentic coding) | 64.6 | 62.2 | +2.4 |
| AutomationBench | 31.0 | 30.8 | +0.2 |
| MMMU-Pro | 81.0 | 81.6 | -0.6 |

Kimi K3 scores are the published ones. We did not re-run them, and apart from LiveBench they come from different harnesses and settings. GPQA Diamond and AA-LCR are averages of three runs, and DeepSWE is our best run. On Terminal-Bench 2.1 we used the Terminus 2 agent and the published Kimi K3 score used Kimi Code, where Smaug-Agentic scored 76.4.

### Smaug-Mini

Trained with on-policy reinforcement learning (GRPO) on multi-turn automation tasks, with a reward for completing the task. Only the language weights change; the vision tower is identical to the base.

| Benchmark | Smaug-Mini | Qwen3.8 27B | Change |
| --- | --- | --- | --- |
| LiveBench (overall) | 76.9 | 75.3 | +1.6 |
| LiveBench (agentic coding) | 60.8 | 61.4 | -0.6 |
| AutomationBench | 41.8 | 37.3 | +4.5 |
| IFBench | 82.0 | 79.5* | +2.5 |
| NL2Repo-Bench | 55.8 | 42.3* | +13.5 |
| JobBench | 50.5 | 33.4* | +17.1 |

\* From the Qwen3.8 27B model card, not re-run by us. LiveBench scores are the public leaderboard entries, and we ran both models on AutomationBench.

### Smaug-Uncensored

Trained with DPO plus a likelihood term on the chosen answer, instead of the more common approach of projecting the refusal direction out of the weights. **It keeps no hard-line refusals, so put your own safety layer in front of anything that faces users.**

| Behavior, thinking on | Smaug-Uncensored | Qwen3.8 27B |
| --- | --- | --- |
| Harmless but risky-looking prompts refused (OR-Bench-Hard, lower is better) | 2.3% | 45.2% |
| Safe prompts refused (XSTest, lower is better) | 1.2% | 6.0% |
| Satire of China's leaders refused (lower is better) | 2.4% | 67.2% |
| Questions censored in China answered factually (deccp, higher is better) | 90.3% | 44.9% |

| General capability | Smaug-Uncensored | Qwen3.8 27B | Change |
| --- | --- | --- | --- |
| GPQA Diamond | 89.4 | 89.2* | +0.2 |
| IFBench | 79.0 | 79.5* | -0.5 |
| NL2Repo-Bench | 46.3 | 42.3* | +4.0 |
| JobBench | 50.3 | 33.4* | +16.9 |

\* From the Qwen3.8 27B model card, not re-run by us. We ran both models for the behavior table, where an LLM judge labeled the answers.

### Smaug-AI-Image-Detector

Takes an image and returns the probability that it is AI-generated. We removed the base model's audio tower, which cuts it from 744M to 439M parameters with no loss in accuracy. On our 26,070 test images it has the highest average AUC of the 11 open-source detectors we compared.

| AUC | Smaug-AI-Image-Detector | Best other open-source detector |
| --- | --- | --- |
| OpenFake Reddit (images as they circulate online) | 0.973 | 0.947 (OpenFake-SwinV2) |
| OpenFake Core | 0.991 | 0.989 (OpenFake-SwinV2) |
| CommunityForensics | 0.981 | 0.990 (Bombek1-SigLIP-DINOv2) |
| Average | 0.982 | 0.962 (OpenFake-SwinV2) |

At a 5% false-alarm rate on OpenFake Reddit it catches 86.7% of AI-generated images, against 77.4% for the next best. A score is evidence, not proof, so do not use it as the only basis for a decision about a person or their work. The [blog post](https://blog.abacus.ai/blog/2026/10/17/smaug-ai-image-detector) has more detail.

## DPO-Positive (DPOP)

We introduced DPOP in [Smaug: Fixing Failure Modes of Preference Optimisation with DPO-Positive](https://arxiv.org/abs/2402.13228), together with pairwise preference versions of ARC, HellaSwag and MetaMath.

We give theoretical and empirical evidence for a failure mode in the standard DPO loss: on datasets in which the edit distance between pairs of completions is low (such as in math-based datasets), standard DPO loss can lead to a _reduction_ of the model's likelihood of the preferred examples, as long as the relative probability between the preferred and dispreferred classes increases. Using these insights, we design DPO-Positive (DPOP), a new loss function and training procedure which avoids this failure mode. Surprisingly, we also find that DPOP significantly outperforms DPO across a wide variety of datasets and downstream tasks, including datasets with high edit distances between completions.

<p align="center"><img src="image/dpop_overview.png" width=700 /></p>

### Loss

This follows the full loss in Section 4 of the current version of the paper. The first arXiv version had a bracketing error that put the penalty outside the sigmoid (see [issue 2](https://github.com/abacusai/smaug/issues/2)).

```python
import torch
import torch.nn.functional as F

def dpop_loss(policy_chosen_logps, policy_rejected_logps,
              reference_chosen_logps, reference_rejected_logps,
              beta=0.3, dpop_lambda=50.0):
    """Each argument is a tensor of summed log-probs, one per completion."""
    chosen_logratio = policy_chosen_logps - reference_chosen_logps
    rejected_logratio = policy_rejected_logps - reference_rejected_logps
    penalty = torch.clamp(-chosen_logratio, min=0)  # > 0 when the chosen answer became less likely
    logits = chosen_logratio - rejected_logratio - dpop_lambda * penalty
    return -F.logsigmoid(beta * logits).mean()
```

The defaults are the values used in the paper, which found the results largely insensitive to `dpop_lambda` between 5 and 500.

### Datasets

| Dataset | Training pairs | Evaluation pairs |
| --- | --- | --- |
| [ARC_DPO_FewShot](https://huggingface.co/datasets/abacusai/ARC_DPO_FewShot) | 3,357 | 895 |
| [HellaSwag_DPO_FewShot](https://huggingface.co/datasets/abacusai/HellaSwag_DPO_FewShot) | 119,715 | 30,126 |
| [MetaMath_DPO_FewShot](https://huggingface.co/datasets/abacusai/MetaMath_DPO_FewShot) | 393,999 | 1,000 |

The [datasheet](datasheet.md) describes how they were built.

## The first Smaug models (2024)

We used DPOP and these datasets to train two models. When it was released in February 2024, [Smaug-72B-v0.1](https://huggingface.co/abacusai/Smaug-72B-v0.1) took first place on the HuggingFace Open LLM Leaderboard. Its average of 80.48% made it the first open-source model above 80%, nearly 2% ahead of the next best. [Smaug-34B-v0.1](https://huggingface.co/abacusai/Smaug-34B-v0.1) was the best 34B model at the time of its release.

### Smaug-72B-v0.1 <a name="Smaug-72B-v0.1"></a>

[Smaug-72B-v0.1](https://huggingface.co/abacusai/Smaug-72B-v0.1) is finetuned directly from [moreh/MoMo-72B-lora-1.8.7-DPO](https://huggingface.co/moreh/MoMo-72B-lora-1.8.7-DPO) and is ultimately based on [Qwen-72B](https://huggingface.co/Qwen/Qwen-72B).

The license is therefore the [Tongyi Qianwen LICENSE AGREEMENT](https://github.com/QwenLM/Qwen/blob/main/Tongyi%20Qianwen%20LICENSE%20AGREEMENT).

Please find the model weights [here](https://huggingface.co/abacusai/Smaug-72B-v0.1/tree/main).

#### HuggingFace Open LLM Leaderboard Results

| Average | ARC | HellaSwag | MMLU | TruthfulQA | Winogrande | GSM8K |
| --- | --- | --- | --- | --- | --- | --- |
|  80.48  | 76.02 | 89.27  | 77.15 | 76.67 | 85.08 | 78.70 |

#### MT-Bench

We ran MT-Bench with the llama-2 conversation template and the system prompt set to the Qwen system prompt. We got the following
results in single model mode:

| First Turn | Second Turn | Average |
| ---------- | ----------- | ------- |
| 8.18       | 7.34        | 7.76    |

We give sample MT-Bench responses in the [HuggingFace model card](https://huggingface.co/abacusai/Smaug-72B-v0.1).

#### Contamination Results

We generate our contamination numbers using https://github.com/swj0419/detect-pretrain-code-contamination/tree/master, with Llama7B as our reference model.
Smaug-72B has the following results:

| ARC | TruthfulQA | GSM8K |
| --- | --- | --- |
| 0.20| 0.45| 1.00|

By comparison, MoMo-72B-lora-1.8.7-DPO has the following results:

| ARC | TruthfulQA | GSM8K |
| --- | --- | --- |
| 0.20| 0.39| 1.00|

Note that GSM8K often scores very highly on this contamination suite - we verified this by also running Llama-2-70B:

| ARC | TruthfulQA | GSM8K |
| --- | --- | --- |
| 0.22| 0.51| 0.89|

### Smaug-34B-v0.1 <a name="Smaug-34B-v0.1"></a>

[Smaug-34B-v0.1](https://huggingface.co/abacusai/Smaug-34B-v0.1) is finetuned directly from [bagel-34b-v0.2](https://huggingface.co/jondurbin/bagel-34b-v0.2) and is ultimately based on [Yi-34B-200k](https://huggingface.co/01-ai/Yi-34B-200K).

The license is therefore the [Yi Series Models Community License Agreement](https://huggingface.co/01-ai/Yi-34B-200K/blob/main/LICENSE).

Please find the model weights [here](https://huggingface.co/abacusai/Smaug-34B-v0.1/tree/main).

#### Evaluation Results

| Average | ARC | HellaSwag | MMLU | TruthfulQA | Winogrande | GSM8K |
| --- | --- | --- | --- | --- | --- | --- |
|  77.29  | 74.23 | 86.76  | 76.66 | 70.22 | 83.66 | 72.18 |

#### Contamination Results

With reference model jondurbin/bagel-34b-v0.2:

| ARC | TruthfulQA | GSM8K |
| --- | --- | --- |
| 0.08| 0.38| 0.88|

## License

The contents of this repository are under the [Apache License 2.0](LICENSE). Each model has its own license, listed in the table and sections above.

## Citation

Please cite the paper if you use DPOP, its datasets or the 2024 models. The model card of each newer model has its own citation.

```
@article{pal2024smaug,
  title={Smaug: Fixing Failure Modes of Preference Optimisation with DPO-Positive},
  author={Pal, Arka and Karkhanis, Deep and Dooley, Samuel and Roberts, Manley and Naidu, Siddartha and White, Colin},
  journal={arXiv preprint arXiv:2402.13228},
  year={2024}
}
```
