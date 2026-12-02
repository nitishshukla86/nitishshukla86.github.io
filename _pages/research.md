---
layout: page
permalink: /research/
title: Research
description: Efficient multimodal inference, multimodal learning and reasoning, and generative image decomposition for facial biometrics.
nav: true
nav_order: 2

# Set to false and rebuild to hide every manuscript that is not yet published.
# Nothing in this block quotes unpublished results; it lists titles and status only.
show_inprogress: true
---

My research focuses on developing computationally efficient, robust, and scalable visual intelligence systems
at the intersection of computer vision, multimodal learning, and generative modeling. I investigate three
complementary research directions:

## Efficient Multimodal Inference

**Research Question:** How can visual information be selectively retained and computational resources
adaptively allocated across model depth to enable efficient multimodal reasoning under constrained
computational budgets?

Multi-image and multi-view reasoning introduce substantial computational overhead due to the proliferation of
visual tokens and redundancy in their representations. My research investigates training-free visual token
compression through adaptive token allocation across images and decoder layers for multi-image reasoning
[[arXiv](https://arxiv.org/abs/2611.00351)], and geometry-aware, question-conditioned token reduction for
multi-view 3D reasoning [[arXiv](https://arxiv.org/abs/2611.39210)]. A central objective is to improve the
accuracy–efficiency trade-off across prefill computation, KV-cache memory, and inference latency while
preserving task-relevant visual information.

{% if page.show_inprogress %}
**Ongoing Research:** Adaptive visual token pruning through online reinforcement learning driven by intrinsic
model signals (under review).
{% endif %}

## Multimodal Learning and Reasoning

**Research Question:** How can we enhance cross-image reasoning in multimodal large language models and
exploit their intermediate representations for downstream visual understanding?

My research explores learning paradigms that improve multimodal reasoning and leverage the representational
capabilities of vision–language models. I develop hardness-aware preference optimization frameworks that
construct preference supervision from progressively challenging visual reasoning tasks without human
annotation [[arXiv](https://arxiv.org/abs/2604.18512)]. Complementarily, I investigate the semantic and
attribute-level information encoded within intermediate model representations and its exploitation through
lightweight probing mechanisms for visual detection and retrieval.

{% if page.show_inprogress %}
**Ongoing Research:** MorphLens, leveraging intermediate multimodal representations for single-image face
morphing attack detection; and attribute-specific image retrieval in collaboration with Adobe Research (under
review or in preparation).
{% endif %}

## Generative Image Decomposition for Facial Biometrics

**Research Question:** How can generative priors and identity-aware constraints facilitate the recovery of
distinct constituent identities from a single composite facial observation?

Face demorphing constitutes a fundamentally ill-posed inverse problem, characterized by non-unique
decompositions and degenerate solutions that reproduce the observed morph without recovering its constituent
identities. My research addresses this challenge through identity-preserving image decomposition
[[arXiv](https://arxiv.org/abs/2408.10993)], diffusion-based generative modeling
[[arXiv](https://arxiv.org/abs/2308.11442)] [[arXiv](https://arxiv.org/abs/2505.14527)], conditional
adversarial learning [[arXiv](https://arxiv.org/abs/2411.14494)] [[arXiv](https://arxiv.org/abs/2507.18566)],
and multimodal LLM-guided generation [[arXiv](https://arxiv.org/abs/2605.25442)].

Beyond generative modeling, I investigate evaluation methodologies that explicitly quantify constituent
identity recovery and distinguish meaningful decomposition from degenerate reconstruction
[[arXiv](https://arxiv.org/abs/2501.12319)]. Our work at IJCB 2025 received the **IAPR Best Biometrics
Student Paper Award**.

{% if page.show_inprogress %}
**Ongoing Research:** SplitFace, a rank-regularized branched diffusion framework for identity-disentangled
generation; and USDM, training-free and unsupervised face demorphing through latent-space optimization over
frozen generative priors (under review).
{% endif %}

For a comprehensive overview of my research, please refer to my [publications]({{ '/publications/' | relative_url }})
and [projects]({{ '/projects/' | relative_url }}).
